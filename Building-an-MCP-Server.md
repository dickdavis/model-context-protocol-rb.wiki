# Building an MCP Server

Build a simple MCP server by registering your prompts, resources, resource templates, and tools. Then, configure and run the server. Messages from the MCP client will be routed to the appropriate custom handler. This SDK provides several classes that should be used to build your handlers.

> **Looking for a quick start?** See the [Quick Start with Rails](Quick-Start-with-Rails) guide for a complete Rails integration example.

```ruby
server = ModelContextProtocol::Server.new do |config|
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

  # Optional: explicitly specify STDIO as the transport
  # This is not necessary as STDIO is the default transport
  # config.transport = { type: :stdio }

  # Optional: configure streamable HTTP transport if required
  # config.transport = {
  #   type: :streamable_http,
  #   env: request.env,
  #   session_ttl: 3600 # Optional: session timeout in seconds (default: 3600)
  # }

  # Register prompts, resources, resource templates, and tools
  config.registry = ModelContextProtocol::Server::Registry.new do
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
| `transport` | Hash | No | `{ type: :stdio }` | Transport configuration |
| `registry` | Registry | Yes | - | Registry containing prompts, resources, and tools |

## Pagination Configuration Options

When `pagination` is set to a Hash, the following options are available:

| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `default_page_size` | Integer | No | `50` | Default number of items per page |
| `max_page_size` | Integer | No | `500` | Maximum allowed page size |
| `cursor_ttl` | Integer | No | `1800` | Cursor expiry time in seconds (30 minutes) |

**Note:** Set `config.pagination = false` to completely disable pagination support.

## Transport Configuration Options

The transport configuration supports two types: `:stdio` (default) and `:streamable_http`.

### STDIO Transport

```ruby
config.transport = { type: :stdio }  # This is the default, can be omitted
```

### Streamable HTTP Transport

```ruby
config.transport = { type: :streamable_http, env: request.env }
```

When using `:streamable_http` transport, the following options are available:

| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `type` | Symbol | Yes | `:stdio` | Must be `:streamable_http` for HTTP transport |
| `session_ttl` | Integer | No | `3600` | Session timeout in seconds (1 hour) |
| `env` | Hash | No | - | Rack environment hash (for Rails integration) |

## Redis Configuration

The `:streamable_http` transport requires Redis to be configured globally before use:

```ruby
ModelContextProtocol::Server.configure_redis do |config|
  config.redis_url = ENV.fetch('REDIS_URL')
  config.pool_size = 20
  config.pool_timeout = 5
  config.enable_reaper = true
  config.reaper_interval = 60
  config.idle_timeout = 300
end
```

| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `redis_url` | String | Yes | - | Redis connection URL |
| `pool_size` | Integer | No | `20` | Connection pool size |
| `pool_timeout` | Integer | No | `5` | Pool checkout timeout in seconds |
| `enable_reaper` | Boolean | No | `true` | Enable connection reaping |
| `reaper_interval` | Integer | No | `60` | Reaper check interval in seconds |
| `idle_timeout` | Integer | No | `300` | Idle connection timeout in seconds |
| `ssl_params` | Hash | No | `nil` | SSL parameters passed to the Redis client (only applied for `rediss://` URLs) |

### SSL Configuration for Hosted Redis

Some hosted Redis providers (such as Heroku Redis) use self-signed certificates for SSL connections. If you encounter certificate verification errors like `SSL_connect returned=1 errno=0 ... certificate verify failed (self-signed certificate in certificate chain)`, you can configure SSL parameters to allow these connections:

```ruby
ModelContextProtocol::Server.configure_redis do |config|
  config.redis_url = ENV.fetch('REDIS_URL')
  config.ssl_params = { verify_mode: OpenSSL::SSL::VERIFY_NONE }
  # ... other options
end
```

**Note:** The `ssl_params` option is only applied when the Redis URL uses the `rediss://` scheme (Redis over SSL). For standard `redis://` connections, this option is ignored.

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

The registry is configured using `ModelContextProtocol::Server::Registry.new` and supports the following block types:

| Block Type | Options | Description |
|------------|---------|-------------|
| `prompts` | - | Register prompt handlers |
| `resources` | `subscribe: Boolean` | Register resource handlers with optional subscriptions |
| `resource_templates` | - | Register resource template handlers |
| `tools` | - | Register tool handlers |

Within each block, use `register ClassName` to register your handlers.

**Example:**
```ruby
config.registry = ModelContextProtocol::Server::Registry.new do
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

```ruby
# In a Rails controller
def mcp
  server = ModelContextProtocol::Server.new do |config|
    config.name = "MyServer"
    config.version = "1.0.0"
    config.transport = { type: :streamable_http, env: request.env }

    config.registry = ModelContextProtocol::Server::Registry.new do
      tools do
        register BasicTool
        register PremiumTool if current_user.premium?
        register AdminTool if current_user.admin?
      end
    end
  end

  result = server.start
  # ... handle result
end
```

In this example, if a user upgrades their account mid-session, the next request will automatically trigger a `notifications/tools/list_changed` notification, allowing the client to refresh its tool list.

**Note:** List changed notifications are only supported with the Streamable HTTP transport. The STDIO transport does not support this feature as handlers are static for the lifetime of the connection.
