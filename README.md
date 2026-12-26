# BuildReceipt Receipt Calculator API — OpenAPI definition

Machine-readable OpenAPI 3.0 definition (`openapi.yaml`) for the free
[BuildReceipt receipt calculator API](https://buildreceipt.com/api-docs).

The API computes the arithmetic behind a receipt — line items, discount,
tax applied after discount, total, change, and balance due — with half-up
rounding to cents at each step. No API key, no account, nothing stored.

```bash
curl -X POST https://buildreceipt.com/api/receipt-calc \
  -H "Content-Type: application/json" \
  -d '{"items":[{"name":"Coffee","qty":2,"unitPrice":4.50},
                {"name":"Bagel","qty":1,"unitPrice":3.00}],
       "discountPercent":10,"taxRatePercent":8.25,
       "amountPaid":20,"currency":"USD"}'
# total 11.69, change 8.31, balanceDue 0
```

Disclosure: this API is made by Jimmy, the same team behind
[BuildReceipt](https://buildreceipt.com). If you would rather make a
printable receipt in the browser — free, no sign-up, no watermark,
processed locally — use the
[blank receipt template](https://buildreceipt.com/blank-receipt-template).
For an honest comparison of receipt generators, see
[best receipt generator](https://buildreceipt.com/best-receipt-generator),
and for the rounding rules behind this API see
[receipt math errors](https://buildreceipt.com/receipt-math-errors).
