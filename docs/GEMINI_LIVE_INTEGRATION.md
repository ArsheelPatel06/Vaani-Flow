# Gemini integration plan (not enabled in this MVP)

The current application is runnable without a Google API key. Its optional voice input is browser speech recognition and must not be described as Gemini Live API.

## Proposed request flow

1. Capture speech with an explicit microphone permission and clear recording indicator.
2. Send audio or recognised text to a server-side Gemini integration.
3. Ask the model to return a constrained structured intent, for example:

```json
{
  "intent": "create_order",
  "customer_name": "Ramesh",
  "product_name": "Rice bag",
  "quantity": 2,
  "payment_mode": "credit"
}
```

4. Validate the model output with a strict schema. Treat all model output as untrusted input.
5. Resolve customer/product names against the shop's own records. Ask the shopkeeper to correct missing or ambiguous fields.
6. Call the existing order-draft endpoint. The backend remains responsible for stock and credit validation.
7. Read back the final order summary and require an explicit human confirmation before saving.

## Security and reliability requirements

- Keep `GOOGLE_API_KEY` server-side in a secret manager or environment variable; never expose it to browser JavaScript or commit it.
- Do not let the model directly execute SQL or update balances/stock.
- Validate quantities, product/customer IDs, payment mode, and all model-generated fields server-side.
- Do not claim an order is saved until the confirmation endpoint succeeds.
- Provide a manual form fallback for noisy audio, accents, unsupported languages, and network failures.
- Request microphone permission only after a user action; show recording state and stop controls.
- Define consent, retention, and deletion rules before storing audio or transcripts.

## Suggested hackathon extension

Implement a dedicated `/api/voice/interpret` endpoint using the currently supported Gemini SDK/model selected by the team, and unit-test the structured response parser independently. Keep the existing `/api/orders/draft` and `/api/orders/{id}/confirm` flow as the only path that changes business records.
