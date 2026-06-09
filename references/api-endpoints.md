# Fiken API v2 — Full Endpoint Reference

Complete curl examples for all Fiken API endpoints not covered in the core SKILL.md. All requests use the standard auth pattern:

```bash
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/{endpoint}" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json"
```

Rate limits: max 1 concurrent request, max 4/sec. Add `sleep 0.3` between batched calls.

---

## Products

```bash
# List products
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/products?page=0&pageSize=100" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {productId, name, unitPrice}'

# Create product (⚠️ REQUIRES CONFIRMATION)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/products" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Consulting hour", "unitPrice": 150000, "vatType": "HIGH", "incomeAccount": "3000"}'
```

## Sales

```bash
# List sales (with payment status)
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/sales?page=0&pageSize=100" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  | jq '.[] | {saleId, date, settled, settledDate, outstandingBalance}'

# Create sale draft (⚠️ REQUIRES CONFIRMATION)
# Uses the "draftRequest" schema (NOT invoiceishDraftRequest). Required: cash (bool), paid (bool), lines.
# Date field is "invoiceIssueDate" (not "date"); customer is "contactId" (not "customerId").
# Each line (draftLineRequest) requires: text, vatType, incomeAccount, net, gross — all in øre.
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/sales/drafts" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "cash": false,
    "paid": false,
    "invoiceIssueDate": "2026-01-15",
    "contactId": 12345,
    "lines": [
      {"text": "Consulting", "vatType": "HIGH", "incomeAccount": "3000", "net": 100000, "gross": 125000}
    ]
  }'
```

## Purchases

```bash
# List purchases (with payment status)
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/purchases?page=0&pageSize=100" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  | jq '.[] | {purchaseId, date, paid, paymentDate}'

# Create purchase draft (⚠️ REQUIRES CONFIRMATION)
# Same draftRequest schema as sales drafts. REQUIRED: cash, paid, lines.
# "contactId" here is the supplier. Lines REQUIRE: text, vatType, incomeAccount, net, gross.
# For purchases, "incomeAccount" holds the expense/cost account (e.g. 6300).
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/purchases/drafts" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "cash": false,
    "paid": false,
    "invoiceIssueDate": "2026-01-15",
    "contactId": 67890,
    "lines": [
      {"text": "Office supplies", "vatType": "HIGH", "incomeAccount": "6300", "net": 50000, "gross": 62500}
    ]
  }'
```

## Payments

```bash
# List payments for a sale
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/sales/{saleId}/payments" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {paymentId, date, amount}'

# Record payment on a sale (⚠️ REQUIRES CONFIRMATION)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/sales/{saleId}/payments" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-01-20", "amount": 125000, "account": "1920"}'

# Record payment on a purchase (⚠️ REQUIRES CONFIRMATION)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/purchases/{purchaseId}/payments" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-01-20", "amount": 50000, "account": "1920"}'
```

## Credit Notes

Full credit note = reverse entire invoice. Partial = reverse specific lines/amounts.

```bash
# List credit notes
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/creditNotes?page=0&pageSize=100" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  | jq '.[] | {creditNoteId, issueDate, net, settled: .sale.settled, outstanding: .sale.outstandingBalance}'

# Create full credit note (⚠️ REQUIRES CONFIRMATION)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/creditNotes/full" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"invoiceId": 12345, "issueDate": "2026-01-20", "creditNoteText": "Full refund"}'

# Create partial credit note (⚠️ REQUIRES CONFIRMATION)
# Lines use unitPrice (net øre per unit) + quantity (both REQUIRED) — NOT netPrice.
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/creditNotes/partial" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"invoiceId": 12345, "issueDate": "2026-01-20", "lines": [{"unitPrice": 50000, "quantity": 1, "vatType": "HIGH", "incomeAccount": "3000", "description": "Partial refund"}]}'
```

## Inbox (Document Upload)

```bash
# List inbox documents — response fields: documentId, name, filename, status (bool: used as documentation), createdAt
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/inbox?page=0&pageSize=100" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {documentId, name, filename, createdAt, status}'

# Upload document to inbox (⚠️ REQUIRES CONFIRMATION) — supports PDF, PNG, JPG
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/inbox" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -F "file=@/path/to/receipt.pdf" \
  -F "name=Receipt 2026-01" \
  -F "description=Office supplies receipt"
```

## Transactions

```bash
# List transactions
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/transactions?page=0&pageSize=100" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {transactionId, date, description}'

# Get specific transaction
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/transactions/{transactionId}" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '{transactionId, date, description, entries}'

# Delete transaction (⚠️ REQUIRES CONFIRMATION)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/transactions/{transactionId}/delete" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN"
```

## Projects

```bash
# List projects
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/projects?page=0&pageSize=100" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {projectId, name, startDate, endDate}'

# Create project (⚠️ REQUIRES CONFIRMATION)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/projects" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Client Website Redesign", "startDate": "2026-01-01", "endDate": "2026-06-30"}'
```

## Time Tracking

```bash
# List time entries — the result nests activity/project/timeUser as OBJECTS (no flat activityId)
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/timeEntries?page=0&pageSize=100" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  | jq '.[] | {timeEntryId, date, hours, activity: .activity.name, project: .project.name, invoiced}'

# Look up timeUserId (REQUIRED to create a time entry) and activityId
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/timeUsers" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {timeUserId, name}'

# Create time entry (⚠️ REQUIRES CONFIRMATION)
# REQUIRED: date, hours, activityId, timeUserId. "hours" is a decimal number (7.5), NOT minutes.
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/timeEntries" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-01-15", "hours": 7.5, "activityId": 1, "timeUserId": 1, "projectId": 1, "description": "Frontend development"}'

# List activities — rate field is "hourlyRate" (øre), not "rate"
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/activities" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {activityId, name, hourlyRate, billable}'

# Create invoice draft from time entries (⚠️ REQUIRES CONFIRMATION)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/timeEntries/createInvoiceDraft" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"timeEntryIds": [1, 2, 3], "customerId": 12345, "daysUntilDueDate": 14}'
```

## Offers (Tilbud)

```bash
# List offers
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/offers?page=0&pageSize=100" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {offerId, date, net}'

# Create offer draft (⚠️ REQUIRES CONFIRMATION)
# Offer / order-confirmation / invoice / credit-note drafts all use the invoiceishDraftRequest schema:
# REQUIRED: type, customerId, daysUntilDueDate. Use "issueDate" (not "date").
# Lines use unitPrice (net øre per unit) × quantity (+ incomeAccount) — NOT netPrice.
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/offers/drafts" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "offer",
    "customerId": 12345,
    "issueDate": "2026-01-15",
    "daysUntilDueDate": 30,
    "lines": [{"unitPrice": 200000, "quantity": 1, "vatType": "HIGH", "incomeAccount": "3000", "description": "Website development"}]
  }'

# Finalize draft into offer (⚠️ REQUIRES CONFIRMATION)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/offers/drafts/{draftId}/createOffer" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN"
```

## Order Confirmations

```bash
# List order confirmations
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/orderConfirmations?page=0&pageSize=100" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {confirmationId, date, net}'

# Create order confirmation draft (⚠️ REQUIRES CONFIRMATION)
# invoiceishDraftRequest: REQUIRED type ("order_confirmation"), customerId, daysUntilDueDate.
# Date field is "issueDate"; lines use unitPrice (net øre) + quantity (NOT netPrice).
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/orderConfirmations/drafts" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "order_confirmation",
    "customerId": 12345,
    "issueDate": "2026-01-15",
    "daysUntilDueDate": 14,
    "lines": [{"unitPrice": 200000, "quantity": 1, "vatType": "HIGH", "incomeAccount": "3000", "description": "Confirmed order"}]
  }'

# Convert to invoice draft (⚠️ REQUIRES CONFIRMATION)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/orderConfirmations/{confirmationId}/createInvoiceDraft" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN"
```

## Attachments

Same pattern for all resources — swap the resource path:

```bash
# List attachments on an invoice
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/invoices/{invoiceId}/attachments" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {identifier, downloadUrl}'

# Upload attachment (⚠️ REQUIRES CONFIRMATION)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/invoices/{invoiceId}/attachments" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -F "file=@/path/to/document.pdf"

# Supported resource paths for attachments:
#   invoices/{invoiceId}/attachments
#   sales/{saleId}/attachments
#   purchases/{purchaseId}/attachments
#   journalEntries/{journalEntryId}/attachments
#   contacts/{contactId}/attachments
#   invoices/drafts/{draftId}/attachments
#   sales/drafts/{draftId}/attachments
#   purchases/drafts/{draftId}/attachments
```

## Draft Management & Other Operations

```bash
# Finalize invoice draft (⚠️ REQUIRES CONFIRMATION)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/invoices/drafts/{draftId}/createInvoice" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN"

# Send invoice (⚠️ REQUIRES CONFIRMATION)
# REQUIRED: invoiceId, method (an ARRAY), includeDocumentAttachments (bool).
# Valid methods: email, ehf, efaktura, sms, letter, auto  (there is NO "vipps").
#   Several methods = priority order; "auto" picks per the customer's registered details.
# Recipient email field is "recipientEmail" (NOT "emailAddress"); "recipientName" optional.
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/invoices/send" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "invoiceId": 12345,
    "method": ["email"],
    "includeDocumentAttachments": true,
    "recipientEmail": "customer@example.no"
  }'

# Delete a draft (⚠️ REQUIRES CONFIRMATION)
curl -s -X DELETE "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/invoices/drafts/{draftId}" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN"

# Product sales report — POST with a REQUIRED {from,to} date range (NOT a GET).
# Response items nest product + sold: {"product": {...}, "sold": {...}}.
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/products/salesReport" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"from": "2026-01-01", "to": "2026-12-31"}' \
  | jq '.[] | {product: .product.name, sold: .sold}'

# Get invoice counter — response is {"value": <n>} (the counter's current base number)
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/invoices/counter" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.value'

# Customer groups
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/groups" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {groupId, name}'

# Current user info
curl -s "https://api.fiken.no/api/v2/user" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '{name, email}'
```
