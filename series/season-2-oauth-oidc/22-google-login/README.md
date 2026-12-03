---
chapter: 22
season: 2
title: "Google Login এবং Token Validation"
status: planned
---

# Google Login এবং Token Validation

> **অবস্থা:** পরিকল্পনা (Brief প্রস্তুত, পূর্ণাঙ্গ অধ্যায় লেখা হয়নি)

## অধ্যায়ের কাজ

OIDC-এর ধারণাকে KenaKata-র Google sign-in feature-এ প্রয়োগ করা। Browser callback থেকে পাওয়া তথ্য দিয়ে account তৈরি বা login করার আগে কী validate করতে হবে, এবং external identity-কে local user-এর সঙ্গে কীভাবে নিরাপদে যুক্ত করতে হয়, তা বোঝানো হবে।

এই অধ্যায়ে দুটি আলাদা সিদ্ধান্ত স্পষ্ট রাখতে হবে:

1. **Authentication:** Google-এর ID Token কি সত্যিই এই KenaKata client-এর জন্য, এবং কোন Google account-কে identify করছে?
2. **Authorization:** সেই local User কি KenaKata-র কোনো Organization-এর active Membership রাখে এবং চাওয়া কাজটি করার permission আছে?

Google sign-in সফল হওয়া মানেই user কোনো Organization-এর member, Owner বা Admin হয়ে যায় না।

## গল্পের শুরু

রাফি ও তার কর্মীরা Google দিয়ে sign-in করতে চায়। আরিফ callback-এ পাওয়া email-কে user identity ধরে নেয়। নীরা জিজ্ঞেস করে: issuer বা audience না মিললে, token মেয়াদোত্তীর্ণ হলে, email বদলে গেলে, অথবা একই email আগে থেকে অন্য local account-এ যুক্ত থাকলে কী হবে?

## মূল ধারণা

- **OpenID Provider (OP):** Google, যে user authentication করে এবং OIDC response দেয়।
- **Relying Party (RP):** KenaKata, যে Google-এর authentication result গ্রহণ করে।
- **ID Token:** OIDC-এর signed token, যা authentication event ও user identifier সম্পর্কে RP-কে claim দেয়। এটি KenaKata API-র সাধারণ access token নয়।
- **Subject (sub):** Provider-এর অধীনে user-এর stable identifier। Email পরিবর্তিত হতে পারে; Google-এর নির্দেশনা অনুযায়ী account key হিসেবে sub ব্যবহার করতে হবে।
- **ExternalIdentity:** KenaKata-র local User এবং provider-এর (issuer, subject) identity-র mapping।

## আলোচ্য বিষয়

- OIDC provider হিসেবে Google এবং relying party হিসেবে KenaKata
- Authorization Code Flow ও PKCE-র সঙ্গে Google sign-in-এর সম্পর্ক
- ID Token validation: trusted issuer, signature/JWKS, audience, expiry এবং request-এ পাঠানো হলে nonce
- একাধিক audience থাকলে azp claim-এর প্রাসঙ্গিকতা
- sub বনাম email; email_verified claim কী বোঝায় এবং কী নিশ্চয়তা দেয় না
- External identity-কে local account-এর সঙ্গে link করার নিরাপদ নীতি
- একই email পাওয়া গেলেই account auto-merge না করার কারণ
- Existing local account-এর linking-এ re-authentication বা explicit confirmation-এর প্রয়োজন
- Login callback-এর error handling, local session creation এবং audit event
- Google ID Token বনাম Google Access Token: কোনটি কোন উদ্দেশ্যে
- Google-এর token-কে KenaKata API-তে স্বয়ংক্রিয়ভাবে গ্রহণ না করা
- Authentication-এর পর active Membership ও action permission আলাদাভাবে যাচাই
- এই chapter-এ Google sign-in feature চালু হয়

## Conceptual flow

এই flow-তে Google authentication করে; KenaKata token validate করে নিজের local User resolve করে। তারপরও Organization access আলাদা authorization decision।

~~~mermaid
sequenceDiagram
    participant U as Staff Browser
    participant K as KenaKata
    participant G as Google
    U->>K: Sign in with Google
    K-->>U: Redirect to Google authorization endpoint
    U->>G: OIDC Authorization Request
    G->>U: Authenticate and consent if needed
    G-->>U: Redirect with authorization response
    U->>K: Callback with authorization response
    K->>G: Exchange authorization code for tokens
    G-->>K: ID Token
    K->>K: Validate signature, iss, aud, exp, nonce
    K->>K: Resolve local User using (iss, sub)
    K->>K: Create local session
    U->>K: Request protected Organization resource
    K->>K: Check active Membership, tenant scope, action
    K-->>U: Allow or deny
~~~

**গুরুত্বপূর্ণ:** diagram-টি conceptual sequence। বাস্তবে authorization code exchange server-side হয় যখন KenaKata confidential web client হিসেবে কাজ করে। Client type অনুযায়ী flow ও credential handling বদলাতে পারে। Token validation ব্যর্থ হলে local session তৈরি করা যাবে না। User resolve হলেও active Membership বা permission না থাকলে protected business operation deny হবে।

## অধ্যায় শেষে পাঠক পারবে

- Google sign-in-এ OIDC-এর অংশগুলো চিহ্নিত করতে
- ID Token-এর গুরুত্বপূর্ণ validation check ব্যাখ্যা করতে
- Email আর stable external subject-এর পার্থক্য বুঝতে
- Account linking ও Organization membership আলাদা রাখতে
- Authentication success থেকে authorization success অনুমান না করতে

## Security invariants

1. ID Token validation ব্যর্থ হলে KenaKata session তৈরি হবে না।
2. External identity mapping local User-কে identify করে; Organization Membership তৈরি বা grant করে না।
3. Email একা local account-এর stable key নয়।

## এই অধ্যায়ে থাকবে না

- OAuth client হিসেবে অন্য application-কে KenaKata access দেওয়া; অধ্যায় ২৩
- Google-এর সব API scope
- Framework-specific setup tutorial
- Google account-এর email/domain-কে Organization membership-এর প্রমাণ হিসেবে ব্যবহার

## ধারাবাহিকতা

আগে: [অধ্যায় ২১: OIDC](../21-oidc/README.md)

পরে: [অধ্যায় ২৩: Third-party Application এবং Delegated Authorization](../23-third-party-integration/README.md)

## প্রাসঙ্গিক reference

- [OpenID Connect Core 1.0: ID Token Validation](https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation)
- [Google: OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect)
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700.html)
