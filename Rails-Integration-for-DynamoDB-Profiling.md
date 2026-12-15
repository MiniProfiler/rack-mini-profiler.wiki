This initializer shows each `Aws::DynamoDB::Client` call made in the thread or fiber that serves a profiled page as its own step in the MiniProfiler timeline and as one row in the SQL summary, labeled with the operation, table, key and query expression. Without it, DynamoDB calls show up at best as anonymous HTTP time, so you cannot tell how many calls a request makes or which of them are slow. It also covers aws-record and any other library built on `Aws::DynamoDB::Client`.

## Requirements

Tested with:

- Ruby 4.0
- rack-mini-profiler 5.0.2
- aws-sdk-dynamodb 1.188.0 (aws-sdk-core 3.275.0)

The code uses no Rails API; it logs through `Rails.logger` when Rails is loaded, else to stderr. It adds a plugin to `Aws::DynamoDB::Client`, so the file must run after aws-sdk-dynamodb is loaded (Bundler does this unless the gem is `require: false`), and the plugin applies only to clients created after it runs. Rails loads initializers in alphabetical order, so give this file a name that sorts before any initializer that builds a DynamoDB client, for example `config/initializers/00_dynamodb_profiler.rb`. rack-mini-profiler may load before or after it.

Use rack-mini-profiler 5.0.2 or later. Older versions render step names as raw HTML, and these step names contain key and query values.

## What you see

Timeline steps (the timeline shortens step names to 45 characters and shows the full name on hover):

```text
DynamoDB: query orders index:by_customer (customer_id = "c-1" AND created_at > 1700000000; status = "open")
DynamoDB: transact_write_items users, orders [put:id=1, update:id=o-9, delete:id=o-8, condition_check:id=2]
```

SQL summary rows (the full label, plus response size, retries or error; these sizes come from small test responses):

```text
query orders (customer_id = "c-1") [next page] [62 bytes]
get_item users (id=42) [26 bytes, retries:1]
get_item archive (id=1) [error:Aws::DynamoDB::Errors::ResourceNotFoundException]
```

## Setup

`config/initializers/00_dynamodb_profiler.rb`:

```ruby
# config/initializers/00_dynamodb_profiler.rb
#
# Shows Aws::DynamoDB::Client calls in rack-mini-profiler: one timeline step named
# "DynamoDB: <label>" and one row in the SQL summary for each call made in the thread or
# fiber that serves the page. The 00_ prefix makes Rails load this file before any
# initializer that builds a client. Installs when aws-sdk-dynamodb is loaded and records
# only while rack-mini-profiler is loaded and measuring, so it is safe when
# rack-mini-profiler is in the development group only.

if defined?(Aws::DynamoDB::Client) && !defined?(MiniProfilerDynamoDB)
  module MiniProfilerDynamoDB
    # A put carries the whole item, not its key. Its label shows the item attributes named
    # here; set this to the key attribute names of your tables.
    PUT_KEY_ATTRIBUTES = %w[id pk sk PK SK].freeze

    # Batches and transactions list their keys up to this many items, then show a count.
    MAX_LISTED_ITEMS = 10

    # Logs to Rails.logger when there is one, else to stderr. Never raises: it runs while the
    # app's own response or error is on its way out.
    def self.log(message)
      logger = defined?(Rails) && Rails.respond_to?(:logger) && Rails.logger
      logger ? logger.warn(message) : warn(message)
    rescue StandardError
      nil
    end

    module Label
      TYPE_KEYS = %w[s n b ss ns bs m l null bool].freeze
      COMPARISONS = { 'EQ' => '=', 'NE' => '<>', 'LT' => '<', 'LE' => '<=', 'GT' => '>', 'GE' => '>=' }.freeze

      module_function

      # @return [String] e.g. 'query orders index:by_customer (customer_id = "c-1")'
      def build(operation, params, redact: false)
        index = get(params, :index_name)
        parts = [operation, tables(operation, params).join(', ')]
        parts << "index:#{index}" if index
        parts << details(operation, params) unless redact
        # A label that is not valid UTF-8 would make the saved profile unreadable.
        parts.compact.reject(&:empty?).join(' ').force_encoding(Encoding::UTF_8).scrub
      rescue => e
        MiniProfilerDynamoDB.log("DynamoDB profiling label failed: #{e.class}: #{e.message}")
        operation
      end

      # Reads the caller's params with fetch: [] would run a Hash default proc, which can
      # add keys to the request.
      def get(hash, key)
        hash&.fetch(key, nil)
      end

      def tables(operation, params)
        case operation
        when 'batch_get_item', 'batch_write_item'
          (get(params, :request_items) || {}).keys
        when 'transact_get_items', 'transact_write_items'
          (array(get(params, :transact_items)) || []).filter_map { |item| get(item.values.compact.first, :table_name) }.uniq
        else
          [get(params, :table_name)].compact
        end
      end

      def details(operation, params)
        case operation
        when 'query', 'scan'
          conditions(params)
        when 'get_item', 'update_item', 'delete_item'
          (key = key_text(get(params, :key), ', ')) && "(#{key})"
        when 'put_item'
          (key = put_key(get(params, :item), ', ')) && "(#{key})"
        when 'batch_get_item'
          list(get(params, :request_items).values.map { |request| get(request, :keys) }, 'keys') { |key| key_text(key) }
        when 'batch_write_item'
          list(get(params, :request_items).values, 'operations') { |request| write_request(request) }
        when 'transact_get_items'
          list([get(params, :transact_items)], 'keys') { |item| key_text(get(get(item, :get), :key)) }
        when 'transact_write_items'
          list([get(params, :transact_items)], 'operations') { |item| transact_write(item) }
        when 'execute_statement'
          (statement = get(params, :statement)) && "(#{value_text(statement)})"
        end
      end

      def conditions(params)
        names = (get(params, :expression_attribute_names) || {}).transform_keys(&:to_s)
        values = (get(params, :expression_attribute_values) || {}).transform_keys(&:to_s)
        key_expression = get(params, :key_condition_expression)
        filter_expression = get(params, :filter_expression)
        key = key_expression ? substitute(key_expression, names, values) : legacy_conditions(get(params, :key_conditions))
        filter = filter_expression && substitute(filter_expression, names, values)
        parts = [key, filter].compact
        text = parts.empty? ? nil : "(#{parts.join('; ')})"
        [text, ('[next page]' if get(params, :exclusive_start_key))].compact.join(' ')
      end

      # Replaces #name and :value placeholders in one pass, so :v1 never matches inside :v10.
      def substitute(expression, names, values)
        expression.to_s.gsub(/[#:][A-Za-z0-9_]+/) do |token|
          if names.key?(token) then names[token].to_s
          elsif values.key?(token) then value_text(values[token], quote: true)
          else token
          end
        end
      end

      # The older KeyConditions parameter, as an expression.
      def legacy_conditions(conditions)
        return unless conditions

        conditions.map do |name, condition|
          op = get(condition, :comparison_operator).to_s.upcase
          values = array(get(condition, :attribute_value_list)) or next "#{name} [...]"
          vals = values.map { |value| value_text(value, quote: true) }
          case op
          when 'BEGINS_WITH' then "begins_with(#{name}, #{vals[0]})"
          when 'BETWEEN' then "#{name} BETWEEN #{vals[0]} AND #{vals[1]}"
          else "#{name} #{COMPARISONS.fetch(op, op)} #{vals.join(', ')}"
          end
        end.join(' AND ')
      end

      def write_request(request)
        if (put = get(request, :put_request))
          with_verb('put', put_key(get(put, :item)))
        elsif (delete = get(request, :delete_request))
          with_verb('delete', key_text(get(delete, :key)))
        end
      end

      def transact_write(item)
        verb, request = item.find { |_verb, details| details }
        key = verb.to_s == 'put' ? put_key(get(request, :item)) : key_text(get(request, :key))
        with_verb(verb.to_s, key)
      end

      def with_verb(verb, key)
        key ? "#{verb}:#{key}" : verb
      end

      # Takes the call's lists of items; any list that is not an Array shows as [...].
      def list(lists, noun, &label)
        lists = lists.map { |items| array(items) }
        return '[...]' if lists.include?(nil)

        count = lists.sum(&:size)
        return "[#{count} #{noun}]" if count > MAX_LISTED_ITEMS

        items = lists.flatten(1).filter_map(&label)
        "[#{items.join(', ')}]" unless items.empty?
      end

      # The SDK also accepts any Enumerable as a list and reads it itself. One that can be
      # read only once must reach the SDK unread, so only Arrays (and nil) are read here.
      def array(list)
        list.to_a if list.nil? || list.is_a?(Array)
      end

      def key_text(key, separator = ',')
        return if key.nil? || key.empty?

        key.map { |name, value| "#{name}=#{value_text(value)}" }.join(separator)
      end

      def put_key(item, separator = ',')
        key_text((item || {}).select { |name, _value| PUT_KEY_ATTRIBUTES.include?(name.to_s) }, separator)
      end

      # Accepts plain values and typed ones ({ "S" => "abc" }); shows numbers read back from
      # DynamoDB (BigDecimal) without an exponent, binary values as their size and binary sets
      # as their count; cuts long values.
      def value_text(value, quote: false)
        type = value.keys.first.to_s.downcase if value.is_a?(Hash) && value.size == 1
        raw = TYPE_KEYS.include?(type) ? value.values.first : value
        text = if type == 'b' || raw.respond_to?(:read) then binary_text(raw)
               elsif type == 'bs' || (raw.is_a?(Set) && raw.first.respond_to?(:read)) then binary_set_text(raw)
               elsif raw.is_a?(BigDecimal) then raw.to_s('F').delete_suffix('.0')
               else raw.to_s
               end
        text = "#{text[0, 57]}..." if text.length > 60
        quote && raw.is_a?(String) && type != 'b' ? %("#{text}") : text
      end

      # A binary set by its member count; never reads its IOs or enumerates other lists.
      def binary_set_text(raw)
        raw.is_a?(Array) || raw.is_a?(Set) ? "<binary set #{raw.size}>" : '<binary set>'
      end

      # A String or IO by its size; never reads the IO or moves its position.
      def binary_text(raw)
        size = raw.respond_to?(:bytesize) ? raw.bytesize : (raw.size if raw.respond_to?(:size))
        size ? "<binary #{size} bytes>" : '<binary>'
      end
    end

    class Plugin < Seahorse::Client::Plugin
      # Step :initialize, priority 95 runs outside the SDK's retry handler, so a retried call
      # is still one row. Query continuation pages call build_request directly and pass
      # through here too, so every page gets its own row.
      class Handler < Seahorse::Client::Handler
        def call(context)
          return @handler.call(context) unless measuring?

          label = Label.build(context.operation_name.to_s, context.params,
                              redact: Rack::MiniProfiler.redact_sql_queries?)
          Rack::MiniProfiler.step("DynamoDB: #{label}") { timed_call(context, label) }
        end

        private

        def measuring?
          return false unless defined?(::Rack::MiniProfiler.current)

          current = Rack::MiniProfiler.current
          !!(current && current.measure && current.current_timer)
        end

        def timed_call(context, label)
          started = Process.clock_gettime(Process::CLOCK_MONOTONIC)
          response = @handler.call(context)
        rescue => error
          raise
        ensure
          elapsed_ms = ((Process.clock_gettime(Process::CLOCK_MONOTONIC) - started) * 1000.0).round(1)
          record(context, label, response, error, elapsed_ms)
        end

        def record(context, label, response, error, elapsed_ms)
          error ||= response && response.error
          metric = [error ? "error:#{error.class}" : response_metric(response),
                    ("retries:#{context.retries}" if context.retries.positive?)].compact.join(', ')
          Rack::MiniProfiler.record_sql(metric.empty? ? label : "#{label} [#{metric}]", elapsed_ms, nil)
        rescue => e
          MiniProfilerDynamoDB.log("DynamoDB profiling could not record a row: #{e.class}: #{e.message}")
        end

        # Response size in bytes when known, else the number of returned items.
        def response_metric(response)
          http = response && response.context.http_response
          bytes = http ? http.headers['content-length'].to_i : 0
          bytes = http.body.size.to_i if bytes.zero? && http && http.body.respond_to?(:size)
          return "#{bytes} bytes" if bytes.positive?

          items = item_count(response && response.data)
          "#{items} items" if items.positive?
        end

        def item_count(data)
          return 0 unless data
          return 1 if data.respond_to?(:item) && data.item
          return data.items.size if data.respond_to?(:items) && data.items
          return data.responses.values.sum(&:size) if data.respond_to?(:responses) && data.responses.respond_to?(:values)

          0
        end
      end

      handler(Handler, step: :initialize, priority: 95)
    end
  end

  Aws::DynamoDB::Client.add_plugin(MiniProfilerDynamoDB::Plugin)
end
```

## Notes

- Labels contain key values and query values. Show the profiler only to people who may see that data. While a snapshot is recorded with `snapshots_redact_sql_queries` on (the default), labels keep only operation, table and index.
- Each SDK call is one step and one row. A paginated query gets one row per page, and every page after the first is marked `[next page]`. A retried call stays one row, with `retries:N`. A failed call records `error:<class>` and keeps the SDK's error behavior: the error is raised by default, and with `raise_response_errors: false` the response carries it and the row still shows `error:<class>`. A call the SDK rejects before sending it, such as one with invalid params, also gets an error row, and its `ArgumentError` is raised even with `raise_response_errors: false`. On rack-mini-profiler versions that count database round trips, each row counts as one, so that count is SDK calls, not HTTP exchanges.
- Batches and transactions list up to ten keys, then only a count (`MAX_LISTED_ITEMS`). A list passed as an Enumerable other than an Array shows as `[...]`, so the SDK reads it untouched; a transaction then also shows no table names. Gets, updates, deletes and condition checks show their `Key`; a put shows the item attributes named in `PUT_KEY_ATTRIBUTES`, or just `put` when it has none of them. Set that list to your tables' key attribute names. PartiQL `execute_statement` shows its statement; `batch_execute_statement` and `execute_transaction` show only the operation name. Other operations show the operation and its `table_name` when the call has one.
- Outside a profiled request, or without rack-mini-profiler loaded, the handler returns at once, so the plugin can stay installed in every environment.
- Only calls made in the thread or fiber that serves the page are shown; calls from background threads, thread pools or child fibers get no step or row.
- When the gem's built-in Net::HTTP patch is active, each `Net::HTTP#request` call the SDK makes adds a nested `Net::HTTP POST /` step under the `DynamoDB:` step, so a `DynamoDB:` step can contain zero, one or several of them; the SQL summary is not affected. The [Net::HTTP integration](https://github.com/MiniProfiler/rack-mini-profiler/wiki/Rails-Integration-for-more-insightful-Net:HTTP-Request-Profiling) replaces that patch and skips requests made inside a `DynamoDB:` step, so nothing is shown twice. The [OpenSearch integration](https://github.com/MiniProfiler/rack-mini-profiler/wiki/Rails-Integration-for-OpenSearch-Profiling) works the same way with `OpenSearch:` steps.
