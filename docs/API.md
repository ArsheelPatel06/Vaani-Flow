# API quick reference

All request and response bodies use JSON. FastAPI validates incoming request schemas. See `/docs` for the generated OpenAPI reference.

## Prepare an order

`POST /api/orders/draft`

```json
{
  "customer_id": "CUST001",
  "product_id": "RICE25",
  "quantity": 2,
  "payment_mode": "credit",
  "idempotency_key": "demo-order-0001"
}
```

This creates a pending order only after checking product availability and (for credit) remaining customer credit. It does not deduct stock.

## Confirm an order

`POST /api/orders/{order_id}/confirm`

No request body is required. The backend rechecks stock and credit inside a transaction, then updates stock, order status, and credit balance as applicable. Repeating confirmation is safe and returns `already_confirmed`.

## Record a payment

`POST /api/payments`

```json
{
  "customer_id": "CUST001",
  "amount": 250,
  "method": "cash",
  "note": "Sample payment"
}
```

This records a bookkeeping entry and reduces outstanding balance up to zero. It does not verify an external payment transaction.
