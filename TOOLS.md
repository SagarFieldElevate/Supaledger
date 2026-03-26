# SupaLedger MCP Server — Tool Reference

This document describes all 7 tools exposed by the SupaLedger MCP server. All tools are **read-only** and default to **summary mode**.

---

## Table of Contents

1. [platform_get_org_context](#1-platform_get_org_context)
2. [accounting_get_trial_balance](#2-accounting_get_trial_balance)
3. [accounting_get_profit_and_loss](#3-accounting_get_profit_and_loss)
4. [accounting_get_balance_sheet](#4-accounting_get_balance_sheet)
5. [accounting_get_ar_aging](#5-accounting_get_ar_aging)
6. [accounting_get_ap_aging](#6-accounting_get_ap_aging)
7. [crm_search_contacts](#7-crm_search_contacts)
8. [Annotations](#annotations)
9. [Error Handling](#error-handling)

---

## 1. platform_get_org_context

Get a summary of the user's business including name, active modules, key financial metrics, and recent activity. Call this at the start of a session to understand the business context.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `org_id` | string (UUID) | No | Organization ID. Omit to list all organizations the user belongs to. |

### Example Request (list organizations)

```json
{
  "name": "platform_get_org_context",
  "arguments": {}
}
```

### Example Response (list organizations)

```json
{
  "organizations": [
    {
      "id": "99b1e377-bdef-4f73-94dc-a6b0ae9b195a",
      "name": "Demo Corp",
      "slug": "demo-corp",
      "active_modules": ["accounting_core", "crm"]
    }
  ],
  "message": "You belong to 1 organization."
}
```

### Example Request (specific org)

```json
{
  "name": "platform_get_org_context",
  "arguments": {
    "org_id": "99b1e377-bdef-4f73-94dc-a6b0ae9b195a"
  }
}
```

### Example Response (specific org)

```json
{
  "org_name": "Demo Corp",
  "active_modules": ["accounting_core", "crm"],
  "base_currency": "USD",
  "fiscal_year_end": "December 31",
  "metrics": {
    "total_accounts": 23,
    "total_journal_entries": 10,
    "total_contacts": 5,
    "open_invoices": 2,
    "ar_balance": 3200.00
  },
  "recent_activity": "Last journal entry posted March 15, 2026"
}
```

---

## 2. accounting_get_trial_balance

Get the trial balance for an organization. Returns account balances summarized by account type. Use this when the user asks about account balances, financial position, or wants to verify the books are balanced.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `org_id` | string (UUID) | **Yes** | — | Organization ID |
| `start_date` | string (YYYY-MM-DD) | No | All time | Period start date |
| `end_date` | string (YYYY-MM-DD) | No | Today | Period end date |
| `format` | `"summary"` \| `"detail"` | No | `"summary"` | Summary returns totals by account type. Detail returns every account. |

### Example Request

```json
{
  "name": "accounting_get_trial_balance",
  "arguments": {
    "org_id": "99b1e377-bdef-4f73-94dc-a6b0ae9b195a"
  }
}
```

### Example Response (summary)

```json
{
  "as_of": "2026-03-26",
  "currency": "USD",
  "totals": {
    "total_debit": 44600.00,
    "total_credit": 44600.00,
    "balanced": true
  },
  "by_type": [
    { "account_type": "asset", "balance": 28500.00 },
    { "account_type": "liability", "balance": -8200.00 },
    { "account_type": "equity", "balance": -10000.00 },
    { "account_type": "income", "balance": -12400.00 },
    { "account_type": "expense", "balance": 2100.00 }
  ]
}
```

### Example Response (detail)

```json
{
  "as_of": "2026-03-26",
  "currency": "USD",
  "totals": {
    "total_debit": 44600.00,
    "total_credit": 44600.00,
    "balanced": true
  },
  "accounts": [
    { "code": "1000", "name": "Cash", "type": "asset", "debit": 22000.00, "credit": 0 },
    { "code": "1200", "name": "Accounts Receivable", "type": "asset", "debit": 6500.00, "credit": 0 },
    { "code": "2000", "name": "Accounts Payable", "type": "liability", "debit": 0, "credit": 8200.00 },
    { "code": "3000", "name": "Owner's Equity", "type": "equity", "debit": 0, "credit": 10000.00 },
    { "code": "4000", "name": "Revenue", "type": "income", "debit": 0, "credit": 12400.00 },
    { "code": "5000", "name": "Operating Expenses", "type": "expense", "debit": 2100.00, "credit": 0 }
  ]
}
```

---

## 3. accounting_get_profit_and_loss

Get the profit and loss (income statement) for a date range. Returns revenue, expenses, and net income. Use when the user asks about profitability, revenue, expenses, or P&L.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `org_id` | string (UUID) | **Yes** | — | Organization ID |
| `start_date` | string (YYYY-MM-DD) | **Yes** | — | Period start date |
| `end_date` | string (YYYY-MM-DD) | **Yes** | — | Period end date |
| `format` | `"summary"` \| `"detail"` | No | `"summary"` | Summary returns totals by category. Detail returns individual accounts. |

### Example Request

```json
{
  "name": "accounting_get_profit_and_loss",
  "arguments": {
    "org_id": "99b1e377-bdef-4f73-94dc-a6b0ae9b195a",
    "start_date": "2026-01-01",
    "end_date": "2026-03-31"
  }
}
```

### Example Response (summary)

```json
{
  "period": { "start": "2026-01-01", "end": "2026-03-31" },
  "currency": "USD",
  "income": {
    "total": 12400.00
  },
  "expenses": {
    "total": 2100.00
  },
  "net_income": 10300.00
}
```

### Example Response (detail)

```json
{
  "period": { "start": "2026-01-01", "end": "2026-03-31" },
  "currency": "USD",
  "income": {
    "accounts": [
      { "code": "4000", "name": "Consulting Revenue", "amount": 8400.00 },
      { "code": "4100", "name": "Product Sales", "amount": 4000.00 }
    ],
    "total": 12400.00
  },
  "expenses": {
    "accounts": [
      { "code": "5000", "name": "Rent", "amount": 1500.00 },
      { "code": "5100", "name": "Office Supplies", "amount": 600.00 }
    ],
    "total": 2100.00
  },
  "net_income": 10300.00
}
```

---

## 4. accounting_get_balance_sheet

Get the balance sheet as of a specific date. Returns assets, liabilities, equity, and retained earnings. Use when the user asks about net worth, assets, liabilities, or financial position.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `org_id` | string (UUID) | **Yes** | — | Organization ID |
| `as_of` | string (YYYY-MM-DD) | No | Today | Balance sheet date |
| `format` | `"summary"` \| `"detail"` | No | `"summary"` | Summary returns totals by section. Detail returns individual accounts. |

### Example Request

```json
{
  "name": "accounting_get_balance_sheet",
  "arguments": {
    "org_id": "99b1e377-bdef-4f73-94dc-a6b0ae9b195a"
  }
}
```

### Example Response (summary)

```json
{
  "as_of": "2026-03-26",
  "currency": "USD",
  "assets": {
    "total": 28500.00
  },
  "liabilities": {
    "total": 8200.00
  },
  "equity": {
    "total": 20300.00
  },
  "balanced": true
}
```

### Example Response (detail)

```json
{
  "as_of": "2026-03-26",
  "currency": "USD",
  "assets": {
    "accounts": [
      { "code": "1000", "name": "Cash", "balance": 22000.00 },
      { "code": "1200", "name": "Accounts Receivable", "balance": 6500.00 }
    ],
    "total": 28500.00
  },
  "liabilities": {
    "accounts": [
      { "code": "2000", "name": "Accounts Payable", "balance": 8200.00 }
    ],
    "total": 8200.00
  },
  "equity": {
    "accounts": [
      { "code": "3000", "name": "Owner's Equity", "balance": 10000.00 },
      { "code": "3900", "name": "Retained Earnings", "balance": 0 },
      { "name": "Net Income (current period)", "balance": 10300.00 }
    ],
    "total": 20300.00
  },
  "balanced": true
}
```

---

## 5. accounting_get_ar_aging

Get accounts receivable aging report. Shows outstanding customer invoices grouped by age: current, 1-30, 31-60, 61-90, and 90+ days overdue. Use when the user asks about money owed to them, overdue invoices, or collections.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `org_id` | string (UUID) | **Yes** | — | Organization ID |
| `as_of` | string (YYYY-MM-DD) | No | Today | Aging as of date |
| `format` | `"summary"` \| `"detail"` | No | `"summary"` | Summary returns bucket totals. Detail returns individual invoices. |

### Example Request

```json
{
  "name": "accounting_get_ar_aging",
  "arguments": {
    "org_id": "99b1e377-bdef-4f73-94dc-a6b0ae9b195a"
  }
}
```

### Example Response (summary)

```json
{
  "as_of": "2026-03-26",
  "currency": "USD",
  "buckets": {
    "current": { "amount": 1800.00, "invoice_count": 1 },
    "days_1_30": { "amount": 1400.00, "invoice_count": 1 },
    "days_31_60": { "amount": 0, "invoice_count": 0 },
    "days_61_90": { "amount": 0, "invoice_count": 0 },
    "days_90_plus": { "amount": 0, "invoice_count": 0 }
  },
  "total": 3200.00,
  "total_invoices": 2
}
```

### Example Response (detail)

```json
{
  "as_of": "2026-03-26",
  "currency": "USD",
  "invoices": [
    {
      "invoice_number": "INV-0001",
      "contact_name": "Acme Supplies",
      "due_date": "2026-03-30",
      "total": 1800.00,
      "amount_paid": 0,
      "outstanding": 1800.00,
      "bucket": "current"
    },
    {
      "invoice_number": "INV-0002",
      "contact_name": "Beta Services",
      "due_date": "2026-03-10",
      "total": 1400.00,
      "amount_paid": 0,
      "outstanding": 1400.00,
      "bucket": "days_1_30"
    }
  ],
  "total": 3200.00,
  "total_invoices": 2
}
```

---

## 6. accounting_get_ap_aging

Get accounts payable aging report. Shows outstanding bills grouped by age: current, 1-30, 31-60, 61-90, and 90+ days overdue. Use when the user asks about what they owe, unpaid bills, or vendor payments due.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `org_id` | string (UUID) | **Yes** | — | Organization ID |
| `as_of` | string (YYYY-MM-DD) | No | Today | Aging as of date |
| `format` | `"summary"` \| `"detail"` | No | `"summary"` | Summary returns bucket totals. Detail returns individual bills. |

### Example Request

```json
{
  "name": "accounting_get_ap_aging",
  "arguments": {
    "org_id": "99b1e377-bdef-4f73-94dc-a6b0ae9b195a"
  }
}
```

### Example Response (summary)

```json
{
  "as_of": "2026-03-26",
  "currency": "USD",
  "buckets": {
    "current": { "amount": 2500.00, "count": 1 },
    "days_1_30": { "amount": 750.00, "count": 1 },
    "days_31_60": { "amount": 0, "count": 0 },
    "days_61_90": { "amount": 0, "count": 0 },
    "days_90_plus": { "amount": 0, "count": 0 }
  },
  "total": 3250.00,
  "total_bills": 2
}
```

### Example Response (detail)

```json
{
  "as_of": "2026-03-26",
  "currency": "USD",
  "bills": [
    {
      "contact_name": "Office Depot",
      "bill_number": "BILL-0003",
      "due_date": "2026-04-01",
      "total": 2500.00,
      "amount_paid": 0,
      "outstanding": 2500.00
    },
    {
      "contact_name": "Cloud Hosting Co",
      "bill_number": "BILL-0004",
      "due_date": "2026-03-15",
      "total": 750.00,
      "amount_paid": 0,
      "outstanding": 750.00
    }
  ],
  "total": 3250.00,
  "total_bills": 2
}
```

---

## 7. crm_search_contacts

Search business contacts (customers, vendors, employees). Use when the user asks about a specific person or company, wants a customer list, or asks "who is [name]". Returns matching contacts with basic info.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `org_id` | string (UUID) | **Yes** | — | Organization ID |
| `query` | string | No | — | Search by name, email, or phone. Omit to list all contacts. |
| `contact_type` | `"customer"` \| `"vendor"` \| `"employee"` | No | All types | Filter by contact type |
| `limit` | integer (1-100) | No | 20 | Maximum results to return |
| `format` | `"summary"` \| `"detail"` | No | `"summary"` | Summary excludes PII (email, phone, address). Detail includes full contact info. |

### Example Request

```json
{
  "name": "crm_search_contacts",
  "arguments": {
    "org_id": "99b1e377-bdef-4f73-94dc-a6b0ae9b195a",
    "query": "Acme",
    "contact_type": "customer"
  }
}
```

### Example Response (summary)

```json
{
  "contacts": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "full_name": "Acme Supplies",
      "contact_type": "customer",
      "is_company": true
    }
  ],
  "total_returned": 1
}
```

### Example Response (detail)

```json
{
  "contacts": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "full_name": "Acme Supplies",
      "contact_type": "customer",
      "is_company": true,
      "email": "billing@acmesupplies.com",
      "phone": "(555) 123-4567",
      "address_line1": "100 Main Street",
      "city": "Austin",
      "state": "TX",
      "postal_code": "78701",
      "account_number": "ACME-001",
      "payment_terms": "Net 30",
      "notes": null,
      "tags": ["preferred"]
    }
  ],
  "total_returned": 1
}
```

---

## Annotations

Every tool in the SupaLedger MCP server includes [MCP tool annotations](https://spec.modelcontextprotocol.io/specification/2025-03-26/server/tools/#annotations) that help Claude understand tool behavior before calling them:

| Annotation | Value | Meaning |
|------------|-------|---------|
| `readOnlyHint` | `true` | The tool does not modify any data. All 7 tools are read-only. |
| `destructiveHint` | `false` | The tool cannot delete or permanently alter data. |
| `idempotentHint` | `true` | Calling the same tool with the same parameters always returns the same result (at a given point in time). Safe to retry. |
| `openWorldHint` | `false` | The tool only accesses data within your SupaLedger database. It does not make external API calls or access the internet. |

---

## Error Handling

All errors are returned as successful MCP responses with `isError: true`. Error messages are human-readable and include an `SL-*` error code for traceability.

### Error Format

```json
{
  "content": [
    {
      "type": "text",
      "text": "Error SL-AUTH-603: You don't have access to this organization."
    }
  ],
  "isError": true
}
```

### Common Error Codes

| Code | Meaning |
|------|---------|
| `SL-AUTH-600` | Authentication required. The OAuth token is missing or expired. Reconnect your account. |
| `SL-AUTH-603` | Organization access denied. You are not a member of the requested organization. |
| `SL-AUTH-605` | HIPAA organization. This organization is excluded from MCP access. |
| `SL-PLATFORM-004` | Database query failed. A transient error occurred. Retry the request. |
| `SL-RATE-001` | Rate limit exceeded. Wait a moment before making more requests. |

Errors never include stack traces, raw SQL, or internal implementation details.
