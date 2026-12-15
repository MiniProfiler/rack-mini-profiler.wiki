This initializer shows each OpenSearch request made while rack-mini-profiler profiles a page, in the thread or fiber that serves the page, as an `OpenSearch: <label>` step and as one row in the SQL summary. Without it, OpenSearch requests appear at most as `Net::HTTP POST /products/_search` steps, with no query, hit count or row in the SQL summary.

## Requirements

Tested with:

- rack-mini-profiler 5.0.2. Since 5.0.2 the gem HTML-escapes step names itself, so this code does not escape them. On older versions step names render as raw HTML.
- opensearch-ruby 3.4.0. The code patches `OpenSearch::Transport::Client#perform_request`, which `OpenSearch::Client` and `OpenSearch::Aws::Sigv4Client` (opensearch-aws-sigv4 1.3.0) both call.
- Ruby 4.0.
- Rails: the code uses only `Rails.application.config.after_initialize`, to apply the patch once every initializer has run. Without Rails it applies the patch as soon as the file is loaded, so load it after rack-mini-profiler.

## What you see

One row per transport call in the SQL summary, and the same label without the response part as a step in the timeline, for example `OpenSearch: index [products] id:42`. The timeline shortens step names to 45 characters and shows the full name on hover. A hit count that starts with `>=` is a lower bound: the cluster stopped counting there (`track_total_hits`). The size in brackets is the response's `Content-Length`. Without that header it is the size of the body when the client kept it as text, as for `_cat` responses, and it is left out otherwise. Only positive sizes are shown. Example rows, with sizes from small test responses:

```text
search [products] (query:{bool:[must,filter]}, aggs:{terms:category}, size:0) (took:3ms, 42 hits, [84 bytes])
msearch [2 queries] (took:4ms, [55 bytes])
bulk [2 index, 1 update, 1 delete] (took:7ms, [36 bytes])
index [products] id:42 ([51 bytes])
search [missing] (query:{match_all}) error:OpenSearch::Transport::Transport::Errors::NotFound
```

## Setup

Add `config/initializers/opensearch_profiler.rb`:

```ruby
# config/initializers/opensearch_profiler.rb
#
# Shows each OpenSearch request made while rack-mini-profiler (>= 5.0.2)
# profiles a page as an "OpenSearch: <label>" step and as one row in the SQL summary.

require 'json'

module MiniProfilerOpenSearch
  # Prepended to OpenSearch::Transport::Client only. OpenSearch::Client forwards
  # perform_request to it, so patching both would count every request twice.
  module TransportClientPatch
    def perform_request(method, path, params = {}, body = nil, headers = nil)
      return super unless MiniProfilerOpenSearch.measuring?

      operation, label = MiniProfilerOpenSearch.label(method, path, params, body, redact: ::Rack::MiniProfiler.redact_sql_queries?)
      ::Rack::MiniProfiler.step("OpenSearch: #{label}") do
        started = Process.clock_gettime(Process::CLOCK_MONOTONIC)
        begin
          response = super
        rescue StandardError => e
          MiniProfilerOpenSearch.record(label, operation, started, error: e)
          raise
        end
        MiniProfilerOpenSearch.record(label, operation, started, response: response)
        response
      end
    end
  end

  ENDPOINTS = {
    '_search' => 'search', '_msearch' => 'msearch', '_bulk' => 'bulk', '_count' => 'count',
    '_refresh' => 'refresh', '_delete_by_query' => 'delete_by_query', '_update_by_query' => 'update_by_query',
  }.freeze
  DOCUMENT_ACTIONS = { '_create' => 'create', '_update' => 'update' }.freeze
  DOC_METHODS = { 'GET' => 'get', 'HEAD' => 'exists', 'DELETE' => 'delete', 'PUT' => 'index', 'POST' => 'index' }.freeze
  BULK_ACTIONS = %w[index create update delete].freeze
  # The response fields shown per operation. Other responses, such as get_source, which
  # returns the document itself, show only their size.
  RESPONSE_FIELDS = {
    'search' => %w[took hits], 'msearch' => %w[took], 'bulk' => %w[took],
    'update_by_query' => %w[took created updated deleted], 'delete_by_query' => %w[took created updated deleted],
  }.freeze

  module_function

  # Requires opensearch itself, so the patch also applies when the Gemfile says
  # require: false. Prepending the same module twice is a no-op in Ruby.
  def install
    return unless defined?(::Rack::MiniProfiler.current) # mini_profiler/version alone defines the class only

    begin
      require 'opensearch'
    rescue LoadError
      return
    end
    ::OpenSearch::Transport::Client.prepend(TransportClientPatch)
  end

  def measuring?
    current = ::Rack::MiniProfiler.current
    !!(current && current.measure && current.current_timer)
  end

  # One SQL-summary row per transport call. A profiler-side failure never reaches the app.
  def record(label, operation, started, response: nil, error: nil)
    elapsed_ms = ((Process.clock_gettime(Process::CLOCK_MONOTONIC) - started) * 1000.0).round(1)
    detail = error ? "error:#{error.class}" : response_info(response, operation)
    ::Rack::MiniProfiler.record_sql("#{label} #{detail}".strip, elapsed_ms, nil)
  rescue StandardError
    nil
  end

  # Returns the operation (nil if not recognized) and the label: "search [products]
  # (query:{term:{status:active}}, size:20)", "index [products] id:42", or "METHOD /path"
  # for a request it does not recognize. With redact, only the operation and index
  # ("search [products]"), or the method and first path segment.
  def label(method, raw_path, params, body, redact: false)
    method = method.to_s.upcase
    path = String.new(raw_path.to_s, encoding: Encoding::UTF_8).scrub.partition('?').first # a query string can hold values; it never goes into a label
    path = "/#{path}" unless path.start_with?('/') # the client sends "products/_search"
    params = {} unless params.is_a?(Hash)
    segments = path.split('/').reject(&:empty?)
    index = segments.first unless segments.empty? || segments.first.start_with?('_')
    operation = ENDPOINTS[segments.last]
    document_id = nil
    if operation.nil? && index
      operation = DOCUMENT_ACTIONS[segments[1]] || (DOC_METHODS[method] if segments[1] == '_doc')
      operation = 'create' if operation == 'index' && get(params, :op_type).to_s == 'create' # client.create
      document_id = segments[2]
    end
    text = if operation.nil?
             redact ? "#{method} /#{segments.first}" : "#{method} #{path}"
           else
             base = index ? "#{operation} [#{index}]" : operation
             redact ? base : base + label_details(operation, params, body, document_id)
           end
    [operation, String.new(text, encoding: Encoding::UTF_8).scrub] # invalid UTF-8 in a body must not break the row
  rescue StandardError
    [nil, redact || path.nil? ? method : "#{method} #{path}".scrub]
  end

  def label_details(operation, params, body, document_id)
    case operation
    when 'search', 'count' then search_details(operation, params, body)
    when 'msearch' then body.is_a?(String) ? " [#{body.each_line.count { |line| !blank?(line) } / 2} queries]" : ''
    when 'bulk' then bulk_details(body)
    when 'delete_by_query', 'update_by_query'
      query = describe_query(get(parse(body) || {}, :query))
      query ? " query:#{query}" : ''
    else
      document_id ? " id:#{truncate(document_id, 40)}" : ''
    end
  end

  # The URL parameters q, size and from override the body in _search, as the cluster
  # applies them; _count reads q only when there is no body.
  def search_details(operation, params, body)
    body = nil if body.is_a?(String) && blank?(body) # the Sigv4 client sends "" for no body
    params = {} if operation == 'count' && body
    body = parse(body) || {}
    details = []
    if (text = get(params, :q))
      details << "q:#{truncate(text, 30)}"
    elsif (query = describe_query(get(body, :query)))
      details << "query:#{query}"
    end
    aggs = describe_aggs(get(body, :aggs) || get(body, :aggregations))
    details << "aggs:#{aggs}" if aggs
    size = get(params, :size) || get(body, :size)
    from = get(params, :from) || get(body, :from)
    details << "size:#{size}" if size
    details << "from:#{from}" if from.to_i.positive?
    details.empty? ? '' : " (#{details.join(', ')})"
  end

  def describe_query(query)
    return unless query.is_a?(Hash) && !query.empty?

    type, spec = query.first
    spec = {} unless spec.is_a?(Hash)
    case type.to_s
    when 'match', 'term'
      field, value = spec.first
      value = get(value, :query) || get(value, :value) if value.is_a?(Hash)
      field ? "{#{type}:{#{field}:#{truncate(value, 20)}}}" : "{#{type}}"
    when 'bool'
      clauses = %w[must should filter must_not].select { |clause| get(spec, clause) }
      clauses.empty? ? '{bool}' : "{bool:[#{clauses.join(',')}]}"
    when 'query_string'
      text = get(spec, :query)
      text ? "{query_string:#{truncate(text, 30)}}" : '{query_string}'
    when 'range'
      spec.empty? ? '{range}' : "{range:#{spec.keys.first}}"
    else
      "{#{type}}"
    end
  end

  def describe_aggs(aggs)
    return unless aggs.is_a?(Hash)

    types = aggs.values.filter_map do |agg|
      next unless agg.is_a?(Hash)

      type, spec = agg.find { |key, _| !%w[aggs aggregations].include?(key.to_s) }
      next unless type

      field = get(spec, :field) if spec.is_a?(Hash)
      type.to_s == 'terms' && field ? "terms:#{field}" : type.to_s
    end
    "{#{types.join(',')}}" unless types.empty?
  end

  # Counts action lines only; the source line after index, create and update is skipped
  # unparsed. Reads one line at a time, so a large body is never split into an array.
  def bulk_details(body)
    return '' unless body.is_a?(String)

    counts = Hash.new(0)
    source_line_next = false
    body.each_line do |line|
      next if blank?(line)

      if source_line_next
        source_line_next = false
        next
      end
      action = parse(line)&.keys&.first.to_s
      next unless BULK_ACTIONS.include?(action)

      counts[action] += 1
      source_line_next = action != 'delete'
    end
    parts = BULK_ACTIONS.filter_map { |action| "#{counts[action]} #{action}" if counts[action].positive? }
    parts.empty? ? '' : " [#{parts.join(', ')}]"
  end

  def response_info(response, operation)
    raw = response.respond_to?(:body) ? response.body : nil
    fields = RESPONSE_FIELDS.fetch(operation, [])
    body = parse(raw) || {}
    info = []
    info << "took:#{get(body, :took)}ms" if fields.include?('took') && get(body, :took)
    hits = get(body, :hits) if fields.include?('hits')
    total = get(hits, :total) if hits.is_a?(Hash)
    if total.is_a?(Hash)
      lower_bound = get(total, :relation) == 'gte' # the cluster stopped counting (track_total_hits)
      total = get(total, :value)
    end
    info << "#{'>=' if lower_bound}#{total} hits" if total
    (fields & %w[created updated deleted]).each { |key| info << "#{key}:#{get(body, key)}" if get(body, key) }
    # Content-Length, else the size of a body the client kept as a String. The client has
    # already parsed JSON bodies; re-encoding one would add to the step's time.
    length = response.headers['content-length'] if response.respond_to?(:headers) && response.headers
    bytes = length ? length.to_i : (raw.bytesize if raw.is_a?(String))
    info << "[#{format_bytes(bytes)}]" if bytes.to_i.positive?
    info.empty? ? '' : "(#{info.join(', ')})"
  rescue StandardError
    ''
  end

  def format_bytes(bytes)
    return "#{bytes} bytes" if bytes < 1024
    return "#{(bytes / 1024.0).round(1)}KB" if bytes < 1024 * 1024

    "#{(bytes / (1024.0 * 1024.0)).round(1)}MB"
  end

  def parse(body)
    return body if body.is_a?(Hash)

    parsed = JSON.parse(body) if body.is_a?(String)
    parsed if parsed.is_a?(Hash)
  rescue JSON::ParserError
    nil
  end

  # lstrip, not strip: strip raises on a line with invalid UTF-8.
  def blank?(line)
    line.lstrip.empty?
  end

  # fetch, not []: [] runs a Hash default proc, which can add keys to the caller's
  # body before the client sends it.
  def get(hash, key)
    hash.fetch(key.to_s) { hash.fetch(key.to_sym, nil) }
  end

  def truncate(value, max)
    text = value.to_s
    text.length > max ? "#{text[0, max - 3]}..." : text
  end
end

# In Rails, wait until every initializer has run.
if defined?(Rails.application)
  Rails.application.config.after_initialize { MiniProfilerOpenSearch.install }
else
  MiniProfilerOpenSearch.install
end
```

## Notes

- Labels contain index names, document IDs and query values. Only let people who may see that data use the profiler. While a snapshot is recorded with `snapshots_redact_sql_queries` on (the default), the step names from this code keep only operation and index, or method and first path segment for requests the code does not recognize, and the gem hides the text of their rows. The gem's built-in Net::HTTP patch, when active, is not redacted: its nested step keeps the full path and any query string, for example `Net::HTTP GET /products/_doc/42`. To redact the whole tree, turn that patch off; the [Net::HTTP page](https://github.com/MiniProfiler/rack-mini-profiler/wiki/Rails-Integration-for-more-insightful-Net:HTTP-Request-Profiling) replaces it.
- Only requests made in the thread or fiber that serves the page are shown; requests from background threads, thread pools or child fibers get no step or row.
- Each transport call is one row: every page of a paginated search (`from`/`size`, `search_after` or a scroll) gets its own row. Retries made by the transport (`retry_on_failure`) happen inside one call, so they stay in one row whose time includes them. On rack-mini-profiler versions that count database round trips, each row counts as one.
- A transport exception gets a row ending in `error:<exception class>` and is re-raised to the client library, which may handle it itself: by default `exists` returns false for a missing document, yet its row shows the error. A status the request ignores, as with `ignore: 404`, raises nothing and gets a normal row. Bulk and msearch responses with per-item failures return normally and record no error.
- The first call through a new `OpenSearch::Client` also shows a `GET /` row: the client checks the cluster's version once before its first request (`OpenSearch::Aws::Sigv4Client` skips this check).
- Requests the code does not recognize are labeled with method and path, without the query string, for example `GET /_cluster/health` or `POST /_search/scroll`.
- An ordinary `client.create` without an ID sends the same `POST /products/_doc` request as `index`, so it is labeled `index`. A request with `op_type=create` is labeled `create`.
- Only `OpenSearch::Transport::Client` is patched. `OpenSearch::Client` forwards `perform_request` to it through `method_missing`, so patching both counted every request twice.
- When the gem's built-in Net::HTTP patch is active and the client uses Net::HTTP, each `Net::HTTP#request` call adds a nested step, for example `Net::HTTP POST /products/_search`. An OpenSearch step can contain zero, one or several of them; another Faraday adapter adds none. They record no SQL row, so the count stays one per transport call. The [Net::HTTP page](https://github.com/MiniProfiler/rack-mini-profiler/wiki/Rails-Integration-for-more-insightful-Net:HTTP-Request-Profiling) skips requests made inside an `OpenSearch: ` or `DynamoDB: ` step, so with it and the [DynamoDB page](https://github.com/MiniProfiler/rack-mini-profiler/wiki/Rails-Integration-for-DynamoDB-Profiling) installed, each call still shows up once.
