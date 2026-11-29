---
title: "MCPStdioOptions"
parent: Interfaces
nav_order: 1
---


# Interface: MCPStdioOptions

Defined in: mcp/types.ts:65

Options for connecting to an MCP server via stdio transport

## Properties

### args?

```ts
args?: string[];
```

Defined in: mcp/types.ts:69

Arguments to pass to the command

### command

```ts
command: string;
```

Defined in: mcp/types.ts:67

Command to spawn (e.g., 'npx', 'node', 'python')

### cwd?

```ts
cwd?: string;
```

Defined in: mcp/types.ts:73

Working directory for the spawned process

### env?

```ts
env?: Record<string, string>;
```

Defined in: mcp/types.ts:71

Environment variables for the spawned process
