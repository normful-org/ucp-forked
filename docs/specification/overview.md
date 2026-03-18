<!--
   Copyright 2026 UCP Authors

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
-->

# Universal Commerce Protocol (UCP) Official Specification

## Overarching guidelines

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**,
**SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this
document are to be interpreted as described in
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html){ target="_blank" } and
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html){ target="_blank" }.

Schema notes:

- Date format: Always specified as
    [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339.html){ target="_blank" }
    unless otherwise specified
- Amounts format: Minor units (cents)

## Discovery, Governance, and Negotiation

UCP separates protocol version compatibility from capability negotiation.
The business's profile at `/.well-known/ucp` describes capabilities for
the protocol version it declares. Businesses that support older protocol
versions **SHOULD** publish version-specific profiles and advertise them
via the `supported_versions` field — a map from protocol version to
profile URI, enabling platforms to discover the exact capabilities for a
specific protocol version. Version lifecycle, including when to deprecate
or remove older versions from `supported_versions`, is a business policy
decision. The protocol does not prescribe a deprecation schedule.
Capability negotiation follows a server-selects architecture where the
business (server) determines the active capabilities from the
intersection of both parties' declared capabilities. Both business and
platform profiles can be cached by both parties, allowing efficient
capability negotiation within the normal request/response flow between
platform and business.

### Namespace Governance

UCP uses reverse-domain naming to encode governance authority directly into
capability identifiers. This eliminates the need for a central registry.

#### Naming Convention

All capability and service names **MUST** use the format:

```text
{reverse-domain}.{service}.{capability}
```

**Components:**

- `{reverse-domain}` - Authority identifier derived from domain ownership
- `{service}` - Service/vertical category (e.g., `shopping`, `common`)
- `{capability}` - The specific capability name

**Examples:**

| Name                                | Authority   | Service  | Capability       |
| ----------------------------------- | ----------- | -------- | ---------------- |
| `dev.ucp.shopping.checkout`         | ucp.dev     | shopping | checkout         |
| `dev.ucp.shopping.fulfillment`      | ucp.dev     | shopping | fulfillment      |
| `dev.ucp.common.identity_linking`   | ucp.dev     | common   | identity_linking |
| `com.example.payments.installments` | example.com | payments | installments     |

#### Spec URL Binding

The `spec` and `schema` fields are **REQUIRED** for all capabilities. The origin
of these URLs **MUST** match the namespace authority:

| Namespace       | Required Origin           |
| --------------- | ------------------------- |
| `dev.ucp.*`     | `https://ucp.dev/...`     |
| `com.example.*` | `https://example.com/...` |

Platform **MUST** validate this binding and **SHOULD** reject capabilities where
the spec origin does not match the namespace authority.

#### Governance Model

| Namespace Pattern | Authority    | Governance          |
| ----------------- | ------------ | ------------------- |
| `dev.ucp.*`       | ucp.dev      | UCP governing body  |
| `com.{vendor}.*`  | {vendor}.com | Vendor organization |
| `org.{org}.*`     | {org}.org    | Organization        |

The `dev.ucp.*` namespace is reserved for capabilities sanctioned by the UCP
governing body. Vendors **MUST** use their own reverse-domain namespace for
custom capabilities.

### Services

A **service** defines the API surface for a vertical (shopping, common, etc.).
Services include operations, events, and transport bindings defined via
standard formats:

- **REST**: OpenAPI 3.x (JSON format)

#### Service Definition

| Field             | Type   | Required | Description                         |
| ----------------- | ------ | -------- | ----------------------------------- |
| `version`         | string | Yes      | Service version (YYYY-MM-DD format) |
| `spec`            | string | Yes      | URL to service documentation        |
| `rest`            | object | No       | REST transport binding              |
| `rest.schema`     | string | Yes      | URL to OpenAPI spec (JSON)          |
| `rest.endpoint`   | string | Yes      | Business's REST endpoint            |

Transport definitions **MUST** be thin: they declare method names and reference
base schemas only. See [Requirements](#requirements) for details.

#### Endpoint Resolution

The `endpoint` field provides the base URL for API calls. OpenAPI paths are
appended to this endpoint to form the complete URL.

**Example:**

```json
{
  "version": "{{ ucp_version }}",
  "transport": "rest",
  "schema": "https://ucp.dev/{{ ucp_version }}/services/shopping/rest.openapi.json",
  "endpoint": "https://business.example.com/api/v2"
}
```

With OpenAPI path `/checkout-sessions`, the resolved URL is:

```text
POST https://business.example.com/api/v2/checkout-sessions
```

**Rules:**

- `endpoint` **MUST** be a valid URL with scheme (https)
- `endpoint` **SHOULD NOT** have a trailing slash
- OpenAPI paths are relative and appended directly to endpoint
- Same resolution applies to MCP endpoints for JSON-RPC calls
- `endpoint` for A2A transport refers to the Agent Card URL for the agent

### Capabilities

A **capability** is a feature within a service. It declares what
functionality is supported and where to find documentation and schemas.

#### Capability Definition

{{ extension_schema_fields('capability.json#/$defs/platform_schema', 'capability-schema') }}

#### Extensions

An **extension** is an optional module that augments another capability.
Extensions use the `extends` field to declare their parent(s):

```json
{
  "dev.ucp.shopping.fulfillment": [
    {
      "version": "{{ ucp_version }}",
      "spec": "https://ucp.dev/{{ ucp_version }}/specification/fulfillment",
      "schema": "https://ucp.dev/{{ ucp_version }}/schemas/shopping/fulfillment.json",
      "extends": "dev.ucp.shopping.checkout"
    }
  ]
}
```

##### Multi-Parent Extensions

Extensions **MAY** extend multiple parent capabilities by using an array:

```json
{
  "dev.ucp.shopping.fulfillment": [
    {
      "version": "{{ ucp_version }}",
      "spec": "https://ucp.dev/{{ ucp_version }}/specification/fulfillment",
      "schema": "https://ucp.dev/{{ ucp_version }}/schemas/shopping/fulfillment.json",
      "extends": ["dev.ucp.shopping.checkout", "dev.ucp.shopping.cart"]
    }
  ]
}
```

When an extension declares multiple parents:

- The extension **MAY** define different fields for each capability it extends
- See [Intersection Algorithm](#intersection-algorithm) for negotiation rules

Extensions can be:

- **Official**: `dev.ucp.shopping.fulfillment` extends `dev.ucp.shopping.checkout`
- **Vendor**: `com.example.custom_capability` extends `dev.ucp.shopping.checkout`

### Schema Composition

Extensions can add new fields and modify shared structures (e.g., fulfillment
adds fulfillment to `totals.type`).

#### Requirements

- Transport definitions (OpenAPI/OpenRPC) **MUST** reference base schemas
    only. They **MUST NOT** enumerate fields or define payload shapes inline.
- Extensions **MUST** be self-describing. Each extension schema **MUST**
    declare the types it introduces and how it modifies base types using `allOf`
    composition.
- Platforms **MUST** resolve schemas client-side by fetching and composing
    base schemas with active extension schemas.

#### Extension Schema Pattern

Extension schemas define composed types using `allOf`. The `$defs` key **MUST**
use the full parent capability name (reverse-domain format) to enable
deterministic schema resolution:

```json
{
  "$defs": {
    "fulfillment_object": { ... },
    "dev.ucp.shopping.checkout": {
      "title": "Checkout with Fulfillment",
      "allOf": [
        {"$ref": "checkout.json"},
        {
          "type": "object",
          "properties": {
            "fulfillment": {
              "$ref": "#/$defs/fulfillment_object"
            }
          }
        }
      ]
    }
  }
}
```

**Requirements:**

- Extension schemas **MUST** have a `$defs` entry for each parent declared in
    `extends`
- The `$defs` key **MUST** match the parent's full capability name exactly

This convention ensures:

- **Self-documenting**: The schema declares exactly which parents it extends
- **Deterministic resolution**: The `extends` value maps directly to the `$defs` key
- **Verifiable**: Build-time checks can confirm each `extends` entry has a
    matching `$defs` key

##### Version Requirements

Extension schemas **SHOULD** declare a `requires` object (alongside
`name`, `title`, `description`) to indicate the protocol and
capability versions required for correct operation:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://acme.com/ucp/schemas/loyalty.json",
  "name": "com.acme.shopping.loyalty",
  "title": "Acme Loyalty Points",
  "requires": {
    "protocol": { "min": "2026-01-23" },
    "capabilities": {
      "dev.ucp.shopping.checkout": { "min": "2026-06-01" }
    }
  },
  "$defs": {
    "dev.ucp.shopping.checkout": { ... }
  }
}
```

The schema author — not the profile publisher — declares version
requirements. The profile publisher selects and advertises compatible
versions in their profile.

Each constraint is an object with a required `min` (inclusive) and
optional `max` (inclusive) version. When `max` is absent, there is
no upper bound:

```json
"requires": {
  "protocol": { "min": "2026-01-23", "max": "2026-09-01" },
  "capabilities": {
    "dev.ucp.shopping.checkout": { "min": "2026-06-01" }
  }
}
```

Keys in `requires.capabilities` **MUST** be a subset of the
extension's `$defs` keys. If `requires` is present, platforms and
businesses **MUST** verify the negotiated protocol version and
capability versions satisfy the declared constraints during schema
resolution. Incompatible extensions are excluded from the active
capability set (see [Resolution Flow](#resolution-flow)). If
`requires` is absent, the extension is assumed to be compatible
with the versions declared by the profile.

#### Schema Resolution Convention

To validate payloads, implementations resolve extension schemas as follows:

1. Determine the root capability from the operation (e.g., checkout operations
    use `dev.ucp.shopping.checkout`)
2. For each active extension, resolve and apply its `$defs[{root_capability}]`

**Example:** A checkout response includes the discount extension.

- Root capability: `dev.ucp.shopping.checkout`
- Extension schema: `discount.json`
- Resolve: `discount.json#/$defs/dev.ucp.shopping.checkout`

#### Resolution Flow

Platforms **MUST** resolve schemas following this sequence:

1. **Discovery**: Fetch business profile from `/.well-known/ucp`
2. **Negotiation**: Compute capability intersection (see
    [Intersection Algorithm](#intersection-algorithm))
3. **Schema Fetch**: Fetch base schema and all active extension schemas
4. **Version Compatibility**: For each fetched extension schema,
    if `requires` is present, verify the negotiated protocol version
    and capability versions satisfy the declared constraints. Exclude
    incompatible extensions and re-prune orphaned extensions
    (steps 3-4 of the [Intersection Algorithm](#intersection-algorithm))
5. **Compose**: Merge schemas via `allOf` chains based on active extensions
6. **Validate**: Validate requests and responses against the composed schema

### Profile Structure

#### Business Profile

Businesses publish their profile at `/.well-known/ucp`. An example:

```json
{
  "ucp": {
    "version": "{{ ucp_version }}",
    "services": {
      "dev.ucp.shopping": [
        {
          "version": "{{ ucp_version }}",
          "spec": "https://ucp.dev/{{ ucp_version }}/specification/overview",
          "transport": "rest",
          "endpoint": "https://business.example.com/ucp/v1",
          "schema": "https://ucp.dev/{{ ucp_version }}/services/shopping/rest.openapi.json"
        },
        {
          "version": "{{ ucp_version }}",
          "spec": "https://ucp.dev/{{ ucp_version }}/specification/overview",
          "transport": "mcp",
          "endpoint": "https://business.example.com/ucp/mcp",
          "schema": "https://ucp.dev/{{ ucp_version }}/services/shopping/mcp.openrpc.json"
        },
        {
          "version": "{{ ucp_version }}",
          "spec": "https://ucp.dev/{{ ucp_version }}/specification/overview",
          "transport": "a2a",
          "endpoint": "https://business.example.com/.well-known/agent-card.json"
        },
        {
          "version": "{{ ucp_version }}",
          "spec": "https://ucp.dev/{{ ucp_version }}/specification/overview",
          "transport": "embedded",
          "schema": "https://ucp.dev/{{ ucp_version }}/services/shopping/embedded.openrpc.json"
        }
      ]
    },
    "capabilities": {
      "dev.ucp.shopping.checkout": [
        {
          "version": "{{ ucp_version }}",
          "spec": "https://ucp.dev/{{ ucp_version }}/specification/checkout",
          "schema": "https://ucp.dev/{{ ucp_version }}/schemas/shopping/checkout.json"
        }
      ],
      "dev.ucp.shopping.fulfillment": [
        {
          "version": "{{ ucp_version }}",
          "spec": "https://ucp.dev/{{ ucp_version }}/specification/fulfillment",
          "schema": "https://ucp.dev/{{ ucp_version }}/schemas/shopping/fulfillment.json",
          "extends": "dev.ucp.shopping.checkout"
        }
      ]
    }
  }
}
```

The `ucp` object contains protocol metadata: version, services, and capabilities.

Businesses that support older protocol versions **SHOULD** include a
`supported_versions` object mapping each older version to a
version-specific profile URI. See [Protocol Version](#protocol-version)
for details.

#### Platform Profile

Platform profiles are similar and include signing keys for capabilities
requiring cryptographic verification. Capabilities **MAY** include a `config`
object for capability-specific settings (e.g., callback URLs, feature flags). An
example:

```json
{
  "ucp": {
    "version": "{{ ucp_version }}",
    "services": {
      "dev.ucp.shopping": [
        {
          "version": "{{ ucp_version }}",
          "spec": "https://ucp.dev/{{ ucp_version }}/specification/overview",
          "transport": "rest",
          "schema": "https://ucp.dev/{{ ucp_version }}/services/shopping/rest.openapi.json"
        }
      ]
    },
    "capabilities": {
      "dev.ucp.shopping.checkout": [
        {
          "version": "{{ ucp_version }}",
          "spec": "https://ucp.dev/{{ ucp_version }}/specification/checkout",
          "schema": "https://ucp.dev/{{ ucp_version }}/schemas/shopping/checkout.json"
        }
      ],
      "dev.ucp.shopping.fulfillment": [
        {
          "version": "{{ ucp_version }}",
          "spec": "https://ucp.dev/{{ ucp_version }}/specification/fulfillment",
          "schema": "https://ucp.dev/{{ ucp_version }}/schemas/shopping/fulfillment.json",
          "extends": "dev.ucp.shopping.checkout"
        }
      ],
      "dev.ucp.shopping.order": [
        {
          "version": "{{ ucp_version }}",
          "spec": "https://ucp.dev/{{ ucp_version }}/specification/order",
          "schema": "https://ucp.dev/{{ ucp_version }}/schemas/shopping/order.json",
          "config": {
            "webhook_url": "https://platform.example.com/webhooks/ucp/orders"
          }
        }
      ]
    }
  }
}
```

### Platform Advertisement on Request

Platforms **MUST** communicate their profile URI with each request to enable
capability negotiation.

**HTTP Transport:** Platforms **MUST** use Dictionary Structured Field syntax
([RFC 8941](https://datatracker.ietf.org/doc/html/rfc8941){ target="_blank" })
in the UCP-Agent header:

```text
POST /checkout HTTP/1.1
UCP-Agent: profile="https://agent.example/profiles/shopping-agent.json"
Content-Type: application/json

{"line_items": [...]}
```

### Negotiation Protocol

#### Platform Requirements

1. **Profile Advertisement**: Platforms **MUST** include their profile URI in
    every request using the transport-appropriate mechanism.
2. **Discovery**: Platforms **MAY** fetch the business profile from
    `/.well-known/ucp` before initiating requests. If fetched, platforms
    **SHOULD** cache the profile according to HTTP cache-control directives.
3. **Namespace Validation**: Platforms **MUST** validate that capability `spec`
    URI origins match namespace authorities.
4. **Schema Resolution**: Platforms **MUST** fetch and compose schemas for
    negotiated capabilities before making requests.

#### Business Requirements

1. **Profile Resolution**: Upon receiving a request with a platform profile
    URI, businesses **MUST** fetch and validate the platform profile unless
    already cached.
2. **Capability Intersection**: Businesses **MUST** compute the intersection of
    platform and business capabilities.
3. **Extension Validation**: Extensions without their parent capability in the
    intersection **MUST** be excluded.
4. **Response Requirements**: Businesses **MUST** include the `ucp` field in
    every response containing:
    - `version`: The UCP version used to process the request
    - `capabilities`: Array of active capabilities for this response

#### Intersection Algorithm

The capability intersection algorithm determines which capabilities are active
for a session:

1. **Compute intersection**: For each business capability, include it in the
    result if a platform capability with the same `name` exists.

2. **Select version**: For each capability in the intersection, compute the
    set of version strings present in **both** the business and platform
    arrays. If the set is non-empty, select the **highest** version
    (latest date). If the set is empty (no mutual version), **exclude** the
    capability from the intersection.

3. **Prune orphaned extensions**: Remove any capability where `extends` is
    set but **none** of its parent capabilities are in the intersection.
    - For single-parent extensions (`extends: "string"`): parent must be present
    - For multi-parent extensions (`extends: ["a", "b"]`): at least one parent
        must be present

4. **Repeat pruning**: Continue step 3 until no more capabilities are removed
    (handles transitive extension chains).

The result is the set of capabilities both parties support at mutually
compatible versions, with extension dependencies satisfied.

#### Error Handling

UCP negotiation can fail in two ways:

1. **Discovery failure**: The business cannot fetch or parse the platform's
   profile.

2. **Negotiation failure**: The provided profile is valid but capability
   intersection is empty or versions are incompatible.

Discovery failures are transport errors — the required inputs could
not be retrieved or were malformed. Negotiation failures are business
outcomes — the handler executed on the provided inputs and reported
the result in the UCP response:

- **Discovery or version failure** → transport error with optional `continue_url`
- **Capability negotiation failure** → UCP response with optional `continue_url`

##### Error Codes

**Negotiation Errors:**

| Code                        | Description                                          | REST | MCP    |
| --------------------------- | ---------------------------------------------------- | ---- | ------ |
| `invalid_profile_url`       | Profile URL is malformed, missing, or unresolvable   | 400  | -32001 |
| `profile_unreachable`       | Resolved URL but fetch failed (timeout, non-2xx)     | 424  | -32001 |
| `profile_malformed`         | Fetched content is not valid JSON or violates schema | 422  | -32001 |
| `version_unsupported`       | Platform's protocol version not supported            | 422  | -32001 |
| `capabilities_incompatible` | No compatible capabilities in intersection           | 200  | result |

**Protocol Errors:**

| HTTP | Description                                     | MCP        |
| ---- | ----------------------------------------------- | ---------- |
| 401  | Authentication required or credentials invalid  | -32000     |
| 403  | Authenticated but insufficient permissions      | -32000     |
| 409  | Idempotency key reused with different payload   | -32000     |
| 429  | Too many requests                               | -32000     |
| 500  | Unexpected server error                         | -32603     |
| 503  | Server temporarily unable to handle requests    | -32000     |

For MCP over HTTP, the HTTP status code is the primary signal; the JSON-RPC
`error.code` provides a secondary signal. Both transports **SHOULD** include
`Retry-After` header (REST) or `error.data.retry_after` (MCP) for 429 and 503
responses.

##### The `continue_url` Field

When UCP negotiation fails, `continue_url` provides a fallback web experience.
Businesses **SHOULD** provide the most contextually relevant URL:

- For checkout operations: link to the cart or checkout page
- For catalog operations: link to the product or search results
- As a fallback: link to the storefront homepage

This enables graceful degradation—agents can redirect buyers to complete their
task through the standard web interface.

##### Transport Bindings

=== "REST"

    **Discovery Failure (424):**

    ```http
    HTTP/1.1 424 Failed Dependency
    Content-Type: application/json

    {
      "code": "profile_unreachable",
      "content": "Unable to fetch agent profile: connection timeout",
      "continue_url": "https://merchant.com/cart"
    }
    ```

    **Version Unsupported (422):**

    ```http
    HTTP/1.1 422 Unprocessable Content
    Content-Type: application/json

    {
      "code": "version_unsupported",
      "content": "Protocol version 2026-01-12 is not supported. This business supports versions 2026-01-11 and 2026-01-23.",
      "continue_url": "https://merchant.com/cart"
    }
    ```

    **Capabilities Incompatible (200):**

    ```http
    HTTP/1.1 200 OK
    Content-Type: application/json

    {
      "ucp": {
        "version": "{{ ucp_version }}",
        "status": "error",
        "capabilities": {}
      },
      "messages": [
        {
          "type": "error",
          "code": "version_unsupported",
          "content": "UCP version 2024-01-01 is not supported",
          "severity": "unrecoverable"
        }
      ],
      "continue_url": "https://merchant.com"
    }
    ```

    **Protocol Error — Rate Limit (429):**

    ```http
    HTTP/1.1 429 Too Many Requests
    Retry-After: 60
    ```

    **Protocol Error — Unauthorized (401):**

    ```http
    HTTP/1.1 401 Unauthorized
    WWW-Authenticate: Bearer realm="ucp"
    ```

    Protocol errors use standard HTTP status codes and headers. Response bodies
    are optional.

#### Capability Declaration in Responses

The `capabilities` registry in responses indicates active capabilities:

```json
{
  "ucp": {
    "version": "{{ ucp_version }}",
    "capabilities": {
      "dev.ucp.shopping.checkout": [
        {"version": "{{ ucp_version }}"}
      ],
      "dev.ucp.shopping.fulfillment": [
        {"version": "{{ ucp_version }}"}
      ]
    }
  },
  "id": "checkout_123",
  "line_items": [...]
  ... other fields
}
```

#### Response Capability Selection

Businesses **MUST** include in `ucp.capabilities` only the capabilities that are:

1. In the negotiated intersection for this session, AND
2. Relevant to this response's operation type

**Root Capability Relevance:**

A root capability is relevant if it matches the operation type:

- `create_checkout` / `update_checkout` / `complete_checkout` →
    `dev.ucp.shopping.checkout`
- `create_cart` / `update_cart` → `dev.ucp.shopping.cart`
- Order webhooks → `dev.ucp.shopping.order`

**Extension Relevance:**

An extension is relevant if **any** of its `extends` values matches a relevant
root capability.

**Selection Examples:**

| Response Type | Includes                | Does NOT Include       |
| ------------- | ----------------------- | ---------------------- |
| Checkout      | checkout, fulfillment   | cart, order            |
| Cart          | cart                    | checkout, fulfillment, order |
| Order         | order                   | checkout, cart         |

## Identity & Authentication

UCP profiles serve dual purpose: they declare a party's **capabilities**
for negotiation (see [Profile Structure](#profile-structure)) and publish
**signing keys** for identity verification — enabling both capability
negotiation and cryptographic authentication from a single document.

Businesses publish their profile at `/.well-known/ucp` as the discovery
entry point — platforms fetch it to determine protocol support, locate
endpoints, and negotiate capabilities. Platforms advertise their profile
URL per-request via the `UCP-Agent` header, enabling businesses to
negotiate capabilities and verify identity. This design enables
**permissionless onboarding** — any platform with a discoverable profile
can interact with any business without prior registration.

### Authentication Mechanisms

Businesses **SHOULD** authenticate platforms to prevent impersonation and ensure
message integrity. UCP is compatible with multiple authentication mechanisms:

- **API Keys** — Pre-shared secrets exchanged out-of-band
- **OAuth 2.0** — Client credentials or other OAuth flows
- **mTLS** — Mutual TLS with client certificates

API keys and OAuth 2.0, and mTLS require prior credential exchange and imply a
pre-established relationship between the parties.

#### Identity Binding

Regardless of authentication mechanism, verifiers **MUST** ensure the
authenticated identity is consistent with the `UCP-Agent` header:

- **API keys / OAuth / mTLS** — Verifiers **MUST** confirm the authenticated
    principal is authorized to act on behalf of the profile identified in
    `UCP-Agent`. Reject requests where the authenticated identity and claimed
    profile conflict.

### Profile Requirements

#### Hosting

Both profiles must be reliably hosted. An unreliable or misconfigured
profile endpoint may prevent the other party from processing requests.

1. Profiles **MUST** be served over HTTPS.
2. Profile endpoints **MUST NOT** use redirects (3xx).
3. Profile responses **MUST** include a `Cache-Control` header with
   `public` and `max-age` of at least 60 seconds. Profiles **MUST NOT**
   be served with `private`, `no-store`, or `no-cache` directives.

Profiles represent a party's stable identity and capabilities. Profile
URLs are expected to remain consistent across requests and not contain
per-transaction or per-session configuration — the caching policy above
enforces this by requiring shared cache support with a minimum TTL.

#### Fetching

Businesses fetch platform profiles to perform capability negotiation and
verify identity. UCP defines best practices that enable permissionless
onboarding, but businesses retain full control over their access policies
and **MAY** enforce additional rules based on established trust, observed
behavior, or operational requirements.

Businesses **SHOULD** maintain a registry of pre-approved platforms —
platforms whose profiles have been validated and whose trust is
established through out-of-band mechanisms (API key, OAuth credential,
mTLS certificate, or prior vetting). Known platforms can be served
efficiently based on cached identity and capabilities, and are not
subject to discovery budget constraints.

When a platform is *not recognized*, it triggers dynamic profile
discovery. Businesses **SHOULD** establish a fixed
discovery footprint so that resource consumption for resolving
unrecognized platforms remains constant regardless of how many platforms
request access. Strategies include:

- **Fixed-size profile cache** (e.g., LRU) — bounds memory regardless of
  the number of unique profile URLs encountered
- **Global rate limit** on discovery fetches — bounds outbound network
  without requiring per-origin state tracking
- **Backoff on repeated failures** — reduces retries to persistently
  unavailable or malicious profile endpoints
- **Asynchronous discovery** — defer profile resolution by responding
  with a `503` status code and `Retry-After` header, and resolve the
  profile in the background; when the platform retries, the validated
  profile is cached and capability negotiation proceeds synchronously

When fetching profiles, the following apply:

1. Implementations **MUST** reject profile URLs not served over HTTPS.
2. Implementations **MUST NOT** follow redirects (3xx) on profile fetches.
3. Implementations **SHOULD** enforce connect and response timeouts on
   profile fetches.
4. Implementations **SHOULD** cache profiles with a minimum TTL floor
   of 60 seconds, regardless of the origin's `Cache-Control` headers.
5. Implementations **MAY** refresh profiles asynchronously using
   stale-while-revalidate semantics.
6. On signature verification failure with an unknown `kid`,
   implementations **MAY** force-refresh the cached profile — but
   **MUST NOT** do so more than once per TTL floor per origin.

If a profile cannot be fetched (timeout, DNS failure, 5xx) or fails
validation (invalid schema, signing keys, signature mismatch),
businesses **MUST** reject the request with an appropriate error and
status code (see [Error Handling](#error-handling)).

## Transport Layer

UCP supports multiple transport protocols. Platforms and businesses effectively
negotiate the transport via `services` on their profiles.

### REST Transport (Core)

UCP supports **HTTP/1.1** (or higher) using RESTful patterns.

- **Content-Type:** Requests and responses **MUST** use `application/json`.
- **Methods:** Implementations **MUST** use standard HTTP verbs (e.g., `POST`
    for creation, `GET` for retrieval).
- **Status Codes:** Implementations **MUST** use standard HTTP status codes
    (e.g., 200, 201, 400, 401, 500).

### Model Context Protocol (MCP)

UCP supports **[MCP protocol](https://modelcontextprotocol.io/specification/)**,
which operates over JSON-RPC.

#### Request Format

MCP requests use the `tools/call` method with the operation name in
`params.name` and UCP payload in `params.arguments`:

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "create_checkout",
    "arguments": {
      "meta": {"ucp-agent": {"profile": "https://..."}},
      "checkout": {"line_items": [...]}
    }
  },
  "id": 1
}
```

#### Response Format

MCP tool responses use a dual-output pattern for backward compatibility. UCP
MCP servers:

- **MUST** return the UCP response payload in `structuredContent`
- **SHOULD** declare `outputSchema` in tool definitions, referencing the
    appropriate UCP JSON Schema for the capability
- **SHOULD** also return serialized JSON in `content[]` for backward
    compatibility with clients not supporting `structuredContent`

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "structuredContent": {
      "checkout": {
        "ucp": {"version": "{{ ucp_version }}", "capabilities": {...}},
        "id": "checkout_abc123",
        "status": "incomplete",
        ...
      }
    },
    "content": [
      {"type": "text", "text": "{\"checkout\":{\"ucp\":{...},\"id\":\"checkout_abc123\",...}}"}
    ]
  }
}
```

### Agent-to-Agent Protocol (A2A)

A business **MAY** expose an A2A agent that supports UCP as an A2A Extension,
allowing integration with platforms over structured UCP data types.

### Embedded Protocol (EP)

A business **MAY** embed an interface onto an eligible host that would
receive events as the user interacts with the interface and delegate key user
actions.

Initiation comes through a `continue_url` that is returned by the business.

## Standard Capabilities

UCP defines a set of standard capabilities:

| Capability Name      | ID (URI)                                                              | Description                                                                                                  |
| :------------------- | :-------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **Cart**.            | [schemas/shopping/cart.json](site:schemas/shopping/cart.json)         | Enables basket building before purchase intent is established.                                               |
| **Checkout**         | [schemas/shopping/checkout.json](site:schemas/shopping/checkout.json) | Facilitates the creation and management of checkout sessions, including cart management and tax calculation. |
| **Identity Linking** | -                                                                     | Enables platforms to obtain authorization via OAuth 2.0 to perform actions on a user's behalf.               |
| **Order**            | [schemas/shopping/order.json](site:schemas/shopping/order.json)       | Allows businesses to push asynchronous updates about an order's lifecycle (shipping, delivery, returns).     |

### Definition & Extensions

Detailed definitions for endpoints, schemas, and valid extensions for each
capability are provided in their respective specification files. Extensions are
typically versioned and defined alongside their parent capability.

## Security

### Transport Security

All UCP communication **MUST** occur over **HTTPS**.

### Data Privacy

Sensitive data (such as Payment Credentials or PII) **MUST** be handled
according to PCI-DSS and GDPR guidelines. UCP encourages the use of tokenized
payment data to minimize business and platform liability.

### Signals

Businesses require environment data for authorization, rate
limiting, and abuse prevention. Signal values **MUST NOT** be buyer-asserted
claims — platforms provide signals based on direct observation (e.g.,
connection IP, user agent) or by relaying independently verifiable
third-party attestations, such as cryptographically signed results from an
external verifier that the business can validate against the provider's
published key set.

All signal keys **MUST** use reverse-domain naming to ensure provenance and
prevent collisions when multiple extensions contribute to the shared namespace.
Well-known signals use the `dev.ucp` namespace (e.g., `dev.ucp.buyer_ip`);
extension signals use their own namespace (e.g., `com.example.device_id`).

```json
{
  "signals": {
    "dev.ucp.buyer_ip": "203.0.113.42",
    "dev.ucp.user_agent": "Mozilla/5.0 ...",
    "com.example.attestation": {
      "provider_jwks": "https://example.com/.well-known/jwks.json",
      "kid": "example-key-2026-01",
      "payload": { "id": "att-7c3e9f", "pass": true, "...": "..." },
      "sig": "base64url..."
    }
  }
}
```

Signal fields may contain personally identifiable information
(PII). Platforms **SHOULD** include only signals relevant to the current
transaction. Businesses **SHOULD NOT** persist signal data beyond the
operational needs of the transaction (e.g., order finalization, fraud review).

Businesses **MAY** use messages with code `signal` to request additional
data. The `path` field identifies the requested signal; the message `type`
determines enforcement. An `error` blocks status progression until the
signal is provided; an `info` is advisory and non-blocking.

```json
{
  "messages": [
    {
      "type": "error",
      "code": "signal",
      "path": "$.signals['dev.ucp.buyer_ip']",
      "content": "Buyer IP is required to proceed."
    },
    {
      "type": "info",
      "code": "signal",
      "path": "$.signals['dev.ucp.user_agent']",
      "content": "Providing user agent may improve checkout outcomes."
    }
  ]
}
```

### Transaction Integrity and Non-Repudiation

For scenarios requiring cryptographic proof of authorization (e.g., autonomous
agents, high-value transactions), UCP supports the **AP2 Mandates Extension**
(`dev.ucp.shopping.ap2_mandate`). When this optional extension is negotiated:

- Businesses provide a cryptographic signature on checkout terms
- Platforms provide cryptographic mandates proving user authorization

This mechanism provides strong, end-to-end cryptographic assurances about
transaction details and participant consent, significantly reducing risks of
tampering and disputes.

See [AP2 Mandates Extension](ap2-mandates.md) for complete specification,
implementation guide, and examples.

## Versioning

### Version Format

UCP uses date-based versioning in the format `YYYY-MM-DD`. This provides
clear chronological ordering and unambiguous version comparison.

### Version Discovery and Negotiation

UCP prioritizes strong backwards compatibility. Businesses implementing a
version **SHOULD** handle requests from platforms using that version or older.

Both businesses and platforms declare a single version in their profiles:

#### Example

=== "Business Profile"

    ```json
    {
      "ucp": {
        "version": "{{ ucp_version }}",
        "services": { ... },
        "capabilities": { ... },
        "payment_handlers": { ... }
      }
    }
    ```

=== "Platform Profile"

    ```json
    {
      "ucp": {
        "version": "{{ ucp_version }}",
        "services": { ... },
        "capabilities": { ... },
        "payment_handlers": { ... }
      }
    }
    ```

### Version Negotiation

![High-level resolution flow sequence diagram](site:specification/images/ucp-discovery-negotiation.png)

Version compatibility operates at two levels: the **protocol version**
and **capability versions**. The protocol version (`ucp.version`)
governs core protocol mechanisms — discovery, negotiation flow,
transport bindings, and signature requirements. Capability versions
govern the semantics of each feature independently, as defined in
[Independent Component Versioning](#independent-component-versioning).

#### Protocol Version

The `version` field declares the business's current protocol version.
The profile at `/.well-known/ucp` describes the capabilities, services,
and payment handlers available at that version.

Businesses that support older protocol versions **SHOULD** declare a
`supported_versions` object mapping each older version to a profile
URI. Each URI points to a complete, self-contained profile for that
version — including its own capabilities, services, payment handlers,
and signing keys. When `supported_versions` is omitted, only
`version` is supported.

```json
{
  "ucp": {
    "version": "2026-01-23",
    "supported_versions": {
      "2026-01-11": "https://business.example.com/.well-known/ucp/2026-01-11"
    }
  }
}
```

##### Initial Service and Capability Discovery

Platforms discover a business's capabilities through the following flow:

1. Platform fetches `/.well-known/ucp` — this is the current version
    profile.
2. If the platform's protocol version matches `version`: use this
    profile directly. Proceed to capability negotiation.
3. If the platform's protocol version is a key in
    `supported_versions`: fetch the profile at the mapped URI. This
    profile describes the capabilities available at that protocol
    version. Proceed to capability negotiation.
4. Otherwise: the business does not support the platform's protocol
    version. Platforms **SHOULD NOT** send requests with an incompatible
    version; businesses **MUST** respond with a `version_unsupported`
    error.

Version-specific profiles are leaf documents — they describe exactly
one protocol version and **MUST NOT** contain a `supported_versions`
field.

##### Request-Time Validation

Businesses **MUST** validate the platform's protocol version on
every request:

1. Platform declares the protocol version it uses via the
    `version` field in the profile referenced in the request.
2. Business validates:
    - If the platform's `version` matches the business's `version`
        or is a key in `supported_versions`: the request **MAY**
        proceed to capability negotiation using the matching
        version of the business profile.
    - Otherwise: Business **MUST** return a `version_unsupported`
        error.
3. If capability negotiation yields no mutually supported version
    for a capability required by the requested operation, the
    business **MUST** return a `capabilities_incompatible` error
    (see [Error Handling](#error-handling)).
4. Businesses **MUST** include the negotiated protocol version in
    every response.

Response with version confirmation:

```json
{
  "ucp": {
    "version": "{{ ucp_version }}",
    "capabilities": { ... },
    "payment_handlers": { ... }
  },
  "id": "checkout_123",
  "status": "incomplete"
  ...other checkout fields
}
```

Version unsupported error — no resource is created:

```json
{
  "ucp": { "version": "2026-01-11", "status": "error" },
  "messages": [{
    "type": "error",
    "code": "version_unsupported",
    "content": "Version 2026-01-12 is not supported. This business implements version 2026-01-11.",
    "severity": "unrecoverable"
  }],
  "continue_url": "https://merchant.com/"
}
```

#### Capability Versions

Capability versions are negotiated independently of the protocol
version. Each capability in the profile is an array. Multiple entries
for the same capability, each with a different `version`, advertise
support for multiple versions of that capability. The capability
intersection algorithm considers only capability versions supported
by both parties.

Businesses **MUST** include only capabilities compatible with the
negotiated protocol version in their response. A capability that
depends on features introduced in a newer protocol version **MUST
NOT** be included when processing at an older protocol version.

### Backwards Compatibility

#### Backwards-Compatible Changes

The following changes **MAY** be introduced without a new version:

- Adding new non-required fields to responses
- Adding new non-required parameters to requests
- Adding new endpoints, methods, or operations to a transport
- Adding new error codes with existing error structures
- Adding new values to enums (unless explicitly documented as exhaustive)
- Changing the order of fields in responses
- Changing the length or format of opaque strings (IDs, tokens)

#### Breaking Changes

The following changes **MUST NOT** be introduced without a new version:

- Removing or renaming existing fields
- Changing field types or semantics
- Making non-required fields required
- Removing operations, methods, or endpoints
- Changing authentication or authorization requirements
- Modifying existing protocol flow or state machine
- Changing the meaning of existing error codes

### Independent Component Versioning

- UCP protocol versions independently from capabilities.
- Each capability versions independently from other capabilities.
- Capabilities **MUST** follow the same backwards compatibility rules as the
    protocol.
- Businesses **MUST** validate capability version compatibility using the same
    logic as what's described above.
- Transports **MAY** define their own version handling mechanisms.

#### UCP Capabilities (`dev.ucp.*`)

UCP-authored capabilities version with protocol releases by default. Individual
capabilities **MAY** version independently when breaking changes are required
outside the protocol release cycle.

#### Vendor Capabilities (`com.{vendor}.*`)

Capabilities outside the `dev.ucp.*` namespace version fully independently.
Vendors control their own release schedules and versioning strategy.

## Glossary

| Term                              | Acronym | Definition                                                                                                                                                |
| :-------------------------------- | :------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Agent Payments Protocol**       | AP2     | An open protocol designed to enable AI agents to securely interoperate and complete payments autonomously. UCP leverages AP2 for secure payment mandates. |
| **Agent2Agent Protocol**          | A2A     | An open standard for secure, collaborative communication between diverse AI agents. UCP can use A2A as a transport layer.                                 |
| **Capability**                    | -       | A standalone core feature that a business supports (e.g., Checkout, Identity Linking). Capabilities are the fundamental "verbs" of UCP.                   |
| **Credential Provider**           | CP      | A trusted entity (like a digital wallet) responsible for securely managing and executing the user's payment and identity credentials.                     |
| **Extension**                     | -       | An optional capability that augments another capability via the `extends` field. Extensions appear in `ucp.capabilities[]` alongside core capabilities.   |
| **Profile**                       | -       | A JSON document hosted by businesses and platforms at a well-known URI, declaring their identity, supported capabilities, and endpoints.                  |
| **Business**                      | -       | The entity selling goods or services. In UCP, they act as the **Merchant of Record (MoR)**, retaining financial liability and ownership of the order.     |
| **Model Context Protocol**        | MCP     | A protocol standardizing how AI models connect to external data and tools. UCP capabilities map 1:1 to MCP tools.                                         |
| **Universal Commerce Protocol**   | UCP     | The standard defined in this document, enabling interoperability between commerce entities via standardized capabilities and discovery.                   |
| **Payment Service Provider**      | PSP     | The financial infrastructure provider that processes payments, authorizations, and settlements on behalf of the business.                                 |
| **Platform**                      | -       | The consumer-facing surface (AI agent, app, website) acting on behalf of the user to discover businesses and facilitate commerce.                         |
| **Verifiable Digital Credential** | VDC     | An Issuer-signed credential (set of claims) whose authenticity can be verified cryptographically. Used in UCP for secure payment authorizations.          |
