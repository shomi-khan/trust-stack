# Content roadmap

এই roadmap Trust Stack-কে coherent, narrative-first security learning series-এ রূপান্তরের কাজ ভাগ করে। এটি implementation status-এর source of truth নয়; প্রতিটি change merge হলে status update করতে হবে।

## Product premise

KenaKata একটি multi-tenant retail operations SaaS। রাফির একটি পোশাকের দোকান দিয়ে শুরু; পরে branch, employee, inventory, sales, refund, multiple Organization এবং external integration যুক্ত হয়। আরিফ engineer, নীরা product/business requirement আনে, রাফি প্রথম customer।

Canonical truth:
- [Product](../product/product.md)
- [Characters](../product/characters.md)
- [Domain model](../product/domain-model.md)
- [Timeline](../product/timeline.md)
- [Architecture](../product/architecture.md)

## Chapter mapping

| Chapter | Security concept | KenaKata story anchor | Product context |
| --- | --- | --- | --- |
| 1 | Why authentication | দোকানের private sales page | Single store, no login |
| 2 | Authentication vs authorization | Owner-only operation | Single store; explain distinction before Organization |
| 3 | Password security | Employee credential/database exposure | Email/password |
| 4 | Session and cookie | Staff browser stays signed in | Server session |
| 5 | Session hijacking/fixation | Stolen or fixed staff session | Browser session |
| 6 | CSRF | Authenticated browser triggers unwanted action | Cookie session |
| 7 | CORS | Browser SPA/API origin boundary as generic concept | Generic browser/API scenario; SPA not live yet |
| 8 | XSS/HttpOnly | Malicious script in staff-facing page | Browser session |
| 9 | Tokens | Mobile client needs API access | Staff mobile arrives |
| 10 | JWT | Access token format and validation | Mobile access token |
| 11 | SPA token storage | Browser SPA calls API | SPA arrives |
| 12 | Expiry/replay | Stolen access token window | Token lifecycle |
| 13 | Refresh token | Mobile needs renewed access | First-party mobile token |
| 14 | Rotation/reuse detection | Reuse of a rotated refresh token | Refresh lifecycle |
| 15 | Logout/revocation/recovery | Lost device or staff departure | Token/session revocation |
| 16 | IDOR/BOLA and authorization | Cross-organization or cross-branch data access | Organization, Branch, Membership |
| 17 | OAuth purpose and actors | Inventory/reporting app wants access | Delegation requirement, not live integration |
| 18 | Authorization Code and state | Link consent response to initiated request | OAuth concept |
| 19 | Redirect URI and code theft | Callback URL validation | OAuth concept |
| 20 | PKCE | Public mobile/browser client | OAuth concept |
| 21 | OIDC | Distinguish identity from API authorization | OIDC concept |
| 22 | Google sign-in | Staff wants Google sign-in | Google feature launches |
| 23 | Third-party integration | Organization connects inventory/reporting app | OAuth client and delegated access |
| 24 | MFA/step-up | Refund or role change needs stronger assurance | Sensitive operation |
| 25 | Machine identity | Commerce service calls Billing | Service separation |
| 26 | Architecture capstone | Review the whole KenaKata system | Final architecture |

## Narrative progression

1. **A single store:** Start with a simple web application. Do not introduce Organization, Branch, OAuth or microservices early.
2. **Identity before permissions:** Establish password and session, then browser threats.
3. **New clients, new credential boundaries:** Mobile and SPA introduce token-specific questions.
4. **Business becomes a platform:** Multiple Organization and Branch make resource ownership and authorization central.
5. **Two different external identity directions:** Google sign-in (OIDC) is not third-party access to KenaKata (OAuth).
6. **Higher assurance and service boundaries:** Sensitive user actions need step-up; backend service calls need machine identity.
7. **Synthesis:** Capstone connects the mechanisms and residual risks without pretending one architecture fits every product.

## Migration priorities

### P0: Canonical model and navigation
- [x] Define multi-tenant retail operations SaaS premise.
- [x] Define Organization, Branch, Membership, BranchAccess and resource ownership.
- [x] Align final architecture and product timeline.
- [x] Align root README, season indexes and contribution guide.

### P1: Teaching system
- [x] Add reusable chapter template.
- [x] Add content roadmap and chapter-to-business mapping.
- [x] Require narrative opening, learning outcomes, mental model, mechanism, threat/failure, trade-off, invariant and recap.
- [ ] Apply template to each chapter during content rewrite.

### P2: Existing chapter migration
- [ ] Review chapters 1–2 for single-store story and clear Authentication/Authorization distinction.
- [ ] Review chapter 3 for password incident, online/offline attack explanation and first-use terminology.
- [ ] Review chapters 4–8 for browser session continuity, diagrams and explained browser boundaries.
- [ ] Review chapters 9–15 for mobile-first token lifecycle and correct SPA chronology.
- [ ] Rewrite chapter 16 around tenant and branch resource ownership, not only guessed identifiers.
- [ ] Expand OAuth/OIDC briefs 17–23 with a consistent external-integration narrative.
- [x] Expand and review MFA, machine identity and capstone briefs 24–26.

### P3: Editorial and technical review
- [ ] Check every Mermaid diagram for actor, direction, decision labels and failure paths.
- [ ] Explain terminology before use; glossary supplements rather than replaces first explanation.
- [ ] Contextualize OWASP/NIST/RFC references and verify protocol claims against authoritative sources.
- [ ] Remove language-specific runnable implementation and hands-on practice.
- [ ] Verify internal links, chapter numbering, status labels and timeline consistency.

## Review order

Work chapter-by-chapter in numeric order. A chapter is not complete merely because the story names have changed. Check technical claims, threat model, diagram semantics, readability, references and cross-chapter continuity before marking it ready.

## Out of scope

- Hands-on labs, exercises that require running tools, attack simulation environments.
- Framework-specific implementation and deployment walkthroughs.
- Full production database schema, pricing, tax or inventory business rules.
- Vendor-specific infrastructure blueprints.
