---
title: "MCPHttpOptions"
parent: Interfaces
nav_order: 1
---


# Interface: MCPHttpOptions

Defined in: mcp/types.ts:79

Options for connecting to an MCP server via HTTP transport

## Properties

### authProvider?

```ts
authProvider?: MCPAuthProvider;
```

Defined in: mcp/types.ts:88

Signs in when the server answers 401. Without one, a 401 sets status `auth_required` and
the connection fails with `MCPErrorCode.AUTH_REQUIRED`.

### headers?

```ts
headers?: Record<string, string>;
```

Defined in: mcp/types.ts:83

Custom headers for HTTP requests

### url

```ts
url: string;
```

Defined in: mcp/types.ts:81

Server URL (e.g., 'http://localhost:3000/mcp')
