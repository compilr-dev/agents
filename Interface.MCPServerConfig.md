---
title: "MCPServerConfig"
parent: Interfaces
nav_order: 1
---


# Interface: MCPServerConfig

Defined in: mcp/types.ts:120

Simplified configuration for quick server setup
Allows shorthand notation for common configurations

## Properties

### args?

```ts
args?: string[];
```

Defined in: mcp/types.ts:130

Command arguments

### authProvider?

```ts
authProvider?: MCPAuthProvider;
```

Defined in: mcp/types.ts:144

HTTP only: signs in when the server answers 401

### command?

```ts
command?: string;
```

Defined in: mcp/types.ts:128

Command to spawn

### cwd?

```ts
cwd?: string;
```

Defined in: mcp/types.ts:134

Working directory

### env?

```ts
env?: Record<string, string>;
```

Defined in: mcp/types.ts:132

Environment variables

### extensions?

```ts
extensions?: Record<string, Record<string, unknown>>;
```

Defined in: mcp/types.ts:147

Protocol extensions to declare in `initialize` (e.g. MCP_APPS_EXTENSION)

### headers?

```ts
headers?: Record<string, string>;
```

Defined in: mcp/types.ts:140

Custom headers

### name

```ts
name: string;
```

Defined in: mcp/types.ts:122

Unique name/identifier for this server

### timeout?

```ts
timeout?: number;
```

Defined in: mcp/types.ts:149

### transport

```ts
transport: MCPTransport;
```

Defined in: mcp/types.ts:124

Transport type

### url?

```ts
url?: string;
```

Defined in: mcp/types.ts:138

Server URL
