---
title: "MCPClientConfig"
parent: Interfaces
nav_order: 1
---


# Interface: MCPClientConfig

Defined in: mcp/types.ts:94

Configuration for an MCP client

## Properties

### clientName?

```ts
clientName?: string;
```

Defined in: mcp/types.ts:106

Client name reported to server (default: '@compilr-dev/agents')

### clientVersion?

```ts
clientVersion?: string;
```

Defined in: mcp/types.ts:108

Client version reported to server (default: '1.0.0')

### extensions?

```ts
extensions?: Record<string, Record<string, unknown>>;
```

Defined in: mcp/types.ts:113

Protocol extensions this client declares in `initialize` (`capabilities.extensions`).
A host that draws MCP Apps screens passes `MCP_APPS_EXTENSION`; others pass nothing.

### http?

```ts
http?: MCPHttpOptions;
```

Defined in: mcp/types.ts:102

HTTP transport options (required if transport is 'http')

### name

```ts
name: string;
```

Defined in: mcp/types.ts:96

Unique name/identifier for this server connection

### stdio?

```ts
stdio?: MCPStdioOptions;
```

Defined in: mcp/types.ts:100

Stdio transport options (required if transport is 'stdio')

### timeout?

```ts
timeout?: number;
```

Defined in: mcp/types.ts:104

Connection timeout in milliseconds (default: 30000)

### transport

```ts
transport: MCPTransport;
```

Defined in: mcp/types.ts:98

Transport type
