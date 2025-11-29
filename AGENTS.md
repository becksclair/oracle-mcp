# Agent Guidelines for oracle-mcp

## Build & Run Commands
- `bun install` - Install dependencies
- `bun run build` - Compile TypeScript to dist/
- `bun run dev` - Run server with hot reload
- `bun run start` - Run compiled server
- `bun test` - Run test suite

## Architecture
Single-file MCP server (src/index.ts) that provides one tool for consulting an oracle AI model via CLI:
- **consult_oracle**: Invokes either:
  - `codex exec --model <model> [-c reasoning_level=<level>] "<prompt>"` (for Codex)
  - `claude -p --model <model> "<prompt>"` (for Claude Code)
  
Tool usage: For planning complex tasks or when <=90% confident on the best approach.

Uses @modelcontextprotocol/sdk for MCP protocol implementation and stdio transport.

## Configuration
The server reads `~/.oracle-mcp.json` if it exists to customize the oracle model, reasoning support, and command name. Defaults to:
- model=gpt-5.1-codex-mini, reasoning=medium, command=codex

Example `~/.oracle-mcp.json` with Codex:
```json
{
  "oracle": {
    "model": "gpt-5.1",
    "reasoning": "high",
    "command": "codex"
  }
}
```

Example with Claude Code:
```json
{
  "oracle": {
    "model": "opus",
    "command": "claude"
  }
}
```

## Code Style
- **Language**: TypeScript (ES2020, ESNext modules)
- **Imports**: Use ES6 imports with absolute paths to .js files
- **Types**: Use `as const` for string literals, explicit Record<string, unknown> for dynamic objects
- **Error Handling**: Use try-catch with error.message || String(error) fallback
- **Naming**: camelCase for functions/variables, snake_case for tool/schema names
- **Tool Definitions**: JSON schemas with `type: "object"`, explicit `properties` and `required` fields
- **Formatting**: 2-space indents via prettier (via tsconfig implicit)
- **Return Types**: Wrap tool responses in `{ content: [{ type: "text", text: string }], isError?: boolean }`

## Testing
- **Test Framework**: Bun test (built-in)
- **Test Files**: `src/**/*.test.ts`
- **Coverage**: 84+ tests across pure functions, MCP protocol handlers, error handling, and response formatting
- **Pure Functions**: `buildOracleArgs()` and `invokeOracle()` are fully tested without mocking
- **No Integration Tests**: Real CLI invocation tests validate return structure only (don't call actual oracle)
