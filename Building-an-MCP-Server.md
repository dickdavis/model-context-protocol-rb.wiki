# Building an MCP Server

Build a simple MCP server by registering your prompts, resources, resource templates, and tools. Then, configure and run the server. Messages from the MCP client will be routed to the appropriate custom handler. This SDK provides several classes that should be used to build your handlers.

> **Looking for a quick start?** See the [Quick Start with Rails](Quick-Start-with-Rails) guide for a complete Rails integration example.

## STDIO Transport (Default)

For command-line MCP servers that communicate via standard input/output:

```ruby
server = ModelContextProtocol::Server.with_stdio_transport do |config|
  # Name of the MCP server (intended for programmatic use)
  config.name = "MCPDevelopmentServer"

  # Version of the MCP server
  config.version = "1.0.0"

  # Optional: human-readable display name for the MCP server
  config.title = "My Awesome Server"

  # Optional: instuctions for how the MCP server should be used by LLMs
  config.instructions = <<~INSTRUCTIONS
    This server provides file system access and development tools.

    Key capabilities:
    - Read and write files in the project directory
    - Execute shell commands for development tasks
    - Analyze code structure and dependencies

    Use this server when you need to interact with the local development environment.
  INSTRUCTIONS

  # Configure pagination options for the following methods:
  # prompts/list, resources/list, resource_template/list, tools/list
  config.pagination = {
    default_page_size: 50,   # Default items per page
    max_page_size: 500,      # Maximum allowed page size
    cursor_ttl: 1800         # Cursor expiry in seconds (30 minutes)
  }

  # Disable pagination support (enabled by default)
  # config.pagination = false

  # Optional: require specific environment variables to be set
  config.require_environment_variable("API_KEY")

  # Optional: set environment variables programmatically
  config.set_environment_variable("DEBUG_MODE", "true")

  # Optional: provide prompts, resources, and tools with contextual variables
  config.context = {
    user_id: "123456",
    request_id: SecureRandom.uuid
  }

  # Register prompts, resources, resource templates, and tools
  config.registry do
    prompts do
      register TestPrompt
    end

    resources do
      register TestResource
    end

    resource_templates do
      register TestResourceTemplate
    end

    tools do
      register TestTool
    end
  end
end

# Start the MCP server
server.start
```

## Streamable HTTP Transport

For HTTP-based MCP servers (e.g., Rails applications), use the streamable HTTP transport. This uses only 2 background threads regardless of concurrent connections.

### Configure the Server

Configure the MCP server in an initializer. Redis configuration is included directly in the transport configuration block:

```ruby
# config/initializers/model_context_protocol.rb

ModelContextProtocol::Server.with_streamable_http_transport do |config|
  config.name = "MyMCPServer"
  config.version = "1.0.0"

  # Redis configuration (required for streamable HTTP transport)
  config.redis_url = ENV.fetch("REDIS_URL")
  config.redis_pool_size = 20

  config.registry do
    prompts do
      register MyPrompt
    end

    resources do
      register MyResource
    end

    tools do
      register MyTool
    end
  end
end
```

### Configure Puma

If your app uses Puma as the web server, use the provided plugin to manage the MCP server lifecycle. The plugin handles both single mode (development) and clustered mode (production):

```ruby
# config/puma.rb
plugin :mcp
```

Alternatively, you can manually manage the MCP server lifecycle. This configuration works for both single mode (development) and clustered mode (production).

In clustered mode, Puma forks worker processes. Background threads don't survive the fork, so each worker must start the MCP server after forking. In single mode, there's no forking, so setup happens directly.

```ruby
# config/puma.rb

workers ENV.fetch("WEB_CONCURRENCY", 0).to_i

mcp_start = ->(*) { ModelContextProtocol::Server.start unless ModelContextProtocol::Server.running? }
mcp_shutdown = ->(*) { ModelContextProtocol::Server.shutdown }

# Clustered mode: workers fork, so start threads after fork
on_worker_boot(&mcp_start)
on_worker_shutdown(&mcp_shutdown)

# Single mode: start directly (no forking)
if ENV.fetch("WEB_CONCURRENCY", 0).to_i.zero?
  mcp_start.call
  at_exit(&mcp_shutdown)
end
```

### Serve (per request)

```ruby
# In your controller
def handle
  result = ModelContextProtocol::Server.serve(
    env: request.env,
    session_context: { user_id: current_user.id }
  )

  response.headers.merge!(result[:headers]) if result[:headers]

  if result[:stream]
    result[:stream_proc]&.call(response.stream)
  else
    render json: result[:json], status: result[:status] || 200
  end
ensure
  response.stream.close rescue nil
end
```

### Session Context

The `session_context` passed to `Server.serve` is automatically merged with `config.context` and available via the `context` method in handlers:

```ruby
class MyTool < ModelContextProtocol::Server::Tool
  define do
    name "my_tool"
    description "Example tool"
    input_schema do
      { type: "object", properties: {} }
    end
  end

  def call
    user_id = context[:user_id]
    # Use for authorization, logging, etc.
    respond_with content: text_content(text: "Done")
  end
end
```

## Server Configuration Options

The following table details all available configuration options for the MCP server:

| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `name` | String | Yes | - | Name of the MCP server for programmatic use |
| `version` | String | Yes | - | Version of the MCP server |
| `title` | String | No | - | Human-readable display name for the MCP server |
| `instructions` | String | No | - | Instructions for how the MCP server should be used by LLMs |
| `pagination` | Hash/Boolean | No | See pagination table | Pagination configuration (or `false` to disable) |
| `context` | Hash | No | `{}` | Contextual variables available to prompts, resources, and tools |
| `registry` | Block | Yes | - | Block defining prompts, resources, and tools |

## Pagination Configuration Options

When `pagination` is set to a Hash, the following options are available:

| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `default_page_size` | Integer | No | `50` | Default number of items per page |
| `max_page_size` | Integer | No | `500` | Maximum allowed page size |
| `cursor_ttl` | Integer | No | `1800` | Cursor expiry time in seconds (30 minutes) |

**Note:** Set `config.pagination = false` to completely disable pagination support.

## Transport Types

The transport type is determined by which factory method you use:

- `Server.with_stdio_transport` — for command-line MCP servers that communicate via stdin/stdout
- `Server.with_streamable_http_transport` — for HTTP-based MCP servers (e.g., Rails applications)

### Streamable HTTP Configuration Options

When using `Server.with_streamable_http_transport`, the following additional options are available on the configuration:

| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `redis_url` | String | Yes | - | Redis connection URL (`redis://` or `rediss://`) |
| `redis_pool_size` | Integer | No | `20` | Connection pool size |
| `redis_pool_timeout` | Integer | No | `5` | Pool checkout timeout in seconds |
| `redis_enable_reaper` | Boolean | No | `true` | Enable connection reaping |
| `redis_reaper_interval` | Integer | No | `60` | Reaper check interval in seconds |
| `redis_idle_timeout` | Integer | No | `300` | Idle connection timeout in seconds |
| `redis_ssl_params` | Hash | No | `nil` | SSL parameters for `rediss://` URLs |
| `require_sessions` | Boolean | No | `true` | Require MCP session IDs for all requests |
| `validate_origin` | Boolean | No | `true` | Validate Origin header for CSRF protection |
| `allowed_origins` | Array | No | localhost variants | List of permitted CORS origins |
| `session_ttl` | Integer | No | `3600` | Session timeout in seconds (1 hour) |
| `ping_timeout` | Integer | No | `10` | Ping response timeout in seconds |

### Class-Level API Reference

The following class-level methods delegate to the singleton `Server.instance`, which is automatically set by the factory methods:

| Method | Description |
|--------|-------------|
| `Server.with_stdio_transport { \|config\| ... }` | Create server with stdio transport |
| `Server.with_streamable_http_transport { \|config\| ... }` | Create server with streamable HTTP transport |
| `Server.start` | Start the server's transport layer |
| `Server.serve(env:, session_context:)` | Handle an HTTP request (streamable HTTP only) |
| `Server.shutdown` | Stop background threads and clean up |
| `Server.configured?` | Check if a server instance has been configured |
| `Server.running?` | Check if the server's transport is active |
| `Server.reset!` | Shutdown and clear the instance (useful in tests) |

## Redis Configuration

The streamable HTTP transport requires Redis. Redis options are configured directly in the `with_streamable_http_transport` block using the `redis_*` attributes:

```ruby
ModelContextProtocol::Server.with_streamable_http_transport do |config|
  config.name = "MyMCPServer"
  config.version = "1.0.0"

  config.redis_url = ENV.fetch("REDIS_URL")
  config.redis_pool_size = 20
  config.redis_pool_timeout = 5
  config.redis_enable_reaper = true
  config.redis_reaper_interval = 60
  config.redis_idle_timeout = 300

  config.registry do
    # ...
  end
end
```

| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `redis_url` | String | Yes | - | Redis connection URL (`redis://` or `rediss://`) |
| `redis_pool_size` | Integer | No | `20` | Connection pool size |
| `redis_pool_timeout` | Integer | No | `5` | Pool checkout timeout in seconds |
| `redis_enable_reaper` | Boolean | No | `true` | Enable connection reaping |
| `redis_reaper_interval` | Integer | No | `60` | Reaper check interval in seconds |
| `redis_idle_timeout` | Integer | No | `300` | Idle connection timeout in seconds |
| `redis_ssl_params` | Hash | No | `nil` | SSL parameters passed to the Redis client (only applied for `rediss://` URLs) |

### SSL Configuration for Hosted Redis

Some hosted Redis providers (such as Heroku Redis) use self-signed certificates for SSL connections. If you encounter certificate verification errors like `SSL_connect returned=1 errno=0 ... certificate verify failed (self-signed certificate in certificate chain)`, you can configure SSL parameters to allow these connections:

```ruby
ModelContextProtocol::Server.with_streamable_http_transport do |config|
  # ...
  config.redis_url = ENV.fetch("REDIS_URL")
  config.redis_ssl_params = { verify_mode: OpenSSL::SSL::VERIFY_NONE }
end
```

**Note:** The `redis_ssl_params` option is only applied when the Redis URL uses the `rediss://` scheme (Redis over SSL). For standard `redis://` connections, this option is ignored.

## Server Logging Configuration

Server logging can be configured globally to customize how your MCP server writes debug and operational logs. This logging is separate from client logging (which sends messages to MCP clients via the protocol) and is used for server-side debugging, monitoring, and troubleshooting:

```ruby
ModelContextProtocol::Server.configure_server_logging do |config|
  config.logdev = $stderr           # or a file path like '/var/log/mcp-server.log'
  config.level = Logger::INFO       # Logger::DEBUG, Logger::INFO, Logger::WARN, Logger::ERROR, Logger::FATAL
  config.progname = "MyMCPServer"   # Program name for log entries
  config.formatter = proc do |severity, datetime, progname, msg|
    "#{datetime.strftime('%Y-%m-%d %H:%M:%S')} #{severity} [#{progname}] #{msg}\n"
  end
end
```

| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `logdev` | IO/String | No | `$stderr` | Log destination (IO object or file path) |
| `level` | Integer | No | `Logger::INFO` | Minimum log level to output |
| `progname` | String | No | `"MCP-Server"` | Program name for log entries |
| `formatter` | Proc | No | Default timestamp format | Custom log formatter |

**Note:** When using `:stdio` transport, server logging must not use `$stdout` as it conflicts with the MCP protocol communication. Use `$stderr` or a file instead.

## Registry Configuration Options

The registry is configured using `config.registry` with a block and supports the following block types:

| Block Type | Options | Description |
|------------|---------|-------------|
| `prompts` | - | Register prompt handlers |
| `resources` | `subscribe: Boolean` | Register resource handlers with optional subscriptions |
| `resource_templates` | - | Register resource template handlers |
| `tools` | - | Register tool handlers |

Within each block, use `register ClassName` to register your handlers.

**Example:**
```ruby
config.registry do
  prompts do
    register MyPrompt
    register AnotherPrompt
  end

  resources subscribe: true do
    register MyResource
  end

  tools do
    register MyTool
  end
end
```

## List Changed Notifications

When using the Streamable HTTP transport, the server automatically supports list changed notifications for prompts, resources, and tools. This feature allows the server to notify connected clients when the available handlers change between requests.

**How it works:**

1. When a session is created during initialization, the server stores the current list of registered handler names in Redis
2. On subsequent requests for that session, the server compares the current handlers against the stored list
3. If handlers have been added or removed, the server sends the appropriate notification:
   - `notifications/prompts/list_changed`
   - `notifications/resources/list_changed`
   - `notifications/tools/list_changed`
4. The stored handler list is then updated for future comparisons

**Use cases:**

- **Permission-based access**: Different users may have access to different tools based on their subscription tier or role
- **Feature flags**: Enable or disable handlers based on feature flags without restarting the server
- **Dynamic registration**: Add or remove handlers based on runtime conditions

**Example: Permission-based tools**

Register all possible handlers at configuration time and check authorization within each handler using `context`:

```ruby
# config/initializers/model_context_protocol.rb
ModelContextProtocol::Server.with_streamable_http_transport do |config|
  config.name = "MyServer"
  config.version = "1.0.0"
  config.registry do
    tools do
      register BasicTool
      register PremiumTool
      register AdminTool
    end
  end
end

# app/mcp/tools/premium_tool.rb
class PremiumTool < ModelContextProtocol::Server::Tool
  define do
    name "premium_tool"
    description "Premium feature"
    input_schema do
      { type: "object", properties: {} }
    end
  end

  def call
    user = User.find(context[:user_id])

    unless user.premium?
      return respond_with error: "Premium subscription required"
    end

    # Proceed with premium operation...
    respond_with content: text_content(text: "Premium operation completed")
  end
end
```

**Note:** List changed notifications are only supported with the Streamable HTTP transport. The STDIO transport does not support this feature as handlers are static for the lifetime of the connection.
