---
title: "TracingManagerOptions"
parent: Interfaces
nav_order: 1
---


# Interface: TracingManagerOptions

Defined in: tracing/types.ts:157

Options for creating a TracingManager

## Properties

### autoGenerateTraceId?

```ts
autoGenerateTraceId?: boolean;
```

Defined in: tracing/types.ts:167

Whether to auto-generate trace IDs

### defaultAttributes?

```ts
defaultAttributes?: SpanAttributes;
```

Defined in: tracing/types.ts:163

Default attributes added to all spans

### maxSpansPerTrace?

```ts
maxSpansPerTrace?: number;
```

Defined in: tracing/types.ts:165

Maximum spans per trace (prevents memory issues)

### onEvent?

```ts
onEvent?: TracingEventHandler;
```

Defined in: tracing/types.ts:169

Event handler for tracing events

### otelExporter?

```ts
otelExporter?: OTelExporter;
```

Defined in: tracing/types.ts:171

Optional OpenTelemetry exporter

### serviceName?

```ts
serviceName?: string;
```

Defined in: tracing/types.ts:159

Service name for traces

### serviceVersion?

```ts
serviceVersion?: string;
```

Defined in: tracing/types.ts:161

Service version
