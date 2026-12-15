This initializer gives every outbound `Net::HTTP` request its own MiniProfiler step, labeled with the service, method and path, so you can see which calls to S3, other AWS services or third-party APIs a page made and how long each request took, not counting the initial connection. It leaves out requests made inside a step of the [DynamoDB](Rails-Integration-for-DynamoDB-Profiling) and [OpenSearch](Rails-Integration-for-OpenSearch-Profiling) integrations, which already show them.

## Requirements

- rack-mini-profiler 5.0.2 or later (tested on 5.0.2), with its built-in `Net::HTTP` patch turned off (see Setup).
- Ruby 4.0 (tested on 4.0.10 with net-http 0.11.0).
- A Rails app, only for the file location; the code itself uses no Rails API.
- rack-mini-profiler already loaded and set up in the app. Where it is not loaded (for example, in tests when the gem is in a development-only Gemfile group), the initializer does nothing.
- Any client that sends through `Net::HTTP#request` is covered, including the AWS SDK for Ruby and Faraday's default adapter.

## What you see

Step names as the initializer produces them:

```text
HTTP GET localhost:3001/search
HTTP GET api.example.com/v1/orders
HTTP GET api.example.com:8443/v1/orders
S3: GET /photos/1.jpg
```

A request inside a `DynamoDB: …` or `OpenSearch: …` step adds no step of its own.

## Setup

1. Turn off the gem's own `Net::HTTP` patch, or requests show duplicate steps. The gem reads `RACK_MINI_PROFILER_PATCH_NET_HTTP` once, when it is first required (usually at `Bundler.require` in `config/application.rb`), so set it before that: export it in the shell that starts the app, or put `ENV['RACK_MINI_PROFILER_PATCH_NET_HTTP'] ||= 'false'` at the top of `config/boot.rb`. A value loaded later, for example from a `.env` file during Rails configuration, comes too late. The initializer prints a warning when the gem's patch is still active.

2. Add `config/initializers/net_http_profiler.rb`. If the Gemfile loads the gem with `require: false` and an initializer requires it (README section [Rails and manual initialization](https://github.com/MiniProfiler/rack-mini-profiler#rails-and-manual-initialization)), this file must load after that one. Rails loads initializers in alphabetical order, so give this file a name that sorts later (for example, `rack_mini_profiler_net_http.rb` after the generator's `rack_mini_profiler.rb`), or put the code at the end of that initializer.

```ruby
# Shows one MiniProfiler step per outbound Net::HTTP request, labeled by service.
# Needs RACK_MINI_PROFILER_PATCH_NET_HTTP=false before rack-mini-profiler loads.
return unless defined?(Rack::MiniProfiler.step) # rack-mini-profiler is not loaded in this environment

require 'net/http'

module NetHttpProfiler
  # Host pattern => label prefix; the first match wins. Add your own.
  SERVICES = {
    /(\A|\.)s3[.-](.+\.)?amazonaws\.com\z/ => 'S3',
    /\Asqs\..+\.amazonaws\.com\z/ => 'SQS',
    /\Asns\..+\.amazonaws\.com\z/ => 'SNS',
    /\Alambda\..+\.amazonaws\.com\z/ => 'Lambda',
    /\Aapi\.github\.com\z/ => 'GitHub',
    /(\A|\.)googleapis\.com\z/ => 'Google',
  }.freeze

  # The DynamoDB and OpenSearch integrations already show requests made inside their steps.
  SKIP_STEPS = ['DynamoDB: ', 'OpenSearch: '].freeze
  LOCAL_HOSTS = ['localhost', '127.0.0.1', '::1'].freeze

  def self.label(host, port, req)
    path = req.path.to_s.split('?', 2).first # the query string can carry tokens or personal data
    service = SERVICES.find { |pattern, _| pattern.match?(host) }&.last
    return "#{service}: #{req.method} #{path}" if service

    host = 'localhost' if LOCAL_HOSTS.include?(host)
    host = "[#{host}]" if host.include?(':') && !host.start_with?('[') # IPv6 literal
    host = "#{host}:#{port}" unless [80, 443].include?(port)
    "HTTP #{req.method} #{host}#{path}"
  end

  # True when this step, or any step it is nested in, is a DynamoDB or OpenSearch step.
  def self.in_datastore_step?(timer)
    while timer
      return true if timer.name.to_s.start_with?(*SKIP_STEPS)

      timer = timer.parent
    end
    false
  end

  def request(req, *args, &block)
    profiler = Rack::MiniProfiler.current
    # An unstarted session starts itself and calls #request again; only that inner call gets a step.
    return super unless started? && profiler&.measure
    return super if NetHttpProfiler.in_datastore_step?(profiler.current_timer)

    label = begin
      # Invalid UTF-8 (from a binary path) would keep the profile from being saved as JSON.
      String.new(NetHttpProfiler.label(address.to_s, port, req), encoding: Encoding::UTF_8).scrub
    rescue StandardError
      "HTTP #{req.method}" # a label that cannot be built never fails the request
    end
    Rack::MiniProfiler.step(label) { super }
  end
end

if Net::HTTP.method_defined?(:request_with_mini_profiler) ||
   (defined?(NetHTTPWithMiniProfiler) && Net::HTTP < NetHTTPWithMiniProfiler)
  warn 'net_http_profiler: rack-mini-profiler still patches Net::HTTP, so requests show duplicate steps. ' \
       'Set RACK_MINI_PROFILER_PATCH_NET_HTTP=false before the gem loads (top of config/boot.rb).'
end

Net::HTTP.prepend(NetHttpProfiler)
```

## Notes

- Labels contain hosts and paths, and paths often carry ids, object keys or names. The query string is dropped, but only show the profiler to people who may see that data.
- Each call to `Net::HTTP#request` is one step. A paginated listing shows one step per page. A retry by the client (an SDK or library calling `#request` again) and a redirect the client follows each add another step. net-http's own retry of an idempotent request (such as GET) after a dropped connection stays inside the same step. The response status is not part of the label.
- The initial connection (DNS lookup, TCP connect, TLS handshake) opens in `Net::HTTP#start`, before `#request`, so it is not inside the step; that time counts toward the enclosing step. If it fails (connection refused, DNS error, open timeout), no step is added. When a kept-alive connection has closed or expired, net-http reconnects inside `#request`, so that reconnect is inside the step. A request that fails after its step starts (read timeout, connection reset) keeps its step, and the error reaches your code unchanged.
- Only requests made in the thread or fiber that serves the page are shown; requests from background threads, thread pools or child fibers get no step.
- Requests made inside a `DynamoDB: …` or `OpenSearch: …` step, even with other steps in between, are skipped because those two integrations already show them. The skip goes by step name, so it also hides other requests made inside such a step, such as a credential refresh the SDK makes during the call, or a request inside one of your own steps whose name starts with `DynamoDB: ` or `OpenSearch: `; their time stays inside the enclosing step. Without those integrations, DynamoDB and OpenSearch requests show as plain HTTP steps. To leave out requests to a host, add a line such as `return super if address.to_s == 'metrics.example.com'` to `request`, before the `step` call.
- This replaces the gem's built-in `Net::HTTP GET /path` step. Calling `Rack::MiniProfiler.unprofile_method(Net::HTTP, :request)` is not a substitute for the environment variable: it removes only the gem's default alias-based patch, not the prepend-based one (`require: ['prepend_net_http_patch', ...]`), and it resets `request` to the version from before the gem loaded, which also drops any alias-based patch another library added after the gem.
- The module uses `prepend`. A library that later patches `Net::HTTP#request` with `alias_method` causes `SystemStackError`. Configure that library to use `prepend`, or make sure it patches before this initializer runs. The README section "`Net::HTTP` stack level too deep errors" explains the conflict, but its Gemfile change only affects the gem's own patch, which this setup turns off.
- rack-mini-profiler 5.0.2 and later HTML-escape step names; on older versions, step names render as raw HTML.
