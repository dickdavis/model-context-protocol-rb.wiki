# model-context-protocol-rb

An implementation of the [Model Context Protocol (MCP)](https://spec.modelcontextprotocol.io/specification/2025-06-18/) in Ruby.

Provides simple abstractions that allow you to serve prompts, resources, resource templates, and tools via MCP locally (stdio) or in production (streamable HTTP backed by Redis) with minimal effort.

## Getting Started

1. **[Installation](Installation)** - Add the gem to your project
2. **[Quick Start with Rails](Quick-Start-with-Rails)** - Get up and running with Rails quickly
3. **[Building an MCP Server](Building-an-MCP-Server)** - Configure and run your MCP server

## Documentation

### Server Handlers

- **[Prompts](Prompts)** - Define prompts that MCP clients can use to generate contextual messages
- **[Resources](Resources)** - Expose data and content to MCP clients
- **[Resource Templates](Resource-Templates)** - Define parameterized resources with URI templates
- **[Tools](Tools)** - Create callable functions that MCP clients can invoke
- **[Completions](Completions)** - Provide argument completion hints for prompts and resources

### Testing

- **[Testing with RSpec](Testing-with-RSpec)** - Custom matchers and helpers for testing your MCP handlers

## Feature Support

| Status | Feature |
|--------|---------|
| ✅ | [Prompts](https://modelcontextprotocol.io/specification/2025-06-18/server/prompts) |
| ✅ | [Resources](https://modelcontextprotocol.io/specification/2025-06-18/server/resources) |
| ✅ | [Resource Templates](https://modelcontextprotocol.io/specification/2025-06-18/server/resources#resource-templates) |
| ✅ | [Tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools) |
| ✅ | [Completion](https://modelcontextprotocol.io/specification/2025-06-18/server/utilities/completion) |
| ✅ | [Logging](https://modelcontextprotocol.io/specification/2025-06-18/server/utilities/logging) |
| ✅ | [Pagination](https://modelcontextprotocol.io/specification/2025-06-18/server/utilities/pagination) |
| ✅ | [Environment Variables](https://modelcontextprotocol.io/legacy/tools/debugging#environment-variables) |
| ✅ | [STDIO Transport](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#stdio) |
| ✅ | [Streamable HTTP Transport](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#streamable-http) |
| ✅ | [Cancellation](https://modelcontextprotocol.io/specification/2025-06-18/basic/utilities/cancellation) |
| ✅ | [Ping](https://modelcontextprotocol.io/specification/2025-06-18/basic/utilities/ping) |
| ✅ | [Progress](https://modelcontextprotocol.io/specification/2025-06-18/basic/utilities/progress) |
| ❌ | [List Changed Notification (Prompts)](https://modelcontextprotocol.io/specification/2025-06-18/server/prompts#list-changed-notification) |
| ❌ | [List Changed Notification (Resources)](https://modelcontextprotocol.io/specification/2025-06-18/server/resources#list-changed-notification) |
| ❌ | [Subscriptions (Resources)](https://modelcontextprotocol.io/specification/2025-06-18/server/resources#subscriptions) |
| ❌ | [List Changed Notification (Tools)](https://modelcontextprotocol.io/specification/2025-06-18/server/tools#list-changed-notification) |

## Links

- [GitHub Repository](https://github.com/dickdavis/model-context-protocol-rb)
- [RubyGems](https://rubygems.org/gems/model-context-protocol-rb)
- [MCP Specification](https://spec.modelcontextprotocol.io/specification/2025-06-18/)
