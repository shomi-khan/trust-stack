# Product timeline

এই timeline বলে KenaKata-তে কোন capability কখন এসেছে। Chapter order শেখানোর order; product history এই timeline অনুসরণ করবে। Future feature-কে current capability হিসেবে ব্যবহার কোরো না।

## Product evolution

~~~text
Single-store web application
        ↓
Email + Password
        ↓
Server Session + Browser Cookie
        ↓
Browser Security Incidents
        ↓
Staff Mobile Application
        ↓
Access Token + Refresh Token
        ↓
Browser SPA
        ↓
Multi-tenant Organizations
        ↓
Branches + Membership + Authorization
        ↓
Google Sign-in
        ↓
Third-party Application Integration
        ↓
MFA + Step-up Authentication
        ↓
Service Separation + Machine Identity
        ↓
Production Security Architecture
~~~

## Stage 1: Single-store application

রাফির একটি পোশাকের দোকানের জন্য server-rendered web application। Product, customer record এবং sale/order-এর basic record আছে। Login নেই। KenaKata তখন SaaS platform নয়।

## Stage 2: Email and password

রাফি ও তার কর্মীরা sign in করতে পারে। Password storage ও verification-এর প্রশ্ন আসে। তখনো একটি business এবং একটি application।

## Stage 3: Session and cookie

Server authenticated session রাখে। Browser cookie দিয়ে session reference পাঠায়।

## Stage 4: Browser security incidents

Cookie/session ব্যবহারের পর session hijacking, fixation, CSRF, CORS এবং XSS-এর concern সামনে আসে। Application তখনো single-store system। Generic browser/API example-কে future SPA architecture বলে দেখিও না।

## Stage 5–6: Mobile and tokens

Staff mobile client আসে। এটি customer shopping app নয়। Mobile API access-এর জন্য access token এবং নতুন access token পাওয়ার জন্য refresh token ব্যবহার করে। JWT access token-এর সম্ভাব্য format। এই first-party lifecycle-কে OAuth flow বলা যাবে না।

## Stage 7: Browser SPA

Server-rendered web application-এর পাশাপাশি browser SPA আসে। SPA backend API-তে call করে; cross-origin request ও token storage-এর প্রশ্ন দেখা দেয়। Mobile refresh-token lifecycle আগে থেকেই আছে।

## Stage 8–9: Multi-tenant SaaS, branches and authorization

KenaKata অন্য retail business-কে customer হিসেবে নেয়। প্রতিটি business একটি Organization। রাফির দোকানও একটি Organization হয়। Organization-এর একাধিক Branch হতে পারে। Employee-দের Membership, role ও BranchAccess দেওয়া হয়। Protected operation-এ tenant ownership, branch scope এবং action permission যাচাই করতে হয়।

## Stage 10: Google sign-in

Google identity provider; KenaKata relying party। ExternalIdentity mapping যুক্ত হয়। এটি third-party resource integration নয়।

## Stage 11: Third-party application integration

Organization external application connect করতে পারে। External application OAuth client; KenaKata protected resource-এর authorization server। এটি Google sign-in-এর উল্টো direction।

## Stage 12: MFA and step-up

Sensitive operation-এ existing session বা access token যথেষ্ট assurance দেয় না। Re-authentication বা MFA step-up প্রয়োজন হয়। Sensitive action-এর তালিকা [product.md](product.md)-এ।

## Stage 13–14: Service separation and production architecture

Backend User, Commerce, Billing ও Notification service-এ ভাগ হয়। API gateway request route করে। Service-to-service request human session বা refresh token দিয়ে authenticate হয় না; ServiceIdentity লাগে। Final picture [architecture.md](architecture.md)-এ।

## Chapter assumptions

| Chapter | Product state |
| --- | --- |
| 1–2 | একটি দোকান; login নেই; Organization/Branch নেই |
| 3 | Email/password যোগ হয়েছে |
| 4 | Server session ও browser cookie আছে |
| 5–8 | Browser session আছে; browser security incident ও control |
| 9–10 | Staff mobile app-এ access token ও refresh token দুটোই ব্যবহৃত হয়; access token/JWT-এর ভিত্তি শেখা হয় |
| 11 | SPA আছে; mobile refresh token আগে থেকেই ব্যবহৃত হচ্ছে, তবে এর lifecycle এখনো বিস্তারিত শেখানো হয়নি |
| 12–15 | Expiry/replay থেকে শুরু করে refresh token, rotation, logout ও revocation-এর lifecycle বিস্তারিত শেখা হয় |
| 16 | Multi-tenant Organization, Branch, Membership, role ও resource scope |
| 17–21 | OAuth/OIDC শেখা; Google sign-in ও external integration এখনো live নয় |
| 22 | Google sign-in চালু |
| 23 | Third-party application integration চালু |
| 24 | MFA ও step-up চালু |
| 25 | Service separation ও machine identity |
| 26 | Final architecture ও cross-cutting security review |

Chapter ordering ও product history-র conflict হলে timeline update করার আগে যাচাই করো। শুধু chapter order ঠিক রাখতে product history পাল্টাবে না।
