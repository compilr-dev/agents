---
title: "toolResultBlock"
parent: Functions
nav_order: 1
---


# Function: toolResultBlock()

```ts
function toolResultBlock(
   toolUseId, 
   content, 
   isError?
): ToolResultBlock;
```

Defined in: messages/index.ts:62

Create a tool result content block

## Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `toolUseId` | `string` | `undefined` |
| `content` | `string` | `undefined` |
| `isError?` | `boolean` | `false` |

## Returns

[`ToolResultBlock`](Interface.ToolResultBlock.md)
