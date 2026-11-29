---
title: "MCPAuthProvider"
parent: Interfaces
nav_order: 1
---


# Interface: MCPAuthProvider

Defined in: mcp/types.ts:36

Signs a client in to an HTTP MCP server (MCP authorization, OAuth 2.1 + PKCE).

Structurally the MCP SDK's `OAuthClientProvider` (`@modelcontextprotocol/sdk/client/auth.js`),
declared here so this package's public types do not depend on the optional SDK. Any SDK
provider satisfies it. The OAuth objects are left loose (`unknown` / records): the SDK owns
their shape and validates them; this package only hands the provider to the transport.

`@compilr-dev/sdk` provides the implementation hosts use (`createMcpOAuthProvider`).

## Properties

### clientMetadata

```ts
readonly clientMetadata: Record<string, unknown>;
```

Defined in: mcp/types.ts:38

### clientMetadataUrl?

```ts
clientMetadataUrl?: string;
```

Defined in: mcp/types.ts:39

### redirectUrl

```ts
readonly redirectUrl: string | URL | undefined;
```

Defined in: mcp/types.ts:37

## Methods

### clientInformation()

```ts
clientInformation(): unknown;
```

Defined in: mcp/types.ts:41

#### Returns

`unknown`

### codeVerifier()

```ts
codeVerifier(): string | Promise<string>;
```

Defined in: mcp/types.ts:47

#### Returns

`string` \| `Promise`\<`string`\>

### invalidateCredentials()?

```ts
invalidateCredentials?(scope): void | Promise<void>;
```

Defined in: mcp/types.ts:48

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `scope` | `"all"` \| `"client"` \| `"tokens"` \| `"verifier"` \| `"discovery"` |

#### Returns

`void` \| `Promise`\<`void`\>

### redirectToAuthorization()

```ts
redirectToAuthorization(authorizationUrl): void | Promise<void>;
```

Defined in: mcp/types.ts:45

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `authorizationUrl` | `URL` |

#### Returns

`void` \| `Promise`\<`void`\>

### saveClientInformation()?

```ts
saveClientInformation?(clientInformation): void | Promise<void>;
```

Defined in: mcp/types.ts:42

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `clientInformation` | `Record`\<`string`, `unknown`\> |

#### Returns

`void` \| `Promise`\<`void`\>

### saveCodeVerifier()

```ts
saveCodeVerifier(codeVerifier): void | Promise<void>;
```

Defined in: mcp/types.ts:46

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `codeVerifier` | `string` |

#### Returns

`void` \| `Promise`\<`void`\>

### saveTokens()

```ts
saveTokens(tokens): void | Promise<void>;
```

Defined in: mcp/types.ts:44

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `tokens` | `Record`\<`string`, `unknown`\> |

#### Returns

`void` \| `Promise`\<`void`\>

### state()?

```ts
state?(): string | Promise<string>;
```

Defined in: mcp/types.ts:40

#### Returns

`string` \| `Promise`\<`string`\>

### tokens()

```ts
tokens(): unknown;
```

Defined in: mcp/types.ts:43

#### Returns

`unknown`
