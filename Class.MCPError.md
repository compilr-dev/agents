---
title: "MCPError"
parent: Classes
nav_order: 1
---


# Class: MCPError

Defined in: mcp/errors.ts:47

Error thrown for MCP-related failures

## Example

```typescript
throw new MCPError(
  'Failed to connect to server',
  'filesystem',
  MCPErrorCode.CONNECTION_FAILED
);
```

## Extends

- [`AgentError`](Class.AgentError.md)

## Constructors

### Constructor

```ts
new MCPError(
   message, 
   serverName, 
   code, 
   cause?
): MCPError;
```

Defined in: mcp/errors.ts:48

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `message` | `string` |
| `serverName` | `string` |
| `code` | [`MCPErrorCode`](Enumeration.MCPErrorCode.md) |
| `cause?` | `Error` |

#### Returns

`MCPError`

#### Overrides

[`AgentError`](Class.AgentError.md).[`constructor`](Class.AgentError.md#constructor)

## Properties

### cause?

```ts
readonly cause?: Error;
```

Defined in: errors.ts:17

#### Inherited from

[`AgentError`](Class.AgentError.md).[`cause`](Class.AgentError.md#cause)

### code

```ts
readonly code: MCPErrorCode;
```

Defined in: mcp/errors.ts:51

### serverName

```ts
readonly serverName: string;
```

Defined in: mcp/errors.ts:50

## Methods

### isRetryable()

```ts
isRetryable(): boolean;
```

Defined in: mcp/errors.ts:68

Check if the error is retryable (connection/timeout issues)

#### Returns

`boolean`

### isSDKNotInstalled()

```ts
isSDKNotInstalled(): boolean;
```

Defined in: mcp/errors.ts:61

Check if the error is due to missing SDK

#### Returns

`boolean`
