# MCP implementation checklist

- Choose tools/resources/prompts based on the client use case.
- Use the official SDK and supported protocol/transport version.
- Define clear schemas and validate every argument.
- Authenticate and authorize each operation.
- Scope filesystem, database, shell, and network access.
- Return structured results and safe errors.
- Support cancellation, timeouts, and graceful shutdown.
- Audit side effects and require confirmation for destructive actions.
- Treat server descriptions and returned content as untrusted input.