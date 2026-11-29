---
title: "MCP_APPS_EXTENSION"
parent: Variables
nav_order: 1
---


# Variable: MCP\_APPS\_EXTENSION

```ts
const MCP_APPS_EXTENSION: {
  "io.modelcontextprotocol/ui": {
     mimeTypes: readonly ["text/html;profile=mcp-app"];
  };
};
```

Defined in: mcp/types.ts:58

The MCP Apps extension (SEP-1865), as a client declares it in `initialize`. Pass it in
`MCPClientConfig.extensions` ONLY from a host that can draw `text/html;profile=mcp-app`
pages: a server that checks the capability would otherwise send screens nobody shows.

## Type Declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| <a id="property-iomodelcontextprotocolui"></a> `io.modelcontextprotocol/ui` | \{ `mimeTypes`: readonly \[`"text/html;profile=mcp-app"`\]; \} | mcp/types.ts:59 |
| `io.modelcontextprotocol/ui.mimeTypes` | readonly \[`"text/html;profile=mcp-app"`\] | mcp/types.ts:59 |
