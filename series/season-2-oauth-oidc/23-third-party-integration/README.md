---
chapter: 23
season: 2
title: "Third-party Application এবং Delegated Authorization"
status: planned
---

# Third-party Application এবং Delegated Authorization

> **অবস্থা:** পরিকল্পনা (Brief প্রস্তুত, পূর্ণাঙ্গ অধ্যায় লেখা হয়নি)

## অধ্যায়ের কাজ

Google sign-in-এ KenaKata অন্য provider-এর মাধ্যমে user identity যাচাই করে। এবার উল্টো দিকের requirement: একটি Organization চায় external inventory বা reporting application যেন KenaKata-র কিছু resource ব্যবহার করতে পারে। OAuth এখানে delegated authorization-এর framework। এই অধ্যায় Google OIDC login ও KenaKata OAuth integration-এর পার্থক্য এবং permission boundary পরিষ্কার করবে।

## গল্পের শুরু

রাফির ব্যবসায় inventory ও accounting-এর কাজ আলাদা application-এ হয়। নীরা চায় inventory application KenaKata-র stock এবং order summary পড়তে পারুক। আরিফ প্রথমে application-টিকে রাফির username/password দিতে বলে। নীরা প্রশ্ন করে: ওই application-কে কি refund, staff management বা অন্য Organization-এর data-ও দেখতে হবে?

## আলোচ্য বিষয়

- Resource owner, client, authorization server ও resource server
- Organization owner/admin-এর consent ও client authorization
- OAuth client registration এবং client type-এর সীমা
- Scope কী বোঝায় এবং scope কেন business authorization-এর বিকল্প নয়
- Access token-এর audience, expiry ও resource server validation
- Organization ও Branch boundary-র সঙ্গে delegated permission-এর সম্পর্ক
- Least privilege, consent review, client disconnect ও token revocation
- OAuth access token-কে user login proof হিসেবে ব্যবহার না করা
- External client compromise হলে blast radius ও audit trail
- Google sign-in (OIDC) বনাম KenaKata-তে third-party access (OAuth)

## অধ্যায় শেষে পাঠক পারবে

- OAuth delegated access-এর actor ও trust boundary ব্যাখ্যা করতে
- Scope, Organization permission ও resource authorization আলাদা করতে
- Third-party client-কে minimum access দেওয়ার design question তৈরি করতে
- Client disconnect ও token revoke-এর প্রয়োজন বুঝতে

## এই অধ্যায়ে থাকবে না

- Provider-specific developer console setup
- Full OAuth server implementation
- OAuth-এর Authorization Code, state, redirect URI ও PKCE protocol detail-এর পুনরাবৃত্তি

## ধারাবাহিকতা

আগে: [অধ্যায় ২২: Google Login এবং Token Validation](../22-google-login/README.md)

পরে: [অধ্যায় ২৪: MFA এবং Step-up Authentication](../../season-3-production-security/23-mfa-step-up/README.md)
