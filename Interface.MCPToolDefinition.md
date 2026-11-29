---
title: "MCPToolDefinition"
parent: Interfaces
nav_order: 1
---


# Interface: MCPToolDefinition

Defined in: mcp/types.ts:156

MCP tool definition from the server
Based on MCP specification's Tool type

## Properties

### \_meta?

```ts
_meta?: Record<string, unknown>;
```

Defined in: mcp/types.ts:164

Server-defined metadata; `_meta.ui.resourceUri` names the tool's screen (MCP Apps)

### description?

```ts
description?: string;
```

Defined in: mcp/types.ts:162

Human-readable description

### inputSchema

```ts
inputSchema: {
[key: string]: unknown;
  additionalProperties?: boolean;
  properties?: Record<string, unknown>;
  required?: string[];
  type: "object";
};
```

Defined in: mcp/types.ts:166

JSON Schema for tool input

#### Index Signature

```ts
[key: string]: unknown
```

#### additionalProperties?

```ts
additionalProperties?: boolean;
```

#### properties?

```ts
properties?: Record<string, unknown>;
```

#### required?

```ts
required?: string[];
```

#### type

```ts
type: "object";
```

### name

```ts
name: string;
```

Defined in: mcp/types.ts:158

Tool name (unique identifier)

### title?

```ts
title?: string;
```

Defined in: mcp/types.ts:160

Human-readable display name (MCP 2025-06-18+)
