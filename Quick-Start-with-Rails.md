# Quick Start with Rails

The `model-context-protocol-rb` works out of the box with any valid Rack request. Currently, this project has no plans for building a deeper Rails integration, but it is fairly simple to build it out yourself. To support modern application deployments across multiple servers, the streamable HTTP transport requires Redis as an external dependency.

Here's an example of how you can easily integrate with Rails.

## Configure Redis

First, configure Redis in an initializer:

```ruby
# config/initializers/model_context_protocol.rb
require "model_context_protocol"

ModelContextProtocol::Server.configure_redis do |config|
  config.redis_url = ENV.fetch("REDIS_URL", "redis://localhost:6379/0")
  config.pool_size = 20
  config.pool_timeout = 5
  config.enable_reaper = true
  config.reaper_interval = 60
  config.idle_timeout = 300
end
```

## Set Routes

Then, set the routes:

```ruby
constraints format: :json do
  get "/mcp", to: "model_context_protocol#handle", as: :mcp_get
  post "/mcp", to: "model_context_protocol#handle", as: :mcp_post
  delete "/mcp", to: "model_context_protocol#handle", as: :mcp_delete
end
```

## Implement Controller

Then, implement a controller endpoint to handle the requests.

```ruby
class ModelContextProtocolController < ActionController::API
  include ActionController::Live

  before_action :authenticate_user

  def handle
    server = ModelContextProtocol::Server.new do |config|
      config.name = "MyMCPServer"
      config.title = "My MCP Server"
      config.version = "1.0.0"
      config.registry = build_registry
      config.context = {
        user_id: current_user.id,
        request_id: request.id
      }
      config.transport = {
        type: :streamable_http,
        env: request.env
      }
      config.instructions = <<~INSTRUCTIONS
        This server provides prompts, tools, and resources for interacting with my app.

        Key capabilities:
        - Does this one thing
        - Does this other thing
        - Oh, yeah, and it does that one thing, too

        Use this server when you need to do stuff.
      INSTRUCTIONS
    end

    result = server.start
    handle_mcp_response(result)
  end

  private

  def build_registry
    ModelContextProtocol::Server::Registry.new do
      tools do
        # Implement user authorization logic to dynamically build registry.
        # When the available tools change between requests (e.g., user gains
        # new permissions), list_changed notifications are sent automatically.
        register TestTool if current_user.authorized_for?(TestTool)
      end
    end
  end

  def handle_mcp_response(result)
    if result[:headers]&.dig("Content-Type") == "text/event-stream"
      setup_streaming_headers
      stream_response(result[:stream_proc])
    else
      render_json_response(result)
    end
  end

  def setup_streaming_headers
    response.headers.merge!(
      "Content-Type" => "text/event-stream",
      "Cache-Control" => "no-cache",
      "Connection" => "keep-alive"
    )
  end

  def stream_response(stream_proc)
    stream_proc&.call(response.stream)
  ensure
    response.stream.close rescue nil
  end

  def render_json_response(result)
    render json: result[:json],
      status: result[:status] || 200,
      headers: result[:headers] || {}
  end
end
```

## Next Steps

Read more about the [server configuration options](Building-an-MCP-Server) to better understand how you can customize your MCP server.

From here, you can get started building [prompts](Prompts), [resources](Resources), [resource templates](Resource-Templates), and [tools](Tools).
