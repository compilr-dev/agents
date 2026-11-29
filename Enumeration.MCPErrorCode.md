---
title: "MCPErrorCode"
parent: Enumerations
nav_order: 1
---


# Enumeration: MCPErrorCode

Defined in: mcp/errors.ts:10

Error codes for MCP operations

## Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="enumeration-member-auth_required"></a> `AUTH_REQUIRED` | `"AUTH_REQUIRED"` | The server requires sign-in (HTTP 401); finish it with MCPClient.finishAuth | mcp/errors.ts:26 |
| <a id="enumeration-member-connection_failed"></a> `CONNECTION_FAILED` | `"CONNECTION_FAILED"` | Failed to connect to MCP server | mcp/errors.ts:14 |
| <a id="enumeration-member-invalid_config"></a> `INVALID_CONFIG` | `"INVALID_CONFIG"` | Invalid server configuration | mcp/errors.ts:30 |
| <a id="enumeration-member-resource_read_failed"></a> `RESOURCE_READ_FAILED` | `"RESOURCE_READ_FAILED"` | A resource could not be read | mcp/errors.ts:28 |
| <a id="enumeration-member-sdk_not_installed"></a> `SDK_NOT_INSTALLED` | `"SDK_NOT_INSTALLED"` | MCP SDK is not installed | mcp/errors.ts:12 |
| <a id="enumeration-member-server_exists"></a> `SERVER_EXISTS` | `"SERVER_EXISTS"` | Server already exists | mcp/errors.ts:32 |
| <a id="enumeration-member-server_not_found"></a> `SERVER_NOT_FOUND` | `"SERVER_NOT_FOUND"` | Server not found in manager | mcp/errors.ts:16 |
| <a id="enumeration-member-timeout"></a> `TIMEOUT` | `"TIMEOUT"` | Connection or operation timeout | mcp/errors.ts:24 |
| <a id="enumeration-member-tool_execution_failed"></a> `TOOL_EXECUTION_FAILED` | `"TOOL_EXECUTION_FAILED"` | Tool execution failed | mcp/errors.ts:20 |
| <a id="enumeration-member-tool_not_found"></a> `TOOL_NOT_FOUND` | `"TOOL_NOT_FOUND"` | Tool not found on server | mcp/errors.ts:18 |
| <a id="enumeration-member-transport_error"></a> `TRANSPORT_ERROR` | `"TRANSPORT_ERROR"` | Transport error (stdio/http) | mcp/errors.ts:22 |
