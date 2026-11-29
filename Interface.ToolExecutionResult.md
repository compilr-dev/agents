---
title: "ToolExecutionResult"
parent: Interfaces
nav_order: 1
---


# Interface: ToolExecutionResult

Defined in: tools/types.ts:26

Result of executing a tool

## Properties

### error?

```ts
error?: string;
```

Defined in: tools/types.ts:29

### imageBlocks?

```ts
imageBlocks?: {
  data: string;
  filename?: string;
  height?: number;
  mediaType: string;
  width?: number;
}[];
```

Defined in: tools/types.ts:36

Optional image blocks to inject alongside the tool result.
When present, these are added as sibling content blocks in the
tool result message, enabling vision-capable LLMs to see images.
Used by tools like view_image that return visual content.

#### data

```ts
data: string;
```

#### filename?

```ts
filename?: string;
```

#### height?

```ts
height?: number;
```

#### mediaType

```ts
mediaType: string;
```

#### width?

```ts
width?: number;
```

### mcp?

```ts
mcp?: {
  meta?: Record<string, unknown>;
  server: string;
  structuredContent?: Record<string, unknown>;
  tool: string;
  ui?: {
     resourceUri: string;
  };
};
```

Defined in: tools/types.ts:48

Set by MCP tools: what the server returned beyond the text the model reads. For HOSTS
(it rides on the `tool_end` event); providers never send it to a model, like `imageBlocks`.
`ui.resourceUri` names the tool's MCP Apps screen; read it with `MCPClient.readResource`.

#### meta?

```ts
meta?: Record<string, unknown>;
```

#### server

```ts
server: string;
```

#### structuredContent?

```ts
structuredContent?: Record<string, unknown>;
```

#### tool

```ts
tool: string;
```

#### ui?

```ts
ui?: {
  resourceUri: string;
};
```

##### ui.resourceUri

```ts
resourceUri: string;
```

### result?

```ts
result?: unknown;
```

Defined in: tools/types.ts:28

### success

```ts
success: boolean;
```

Defined in: tools/types.ts:27
