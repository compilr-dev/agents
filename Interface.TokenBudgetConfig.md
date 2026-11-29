---
title: "TokenBudgetConfig"
parent: Interfaces
nav_order: 1
---


# Interface: TokenBudgetConfig

Defined in: costs/types.ts:82

Token budget configuration

## Properties

### maxInputTokens?

```ts
maxInputTokens?: number;
```

Defined in: costs/types.ts:86

Maximum input tokens allowed

### maxOutputTokens?

```ts
maxOutputTokens?: number;
```

Defined in: costs/types.ts:88

Maximum output tokens allowed

### maxTokensPerSession?

```ts
maxTokensPerSession?: number;
```

Defined in: costs/types.ts:90

Maximum tokens per session

### maxTotalTokens?

```ts
maxTotalTokens?: number;
```

Defined in: costs/types.ts:84

Maximum total tokens allowed

### warningThreshold?

```ts
warningThreshold?: number;
```

Defined in: costs/types.ts:92

Warning threshold (0-1, triggers warning event when utilization reaches this)
