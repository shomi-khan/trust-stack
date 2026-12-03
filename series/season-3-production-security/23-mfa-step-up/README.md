---
chapter: 24
season: 3
title: "MFA এবং Step-up Authentication"
status: planned
---

# MFA এবং Step-up Authentication

> **অবস্থা:** পরিকল্পনা (Brief প্রস্তুত, পূর্ণাঙ্গ অধ্যায় লেখা হয়নি)

## অধ্যায়ের কাজ

একবার login হওয়া মানেই প্রতিটি sensitive কাজের জন্য একই authentication assurance যথেষ্ট নয়। Multi-Factor Authentication (MFA) এবং step-up authentication-এর উদ্দেশ্য, সীমা ও user experience-এর trade-off ব্যাখ্যা করা হবে।

এখানে দুটি বিষয় আলাদা রাখতে হবে:

- **MFA:** একটি authentication event-এ একাধিক স্বতন্ত্র factor ব্যবহার।
- **Step-up authentication:** বর্তমান session-এর assurance কোনো sensitive action-এর জন্য যথেষ্ট না হলে, কাজটির আগে আরও শক্তিশালী বা সাম্প্রতিক authentication চাওয়া।

Step-up-এ MFA ব্যবহার হতে পারে, কিন্তু প্রতিটি re-authentication-ই MFA নয়। একই password দুইবার দেওয়া দুইটি factor নয়।

## গল্পের শুরু

এক কর্মীর session চুরি হয়েছে। আক্রমণকারী সাধারণ order দেখতে পারে, কিন্তু refund, billing বা staff role পরিবর্তনও করতে পারবে কি? নীরা চায় sensitive action-এর আগে অতিরিক্ত proof, তবে এমনভাবে নয় যে কর্মীরা নিয়ম পাশ কাটাতে বাধ্য হয়। আরিফকে ঠিক করতে হবে কোন action-এ কোন level-এর assurance প্রয়োজন এবং recovery path যেন দুর্বলতম দরজা না হয়।

## মূল ধারণা

- **Authentication factor:** knowledge (যা user জানে), possession (যা user-এর কাছে আছে), এবং inherence (user-এর শারীরিক/আচরণগত বৈশিষ্ট্য)।
- একই category-র দুইটি proof দুইটি factor নয়। উদাহরণ: password ও PIN দুটোই knowledge factor।
- Biometric সাধারণত device/authenticator-কে unlock বা activate করতে পারে; biometric data-কে server-এ password-এর মতো সংরক্ষণ করতেই হবে, এমন নয়।
- **Phishing resistance:** protocol যেন impostor verifier-এর কাছে authentication secret বা valid output প্রকাশ হতে না দেয়। শুধু OTP থাকা phishing-resistant হওয়ার নিশ্চয়তা নয়।
- **Authentication context:** কখন, কীভাবে এবং কোন assurance-এ authentication হয়েছে, তার server-validated তথ্য। Client-এর পাঠানো arbitrary claim বিশ্বাস করা যাবে না।

## আলোচ্য বিষয়

- Authentication factor: knowledge, possession, inherence
- MFA এবং একই factor-এর দুই ধাপের পার্থক্য
- Step-up authentication, recent authentication ও assurance context
- কোন action-এ step-up দরকার তা threat model ও business risk দিয়ে নির্ধারণ
- Phishing-resistant method-এর উচ্চস্তরের পরিচয় এবং OTP-এর সীমা
- WebAuthn/passkey-এর verifier-name binding ধারণা, উচ্চস্তরে
- Recovery code, lost device, account recovery ও help-desk social engineering risk
- Session/token-এ authentication time বা assurance context-এর ব্যবহার; server-side validation ও expiry
- User friction, accessibility এবং recovery-এর trade-off
- MFA credential compromise, phishing এবং session compromise-এর পার্থক্য
- Step-up সফল হলেও action-level authorization ও tenant/branch scope পুনরায় যাচাইয়ের প্রয়োজন

## Conceptual flow

কোনো sensitive operation-এর আগে system কীভাবে existing assurance মূল্যায়ন করতে পারে?

~~~mermaid
flowchart TD
    A["Sensitive action requested"] --> B["Load authenticated session"]
    B --> C{"Session valid?"}
    C -- "No" --> D["Deny and require sign-in"]
    C -- "Yes" --> E["Check current assurance and freshness"]
    E --> F{"Sufficient for this action?"}
    F -- "Yes" --> G["Check Membership, scope and action permission"]
    F -- "No" --> H["Request appropriate step-up"]
    H --> I{"Step-up successful?"}
    I -- "No" --> J["Deny; preserve safe recovery path"]
    I -- "Yes" --> K["Update server-validated auth context"]
    K --> G
    G --> L{"Authorized?"}
    L -- "Yes" --> M["Perform sensitive action"]
    L -- "No" --> N["Deny action"]
~~~

**গুরুত্বপূর্ণ:** Step-up authentication authorization-এর বিকল্প নয়। Session valid বা MFA successful হলেও user-এর ওই Organization/Branch-এ action করার permission থাকতে হবে। কোন assurance যথেষ্ট, তা action ও threat model অনুযায়ী policy নির্ধারণ করবে; সব operation-এ একই rule চাপানো ঠিক নয়।

## অধ্যায় শেষে পাঠক পারবে

- MFA ও step-up-এর পার্থক্য বোঝাতে
- Sensitive action-এর জন্য risk-based assurance policy reason করতে
- Phishing-resistant authentication ও OTP-এর সীমা ব্যাখ্যা করতে
- Recovery path-কে security design-এর অংশ হিসেবে ধরতে
- Authentication সফল হলেও authorization আলাদা করে যাচাই করতে

## এই অধ্যায়ে থাকবে না

- নির্দিষ্ট authenticator app-এর setup guide
- সম্পূর্ণ identity proofing system
- Machine-to-machine authentication; অধ্যায় ২৫
- কোনো নির্দিষ্ট MFA method-কে সব product-এর জন্য universal best choice বলা

## Security invariants

1. একই factor-এর একাধিক instance-কে MFA বলা যাবে না।
2. Step-up সফল হলেই Organization, Branch বা action permission পাওয়া যায় না।
3. Recovery process যেন primary authentication-এর চেয়ে দুর্বল bypass না হয়।

## ধারাবাহিকতা

আগে: [অধ্যায় ২৩: Third-party Application](../../season-2-oauth-oidc/23-third-party-integration/README.md)

পরে: [অধ্যায় ২৫: Machine-to-Machine Authentication](../24-machine-to-machine/README.md)

## প্রাসঙ্গিক reference

- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [NIST SP 800-63B: Phishing Resistance](https://pages.nist.gov/800-63-4/sp800-63b.html#sec3-2-5)
- [W3C Web Authentication (WebAuthn)](https://www.w3.org/TR/webauthn-3/)
