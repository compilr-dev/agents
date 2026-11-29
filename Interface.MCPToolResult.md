---
title: "MCPToolResult"
parent: Interfaces
nav_order: 1
---


# Interface: MCPToolResult

Defined in: mcp/types.ts:189

Result from calling an MCP tool

## Properties

### \_meta?

```ts
_meta?: Record<string, unknown>;
```

Defined in: mcp/types.ts:197

Server-defined metadata, not for the model

### content

```ts
content: MCPContentBlock[];
```

Defined in: mcp/types.ts:191

Content blocks (text, images, resources)

### isError?

```ts
isError?: boolean;
```

Defined in: mcp/types.ts:193

Whether the tool execution resulted in an error

### structuredContent?

```ts
structuredContent?: Record<string, unknown>;
```

Defined in: mcp/types.ts:195

Structured result (MCP 2025-06-18+). MCP Apps screens draw from it; models get `content`.
