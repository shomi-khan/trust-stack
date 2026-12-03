---
chapter: 23
season: 2
title: "Third-party Application এবং Delegated Authorization"
status: planned
---

# Third-party Application এবং Delegated Authorization

> **অবস্থা:** পরিকল্পনা (Brief প্রস্তুত, পূর্ণাঙ্গ অধ্যায় লেখা হয়নি)

## অধ্যায়ের কাজ

Google sign-in-এ KenaKata অন্য provider-এর মাধ্যমে user identity যাচাই করে। এবার উল্টো দিকের requirement: একটি Organization চায় external inventory বা reporting application যেন KenaKata-র কিছু resource ব্যবহার করতে পারে।

OAuth এখানে delegated authorization-এর framework। তবে OAuth scope একা Organization-এর business permission নির্ধারণ করে না। OAuth grant, Organization consent policy, active Membership, resource ownership এবং action-level authorization একসঙ্গে কাজ করবে।

## গল্পের শুরু

রাফির ব্যবসায় inventory ও accounting-এর কাজ আলাদা application-এ হয়। নীরা চায় inventory application KenaKata-র stock এবং order summary পড়তে পারুক। আরিফ প্রথমে application-টিকে রাফির username/password দিতে বলে। নীরা প্রশ্ন করে: ওই application-কে কি refund, staff management বা অন্য Organization-এর data-ও দেখতে হবে? আর যে কর্মী integration connect করছে, তার কি Organization-এর পক্ষ থেকে এই অনুমতি দেওয়ার ক্ষমতা আছে?

## মূল ধারণা

- **Resource Owner:** যে ব্যক্তি বা business resource-এর ওপর control রাখে এবং access grant করার ক্ষমতা রাখে। KenaKata-র ক্ষেত্রে Organization-এর data access grant করার authority business policy অনুযায়ী Owner/Admin-এর মতো authorized actor-এর হাতে থাকতে পারে। এটি KenaKata-র product policy; OAuth নিজে Organization role model নির্ধারণ করে না।
- **Client:** external application, যে resource access করতে চায়।
- **Authorization Server:** KenaKata, যে authorization grant ও access token issue করে।
- **Resource Server:** KenaKata API/service, যে protected resource দেয় এবং token ও permission যাচাই করে।
- **Scope:** client কোন category-র access চাইছে তার সীমিত ভাষা। Scope নিজে কোনো নির্দিষ্ট record-এর ownership বা বর্তমান user permission প্রমাণ করে না।

## আলোচ্য বিষয়

- Resource owner, client, authorization server ও resource server-এর দায়িত্ব
- Organization owner/admin-এর consent এবং KenaKata-র client authorization policy
- OAuth client registration, redirect URI এবং public/confidential client-এর পার্থক্য
- Scope কী বোঝায় এবং scope কেন business authorization-এর বিকল্প নয়
- Access token-এর audience, expiry এবং resource server validation
- Token grant-কে Organization, Branch ও resource boundary-র সঙ্গে bind করার product design
- Resource server-এ প্রতিটি request-এ tenant ownership, active Membership/delegation এবং action permission যাচাই
- Least privilege, consent review, client disconnect ও token revocation
- Access token revoke করলে ইতোমধ্যে issue করা token সঙ্গে সঙ্গে অকার্যকর হবে কি না, তার নির্ভরতা token design ও revocation strategy-র ওপর
- OAuth access token-কে user login proof হিসেবে ব্যবহার না করা
- External client compromise হলে blast radius, audit trail ও incident response
- Google sign-in (OIDC) বনাম KenaKata-তে third-party access (OAuth)

## Conceptual flow

নিচের flow Organization-এর পক্ষে অনুমোদিত actor-এর consent এবং পরে API-side authorization আলাদা করে দেখায়। Consent grant মানেই প্রতিটি resource request auto-allow নয়।

~~~mermaid
sequenceDiagram
    participant A as Organization Admin
    participant B as Admin Browser
    participant C as External Client
    participant AS as KenaKata Authorization Server
    participant RS as KenaKata Resource API
    A->>C: Choose Connect KenaKata
    C-->>B: Redirect to authorization endpoint
    B->>AS: Authorization request (client, redirect, scope)
    AS->>AS: Authenticate actor and check Organization authority
    AS-->>B: Show requested access and Organization context
    A->>B: Approve or deny
    B->>AS: Submit consent decision
    AS-->>B: Redirect with authorization response
    B->>C: Client callback with authorization code
    C->>AS: Exchange authorization code (PKCE)
    AS-->>C: Access token
    C->>RS: API request with access token
    RS->>RS: Validate token, audience, expiry and grant
    RS->>RS: Check Organization, Branch, resource and action
    RS-->>C: Allow only the authorized operation
~~~

**গুরুত্বপূর্ণ:** diagram-টি conceptual। Authorization Server-কে শুধু logged-in user আছে কি না তা নয়, সেই actor ওই Organization-এর পক্ষে integration approve করতে পারে কি না, সেটিও যাচাই করতে হবে। Resource API-কে token validation-এর পরেও resource-level authorization করতে হবে। Scope broad হলেও অন্য Organization-এর resource access দেওয়া যাবে না। Deny, expired grant, revoked membership এবং revoked client-এর failure path-ও পূর্ণ অধ্যায়ে ব্যাখ্যা করতে হবে।

## অধ্যায় শেষে পাঠক পারবে

- OAuth delegated access-এর actor ও trust boundary ব্যাখ্যা করতে
- Scope, Organization permission ও resource authorization আলাদা করতে
- Organization-এর পক্ষে কে consent দিতে পারে, তা product policy হিসেবে নির্ধারণ করতে
- Third-party client-কে minimum access দেওয়ার design question তৈরি করতে
- Client disconnect, grant revoke ও access token expiry-এর পার্থক্য বুঝতে

## এই অধ্যায়ে থাকবে না

- Provider-specific developer console setup
- Full OAuth server implementation
- OAuth-এর Authorization Code, state, redirect URI ও PKCE protocol detail-এর পুনরাবৃত্তি
- Google sign-in বা OIDC-এর বিস্তারিত; অধ্যায় ২২

## Security invariants

1. External client-এর token অন্য Organization-এর resource access দিতে পারবে না।
2. OAuth scope business-level resource ownership বা action authorization bypass করতে পারবে না।
3. Integration approve করার ক্ষমতা Organization-এর explicit policy দিয়ে নির্ধারিত হবে; যে কেউ login করলেই consent দিতে পারবে না।

## ধারাবাহিকতা

আগে: [অধ্যায় ২২: Google Login এবং Token Validation](../22-google-login/README.md)

পরে: [অধ্যায় ২৪: MFA এবং Step-up Authentication](../../season-3-production-security/23-mfa-step-up/README.md)

## প্রাসঙ্গিক reference

- [RFC 6749: OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749.html)
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707.html)
