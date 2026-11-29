---
title: "RecordUsageInput"
parent: Interfaces
nav_order: 1
---


# Interface: RecordUsageInput

Defined in: costs/types.ts:150

Input for recording usage

## Properties

### metadata?

```ts
metadata?: Record<string, unknown>;
```

Defined in: costs/types.ts:160

Additional metadata

### model

```ts
model: string;
```

Defined in: costs/types.ts:152

Model used

### provider

```ts
provider: string;
```

Defined in: costs/types.ts:154

Provider name

### sessionId?

```ts
sessionId?: string;
```

Defined in: costs/types.ts:158

Session ID override

### tokens

```ts
tokens: TokenUsage;
```

Defined in: costs/types.ts:156

Token usage
