# Season 3: Production Security

এই season-এ KenaKata-র security decision-গুলোকে sensitive business operation, backend service boundary এবং সম্পূর্ণ architecture-এর মধ্যে দেখা হবে।

## এই season-এ কী শিখবে

- Sensitive operation-এর জন্য MFA ও step-up authentication
- Human identity এবং machine identity-র পার্থক্য
- Service-to-service authentication ও authorization
- Tenant, branch, client এবং service boundary একসঙ্গে বিবেচনা
- End-to-end security architecture ও residual risk

## গল্পের progression

KenaKata-তে refund, billing, staff access এবং integration-এর মতো sensitive কাজ আছে। শুধু valid session থাকলেই সব কাজ করা উচিত নয়। পরে backend একাধিক service-এ ভাগ হয়; internal request-ও caller identity ও permission ছাড়া trusted নয়। শেষে সব decision এক architecture-এ review করা হয়।

## অধ্যায়

| # | অধ্যায় | অগ্রগতি |
| --- | --- | --- |
| 24 | [MFA এবং Step-up Authentication](23-mfa-step-up/README.md) | Planned |
| 25 | [Machine-to-Machine Authentication](24-machine-to-machine/README.md) | Planned |
| 26 | [Capstone: পুরো KenaKata Security Architecture](26-capstone/README.md) | Planned |

Final conceptual architecture: [product/architecture.md](../../product/architecture.md)।
