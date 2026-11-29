---
title: "uiResourceUriOf"
parent: Functions
nav_order: 1
---


# Function: uiResourceUriOf()

```ts
function uiResourceUriOf(tool): string | undefined;
```

Defined in: mcp/tools.ts:60

The `_meta.ui.resourceUri` of a tool (MCP Apps), if it names a `ui://` screen. Also accepts
the deprecated flat key `_meta["ui/resourceUri"]`, which servers built on the reference SDK
still send beside it.

## Parameters

| Parameter | Type |
| ------ | ------ |
| `tool` | `Pick`\<[`MCPToolDefinition`](Interface.MCPToolDefinition.md), `"_meta"`\> |

## Returns

`string` \| `undefined`
