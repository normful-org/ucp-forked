# UCP Implementation Guide for B2B E-Commerce System

This guide explains what you need to implement for your B2B e-commerce system in Japan, based on the UCP (Universal Commerce Protocol) specification.

## Overview

Your system will be the **Business** side (seller providing the API). Since you have:
- **No payment processing** - checkout completes without payment instruments
- **REST API only** - no MCP, A2A, or embedded protocols
- **Bearer token authentication** - your own user accounts
- **User-specific promotional pricing** - not discount codes
- **Internal shipping** - hardcoded fees per product
- **Single business** - not a marketplace

---

## 1. Discovery & Profile

### What to Implement

Host a JSON document at `/.well-known/ucp` that declares your capabilities, services, and endpoints.

### Key Requirements

| Requirement | Description | Reference |
|-------------|-------------|-----------|
| **HTTPS Required** | Must be served over HTTPS | [overview.md - Profile Requirements](specification/overview.md#profile-requirements) |
| **No Redirects** | Profile endpoint must not use 3xx redirects | [overview.md - Profile Requirements](specification/overview.md#profile-requirements) |
| **Cache-Control** | Include `public` and `max-age` of at least 60 seconds | [overview.md - Profile Requirements](specification/overview.md#profile-requirements) |

### Example Business Profile

```json
{
  "ucp": {
    "version": "2026-01-15",
    "services": {
      "dev.ucp.shopping": [
        {
          "version": "2026-01-15",
          "spec": "https://ucp.dev/2026-01-15/specification/overview",
          "transport": "rest",
          "endpoint": "https://your-business.com/api/v1",
          "schema": "https://ucp.dev/2026-01-15/services/shopping/rest.openapi.json"
        }
      ]
    },
    "capabilities": {
      "dev.ucp.shopping.cart": [
        {
          "version": "2026-01-15",
          "spec": "https://ucp.dev/2026-01-15/specification/cart",
          "schema": "https://ucp.dev/2026-01-15/schemas/shopping/cart.json"
        }
      ],
      "dev.ucp.shopping.checkout": [
        {
          "version": "2026-01-15",
          "spec": "https://ucp.dev/2026-01-15/specification/checkout",
          "schema": "https://ucp.dev/2026-01-15/schemas/shopping/checkout.json"
        }
      ],
      "dev.ucp.shopping.fulfillment": [
        {
          "version": "2026-01-15",
          "spec": "https://ucp.dev/2026-01-15/specification/fulfillment",
          "schema": "https://ucp.dev/2026-01-15/schemas/shopping/fulfillment.json",
          "extends": "dev.ucp.shopping.checkout"
        }
      ],
      "dev.ucp.shopping.order": [
        {
          "version": "2026-01-15",
          "spec": "https://ucp.dev/2026-01-15/specification/order",
          "schema": "https://ucp.dev/2026-01-15/schemas/shopping/order.json"
        }
      ],
      "dev.ucp.shopping.catalog.search": [
        {
          "version": "2026-01-15",
          "spec": "https://ucp.dev/2026-01-15/specification/catalog/search",
          "schema": "https://ucp.dev/2026-01-15/schemas/shopping/catalog_search.json"
        }
      ],
      "dev.ucp.shopping.catalog.lookup": [
        {
          "version": "2026-01-15",
          "spec": "https://ucp.dev/2026-01-15/specification/catalog/lookup",
          "schema": "https://ucp.dev/2026-01-15/schemas/shopping/catalog_lookup.json"
        }
      ]
    }
  }
}
```

### Further Reading

- [overview.md - Profile Structure](specification/overview.md#profile-structure)
- [overview.md - Discovery & Negotiation](specification/overview.md#discovery-governance-and-negotiation)

---

## 2. Authentication

### What to Implement

Since you use your own user accounts with Bearer tokens:

| Requirement | Description | Reference |
|-------------|-------------|-----------|
| **Authorization Header** | Accept `Authorization: Bearer {token}` | [cart-rest.md - Authentication](specification/cart-rest.md#authentication) |
| **Identity Binding** | Verify authenticated identity matches UCP-Agent header | [overview.md - Identity Binding](specification/overview.md#identity-binding) |
| **401 Response** | Return 401 for missing/invalid tokens | [overview.md - Error Codes](specification/overview.md#error-codes) |

### Notes for Your System

- All checkouts require authentication (B2B users must be registered)
- You don't need OAuth, mTLS, or HTTP Message Signatures
- The `UCP-Agent` header identifies the platform/client making requests

### Further Reading

- [overview.md - Authentication Mechanisms](specification/overview.md#authentication-mechanisms)
- [checkout-rest.md - Security Considerations](specification/checkout-rest.md#security-considerations)

---

## 3. Product Catalog

### What to Implement

Two endpoints for product discovery:

| Endpoint | Method | Purpose | Reference |
|----------|--------|---------|-----------|
| `/catalog/search` | POST | Search products by query/filters | [catalog/rest.md](specification/catalog/rest.md#post-catalogsearch) |
| `/catalog/lookup` | POST | Retrieve products by ID | [catalog/rest.md](specification/catalog/rest.md#post-cataloglookup) |

### Key Data Structures

#### Product
```json
{
  "id": "prod_123",
  "title": "Industrial Widget",
  "description": { "plain": "High-quality industrial widget" },
  "price_range": {
    "min": { "amount": 5000, "currency": "JPY" },
    "max": { "amount": 5000, "currency": "JPY" }
  },
  "variants": [
    {
      "id": "var_123",
      "sku": "WIDGET-001",
      "title": "Standard",
      "price": { "amount": 5000, "currency": "JPY" },
      "availability": { "available": true }
    }
  ]
}
```

### User-Specific Pricing

For B2B user-specific promotional pricing:
- Look up the authenticated user from the Bearer token
- Apply their specific pricing tier to the `price` field
- You can use `messages` with `code: "eligibility_benefit"` to explain pricing

### Further Reading

- [catalog/index.md - Overview](specification/catalog/index.md)
- [catalog/search.md - Search Capability](specification/catalog/search.md)
- [catalog/lookup.md - Lookup Capability](specification/catalog/lookup.md)
- [catalog/rest.md - REST Binding](specification/catalog/rest.md)

---

## 4. Cart

### What to Implement

Four endpoints for cart management:

| Endpoint | Method | Purpose | Reference |
|----------|--------|---------|-----------|
| `/carts` | POST | Create a cart session | [cart-rest.md - Create Cart](specification/cart-rest.md#create-cart) |
| `/carts/{id}` | GET | Get cart state | [cart-rest.md - Get Cart](specification/cart-rest.md#get-cart) |
| `/carts/{id}` | PUT | Update cart (full replacement) | [cart-rest.md - Update Cart](specification/cart-rest.md#update-cart) |
| `/carts/{id}/cancel` | POST | Cancel cart | [cart-rest.md - Cancel Cart](specification/cart-rest.md#cancel-cart) |

### Key Data Structures

#### Cart Request
```json
{
  "line_items": [
    {
      "item": { "id": "var_123" },
      "quantity": 10
    }
  ],
  "context": {
    "address_country": "JP",
    "postal_code": "100-0001"
  }
}
```

#### Cart Response
```json
{
  "ucp": {
    "version": "2026-01-15",
    "capabilities": { "dev.ucp.shopping.cart": [{"version": "2026-01-15"}] }
  },
  "id": "cart_abc123",
  "line_items": [
    {
      "id": "li_1",
      "item": { "id": "var_123", "title": "Industrial Widget", "price": 5000 },
      "quantity": 10,
      "totals": [
        {"type": "subtotal", "amount": 50000},
        {"type": "total", "amount": 50000}
      ]
    }
  ],
  "currency": "JPY",
  "totals": [
    {"type": "subtotal", "amount": 50000},
    {"type": "total", "amount": 50000}
  ],
  "continue_url": "https://your-business.com/cart?cart=cart_abc123",
  "expires_at": "2026-01-16T12:00:00Z"
}
```

### Cart vs Checkout

| Aspect | Cart | Checkout |
|--------|------|----------|
| Purpose | Pre-purchase exploration | Purchase finalization |
| Status | Binary (exists/not found) | Lifecycle (`incomplete` → `completed`) |
| Totals | Estimates | Final pricing |

### Further Reading

- [cart.md - Cart Capability](specification/cart.md)
- [cart-rest.md - REST Binding](specification/cart-rest.md)

---

## 5. Checkout

### What to Implement

Five endpoints for checkout management:

| Endpoint | Method | Purpose | Reference |
|----------|--------|---------|-----------|
| `/checkout-sessions` | POST | Create checkout session | [checkout-rest.md - Create Checkout](specification/checkout-rest.md#create-checkout) |
| `/checkout-sessions/{id}` | GET | Get checkout state | [checkout-rest.md - Get Checkout](specification/checkout-rest.md#get-checkout) |
| `/checkout-sessions/{id}` | PUT | Update checkout (full replacement) | [checkout-rest.md - Update Checkout](specification/checkout-rest.md#update-checkout) |
| `/checkout-sessions/{id}/complete` | POST | Finalize and place order | [checkout-rest.md - Complete Checkout](specification/checkout-rest.md#complete-checkout) |
| `/checkout-sessions/{id}/cancel` | POST | Cancel checkout | [checkout-rest.md - Cancel Checkout](specification/checkout-rest.md#cancel-checkout) |

### Checkout Status Lifecycle

Since you have **no payments**, your simplified flow:

```
incomplete → ready_for_complete → complete_in_progress → completed
     ↓              ↓
     └──────────────→ canceled
```

| Status | Meaning | Your Action |
|--------|---------|-------------|
| `incomplete` | Missing required info | Return messages indicating what's needed |
| `ready_for_complete` | All info collected | Platform can call complete |
| `complete_in_progress` | Processing completion | Create order, send confirmation |
| `completed` | Order placed | Return order ID |
| `canceled` | Session invalid/expired | - |

### Key Data Structures

#### Checkout Request (Create)
```json
{
  "line_items": [
    {
      "item": { "id": "var_123", "title": "Industrial Widget", "price": 5000 },
      "quantity": 10
    }
  ],
  "cart_id": "cart_abc123"  // Optional: convert from cart
}
```

#### Checkout Response
```json
{
  "ucp": {
    "version": "2026-01-15",
    "capabilities": {
      "dev.ucp.shopping.checkout": [{"version": "2026-01-15"}],
      "dev.ucp.shopping.fulfillment": [{"version": "2026-01-15"}]
    }
  },
  "id": "chk_xyz789",
  "status": "incomplete",
  "messages": [
    {
      "type": "error",
      "code": "missing",
      "path": "$.buyer.email",
      "content": "Buyer email is required",
      "severity": "recoverable"
    }
  ],
  "currency": "JPY",
  "line_items": [...],
  "buyer": { "email": "buyer@company.jp", "first_name": "Taro" },
  "totals": [...],
  "fulfillment": { "methods": [...] },
  "continue_url": "https://your-business.com/checkout/chk_xyz789"
}
```

### Complete Checkout (No Payment)

Since you have no payments, the complete request is simpler:

```json
POST /checkout-sessions/{id}/complete
{
  "signals": {
    "dev.ucp.buyer_ip": "203.0.113.42",
    "dev.ucp.user_agent": "Mozilla/5.0 ..."
  }
}
```

### Further Reading

- [checkout.md - Checkout Capability](specification/checkout.md)
- [checkout-rest.md - REST Binding](specification/checkout-rest.md)
- [checkout.md - Status Lifecycle](specification/checkout.md#checkout-status-lifecycle)
- [checkout.md - Error Handling](specification/checkout.md#error-handling)

---

## 6. Fulfillment (Shipping)

### What to Implement

Since you handle shipping internally with hardcoded fees per product:

- Add a `fulfillment` object to checkout responses
- Include shipping options with your hardcoded fees
- Support destination address collection

### Key Data Structures

#### Fulfillment Method
```json
{
  "fulfillment": {
    "methods": [
      {
        "id": "shipping_1",
        "type": "shipping",
        "line_item_ids": ["li_1", "li_2"],
        "selected_destination_id": "dest_1",
        "destinations": [
          {
            "id": "dest_1",
            "street_address": "1-2-3 Ginza",
            "address_locality": "Chuo-ku",
            "address_region": "Tokyo",
            "postal_code": "104-0061",
            "address_country": "JP"
          }
        ],
        "groups": [
          {
            "id": "package_1",
            "line_item_ids": ["li_1", "li_2"],
            "selected_option_id": "standard",
            "options": [
              {
                "id": "standard",
                "title": "Standard Shipping",
                "description": "Arrives in 3-5 business days",
                "totals": [
                  { "type": "total", "amount": 500 }  // Your hardcoded fee
                ]
              },
              {
                "id": "express",
                "title": "Express Shipping",
                "description": "Next business day",
                "totals": [
                  { "type": "total", "amount": 1500 }  // Your hardcoded fee
                ]
              }
            ]
          }
        ]
      }
    ]
  }
}
```

### Your Simplified Approach

Since you have hardcoded shipping fees per product:
1. Sum the shipping fees for all line items
2. Return as a single shipping option (or multiple if you offer tiers)
3. No need for carrier integrations or real-time rates

### Further Reading

- [fulfillment.md - Fulfillment Extension](specification/fulfillment.md)
- [fulfillment.md - Rendering](specification/fulfillment.md#rendering)
- [checkout-rest.md - Update Fulfillment](specification/checkout-rest.md#update-fulfillment)

---

## 7. Orders

### What to Implement

After checkout completion, create an order record and send updates via webhooks.

### Order Data Structure

```json
{
  "ucp": {
    "version": "2026-01-15",
    "capabilities": { "dev.ucp.shopping.order": [{"version": "2026-01-15"}] }
  },
  "id": "order_abc123",
  "checkout_id": "chk_xyz789",
  "permalink_url": "https://your-business.com/orders/abc123",
  "line_items": [
    {
      "id": "li_1",
      "item": { "id": "var_123", "title": "Industrial Widget", "price": 5000 },
      "quantity": { "total": 10, "fulfilled": 0 },
      "status": "processing"
    }
  ],
  "fulfillment": {
    "expectations": [
      {
        "id": "exp_1",
        "line_items": [{ "id": "li_1", "quantity": 10 }],
        "method_type": "shipping",
        "destination": { "street_address": "1-2-3 Ginza", ... },
        "description": "Arrives in 3-5 business days",
        "fulfillable_on": "now"
      }
    ],
    "events": []  // Append as items ship
  },
  "adjustments": [],  // Refunds, returns, etc.
  "totals": [...]
}
```

### Webhooks (If Supporting Platforms)

If you need to push order updates to external platforms:

| Requirement | Description | Reference |
|-------------|-------------|-----------|
| **Webhook URL** | Platform provides in capability config | [order.md - Webhook URL](specification/order.md#webhook-url-configuration) |
| **Full Entity** | Send complete order, not deltas | [order.md - Guidelines](specification/order.md#guidelines) |
| **Retry** | Retry failed deliveries | [order.md - Guidelines](specification/order.md#guidelines) |

### Further Reading

- [order.md - Order Capability](specification/order.md)
- [order.md - Data Model](specification/order.md#data-model)
- [order.md - Fulfillment Events](specification/order.md#fulfillment-events)

---

## 8. Totals & Pricing

### Totals Structure

Every cart/checkout response must include a `totals` array:

| Type | Sign | Description |
|------|------|-------------|
| `subtotal` | + | Sum of line item prices (REQUIRED) |
| `fulfillment` | + | Shipping/delivery charges |
| `tax` | + | Tax charges (Japanese consumption tax) |
| `fee` | + | Any additional fees |
| `total` | = | Grand total (REQUIRED, exactly one) |

### Example Totals
```json
"totals": [
  { "type": "subtotal", "amount": 50000 },
  { "type": "fulfillment", "amount": 500, "display_text": "Shipping" },
  { "type": "tax", "amount": 5050, "display_text": "Consumption Tax (10%)" },
  { "type": "total", "amount": 55550 }
]
```

### Amounts Format

All amounts are in **minor units** (e.g., cents for USD, yen for JPY):
- 100 JPY = `100`
- 10% tax on 50000 JPY = `5000`

### Further Reading

- [checkout.md - Totals](specification/checkout.md#totals)
- [checkout.md - Rendering Contract](specification/checkout.md#rendering-contract)

---

## 9. Error Handling

### Two-Layer Error Model

1. **Transport Errors** - HTTP status codes for protocol issues
2. **Business Outcomes** - HTTP 200 with `messages` array for application-level issues

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success (including business errors in messages) |
| 201 | Resource created |
| 400 | Bad request (malformed JSON) |
| 401 | Unauthorized (missing/invalid token) |
| 403 | Forbidden (insufficient permissions) |
| 409 | Conflict (idempotency key reuse) |
| 422 | Profile malformed |
| 424 | Profile unreachable |
| 429 | Rate limited |
| 500 | Server error |

### Message Severity

| Severity | Meaning | Action |
|----------|---------|--------|
| `recoverable` | Platform can fix via API update | Update and retry |
| `requires_buyer_input` | Need buyer input (not via API) | Hand off via continue_url |
| `requires_buyer_review` | Need buyer authorization | Hand off via continue_url |
| `unrecoverable` | No resource exists | Start fresh |

### Example Error Response
```json
{
  "ucp": { "version": "2026-01-15", "status": "error" },
  "messages": [
    {
      "type": "error",
      "code": "out_of_stock",
      "content": "Requested quantity not available",
      "severity": "unrecoverable"
    }
  ],
  "continue_url": "https://your-business.com/"
}
```

### Further Reading

- [overview.md - Error Handling](specification/overview.md#error-handling)
- [checkout.md - Error Handling](specification/checkout.md#error-handling)
- [checkout-rest.md - Error Responses](specification/checkout-rest.md#error-responses)

---

## 10. Continue URL

### What to Implement

Provide a `continue_url` for fallback to your web UI:

| Status | Requirement |
|--------|-------------|
| `requires_escalation` | **MUST** provide continue_url |
| Other non-terminal | **SHOULD** provide continue_url |
| `completed`, `canceled` | Should omit |

### Example
```json
{
  "continue_url": "https://your-business.com/checkout/chk_xyz789"
}
```

### Further Reading

- [checkout.md - Continue URL](specification/checkout.md#continue-url)

---

## 11. UCP Response Envelope

### What to Include

Every response must include a `ucp` object:

```json
{
  "ucp": {
    "version": "2026-01-15",
    "capabilities": {
      "dev.ucp.shopping.checkout": [{"version": "2026-01-15"}],
      "dev.ucp.shopping.fulfillment": [{"version": "2026-01-15"}]
    }
  },
  // ... rest of response
}
```

### Status Field

Include `status: "error"` when no valid resource exists:

```json
{
  "ucp": { "version": "2026-01-15", "status": "error" },
  "messages": [...]
}
```

### Further Reading

- [overview.md - Capability Declaration in Responses](specification/overview.md#capability-declaration-in-responses)

---

## 12. Idempotency

### What to Implement

Support idempotent operations for state-modifying requests:

| Requirement | Description |
|-------------|-------------|
| **Idempotency-Key Header** | Accept `Idempotency-Key` header |
| **Storage** | Store key with result for at least 24 hours |
| **Duplicate Handling** | Return cached result for same key |
| **Conflict** | Return 409 if key reused with different params |

### Further Reading

- [cart-rest.md - Specific Header Requirements](specification/cart-rest.md#specific-header-requirements)
- [checkout-rest.md - Specific Header Requirements](specification/checkout-rest.md#specific-header-requirements)

---

## Implementation Checklist

### Phase 1: Core Infrastructure
- [ ] Host business profile at `/.well-known/ucp`
- [ ] Implement Bearer token authentication
- [ ] Set up base URL structure (e.g., `/api/v1`)

### Phase 2: Catalog
- [ ] `POST /catalog/search` - Search products
- [ ] `POST /catalog/lookup` - Lookup products by ID
- [ ] Implement user-specific pricing lookup

### Phase 3: Cart
- [ ] `POST /carts` - Create cart
- [ ] `GET /carts/{id}` - Get cart
- [ ] `PUT /carts/{id}` - Update cart
- [ ] `POST /carts/{id}/cancel` - Cancel cart

### Phase 4: Checkout
- [ ] `POST /checkout-sessions` - Create checkout
- [ ] `GET /checkout-sessions/{id}` - Get checkout
- [ ] `PUT /checkout-sessions/{id}` - Update checkout
- [ ] `POST /checkout-sessions/{id}/complete` - Complete checkout
- [ ] `POST /checkout-sessions/{id}/cancel` - Cancel checkout

### Phase 5: Fulfillment
- [ ] Add fulfillment object to checkout responses
- [ ] Implement shipping options with hardcoded fees
- [ ] Handle destination address collection

### Phase 6: Orders
- [ ] Create order records on checkout completion
- [ ] Implement order lookup (`GET /orders/{id}` if needed)
- [ ] Send order confirmation emails

### Phase 7: Polish
- [ ] Implement idempotency keys
- [ ] Add proper error messages
- [ ] Set up continue_url for all states
- [ ] Add signals collection (buyer IP, user agent)

---

## Quick Reference: All Endpoints

| Endpoint | Method | Capability | Description |
|----------|--------|------------|-------------|
| `/.well-known/ucp` | GET | - | Business profile discovery |
| `/catalog/search` | POST | `catalog.search` | Search products |
| `/catalog/lookup` | POST | `catalog.lookup` | Lookup products by ID |
| `/carts` | POST | `cart` | Create cart |
| `/carts/{id}` | GET | `cart` | Get cart |
| `/carts/{id}` | PUT | `cart` | Update cart |
| `/carts/{id}/cancel` | POST | `cart` | Cancel cart |
| `/checkout-sessions` | POST | `checkout` | Create checkout |
| `/checkout-sessions/{id}` | GET | `checkout` | Get checkout |
| `/checkout-sessions/{id}` | PUT | `checkout` | Update checkout |
| `/checkout-sessions/{id}/complete` | POST | `checkout` | Complete checkout |
| `/checkout-sessions/{id}/cancel` | POST | `checkout` | Cancel checkout |

---

## Specification Files Reference

| File | Purpose |
|------|---------|
| [overview.md](specification/overview.md) | Core protocol, discovery, negotiation |
| [cart.md](specification/cart.md) | Cart capability definition |
| [cart-rest.md](specification/cart-rest.md) | Cart REST binding |
| [checkout.md](specification/checkout.md) | Checkout capability definition |
| [checkout-rest.md](specification/checkout-rest.md) | Checkout REST binding |
| [fulfillment.md](specification/fulfillment.md) | Fulfillment extension |
| [order.md](specification/order.md) | Order capability |
| [reference.md](specification/reference.md) | Schema reference |
| [catalog/index.md](specification/catalog/index.md) | Catalog overview |
| [catalog/rest.md](specification/catalog/rest.md) | Catalog REST binding |
| [catalog/search.md](specification/catalog/search.md) | Catalog search capability |
| [catalog/lookup.md](specification/catalog/lookup.md) | Catalog lookup capability |
