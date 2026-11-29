---
title: "HooksConfig"
parent: Interfaces
nav_order: 1
---


# Interface: HooksConfig

Defined in: hooks/types.ts:380

Configuration for the hooks system

## Properties

### afterIteration?

```ts
afterIteration?: AfterIterationHook[];
```

Defined in: hooks/types.ts:389

Hooks called after each iteration

### afterLLM?

```ts
afterLLM?: AfterLLMHook[];
```

Defined in: hooks/types.ts:399

Hooks called after LLM responses

### afterTool?

```ts
afterTool?: AfterToolHook[];
```

Defined in: hooks/types.ts:409

Hooks called after tool execution

### beforeIteration?

```ts
beforeIteration?: BeforeIterationHook[];
```

Defined in: hooks/types.ts:384

Hooks called before each iteration

### beforeLLM?

```ts
beforeLLM?: BeforeLLMHook[];
```

Defined in: hooks/types.ts:394

Hooks called before LLM calls

### beforeTool?

```ts
beforeTool?: BeforeToolHook[];
```

Defined in: hooks/types.ts:404

Hooks called before tool execution

### onError?

```ts
onError?: OnErrorHook[];
```

Defined in: hooks/types.ts:414

Hooks called when errors occur
