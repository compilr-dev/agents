---
title: "PermissionManagerOptions"
parent: Interfaces
nav_order: 1
---


# Interface: PermissionManagerOptions

Defined in: permissions/types.ts:165

Configuration for the PermissionManager

## Properties

### defaultLevel?

```ts
defaultLevel?: PermissionLevel;
```

Defined in: permissions/types.ts:175

Default permission level for tools not explicitly configured

#### Default

```ts
'always'
```

### enabled?

```ts
enabled?: boolean;
```

Defined in: permissions/types.ts:169

Enable permission checking (default: true)

### includeDefaults?

```ts
includeDefaults?: boolean;
```

Defined in: permissions/types.ts:196

Whether to include default permission rules for dangerous tools

#### Default

```ts
false
```

### onPermissionRequest?

```ts
onPermissionRequest?: PermissionHandler;
```

Defined in: permissions/types.ts:180

Handler called when permission is needed (for 'session' and 'once' levels)

### previewGenerator?

```ts
previewGenerator?: PreviewGenerator;
```

Defined in: permissions/types.ts:190

Custom preview generator for permission requests

### rules?

```ts
rules?: ToolPermission[];
```

Defined in: permissions/types.ts:185

Tool-specific permission rules
