---
title: "TodoWriteInput"
parent: Interfaces
nav_order: 1
---


# Interface: TodoWriteInput

Defined in: tools/builtin/todo.ts:71

Input for TodoWrite tool

## Properties

### todos

```ts
todos: {
  activeForm?: string;
  blockedBy?: number[];
  content: string;
  owner?: string;
  priority?: number;
  status: TodoStatus;
}[];
```

Defined in: tools/builtin/todo.ts:75

The complete list of todos (replaces existing list)

#### activeForm?

```ts
activeForm?: string;
```

#### blockedBy?

```ts
blockedBy?: number[];
```

#### content

```ts
content: string;
```

#### owner?

```ts
owner?: string;
```

#### priority?

```ts
priority?: number;
```

#### status

```ts
status: TodoStatus;
```
