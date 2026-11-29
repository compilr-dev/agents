---
title: "HookEvent"
parent: Interfaces
nav_order: 1
---


# Interface: HookEvent

Defined in: hooks/types.ts:466

Hook execution event payload

## Properties

### durationMs?

```ts
durationMs?: number;
```

Defined in: hooks/types.ts:471

### error?

```ts
error?: Error;
```

Defined in: hooks/types.ts:472

### hookId?

```ts
hookId?: string;
```

Defined in: hooks/types.ts:469

### hookName?

```ts
hookName?: string;
```

Defined in: hooks/types.ts:470

### hookType

```ts
hookType: keyof HooksConfig;
```

Defined in: hooks/types.ts:468

### type

```ts
type: HookEventType;
```

Defined in: hooks/types.ts:467
