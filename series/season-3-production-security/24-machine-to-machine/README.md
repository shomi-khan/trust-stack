---
chapter: 25
season: 3
title: "Machine-to-Machine Authentication"
status: planned
---

# Machine-to-Machine Authentication

> **অবস্থা:** পরিকল্পনা (Brief প্রস্তুত, পূর্ণাঙ্গ অধ্যায় লেখা হয়নি)

## অধ্যায়ের কাজ

KenaKata-র backend একাধিক service-এ ভাগ হলে service-to-service request-এ মানুষের browser session বা user password ব্যবহার করা ঠিক হবে না। Workload identity, service credential এবং least-privilege access-এর mental model তৈরি হবে।

এই অধ্যায়ে authentication ও authorization আলাদা রাখতে হবে: caller service কোনটি, তা প্রমাণ করা এক কাজ; ওই service কোন resource বা action access করতে পারবে, তা নির্ধারণ আরেক কাজ।

## গল্পের শুরু

Commerce service invoice তৈরি করতে Billing service-কে ডাকে। আরিফ দ্রুত সমাধান হিসেবে একটি স্থায়ী shared API key সব service-এ বসিয়ে দেয়। নীরা জানতে চায়, একটি service compromise হলে কত service-এর access হারাবে, credential rotate কীভাবে হবে, এবং Billing কীভাবে বুঝবে request সত্যিই Commerce থেকে এসেছে?

## মূল ধারণা

- **Workload:** একটি নির্দিষ্ট কাজের জন্য deploy করা software process বা service।
- **Workload identity:** software workload-এর নিজস্ব পরিচয়; এটি কোনো human User নয়।
- **Credential:** identity প্রমাণের উপাদান, যেমন short-lived certificate বা token।
- **mTLS:** mutual TLS; client ও server উভয়েই certificate দিয়ে একে অন্যের পরিচয় যাচাই করে এবং encrypted channel স্থাপন করে। mTLS নিজে business authorization নির্ধারণ করে না।
- **Audience:** token কোন resource/service-এর উদ্দেশ্যে issue করা হয়েছে, সেই সীমা। Token গ্রহণকারী service-কে audience মিলিয়ে দেখতে হবে। mTLS client certificate নিজে OAuth access token-এর মতো audience claim বহন করে না; দুই credential type-এর validation গুলিয়ে ফেলা যাবে না।

## আলোচ্য বিষয়

- Human identity বনাম workload/service identity
- Shared static secret-এর blast radius ও rotation cost; per-service unique credential-ও কেন প্রয়োজনীয়
- Service credential, short-lived credential এবং least privilege
- Service-to-service authentication ও authorization আলাদা করা
- Audience, scope/permission এবং service-specific access
- API gateway থাকলেও downstream service কেন নিজস্ব trust boundary রাখে
- mTLS, workload identity ও signed token-এর high-level trade-off
- SPIFFE/SVID-এর মতো workload identity model-এর পরিচয়; এটি standard, নির্দিষ্ট deployment-এর বাধ্যতামূলক পছন্দ নয়
- Secret distribution, rotation, revocation এবং audit logging
- User context service call-এ বহন করলে delegation/confused-deputy risk
- Credential leak, wrong audience, replay এবং overly broad privilege-এর failure mode

## Conceptual flow

নিচের flow-তে Commerce নিজের workload identity প্রমাণ করে। Billing caller-কে authenticate করার পরও requested operation authorize করে।

~~~mermaid
sequenceDiagram
    participant C as Commerce Workload
    participant B as Billing Service
    C->>B: Request + workload credential
    B->>B: Validate credential using its defined trust rules
    B->>B: Resolve authenticated workload identity
    B->>B: Authorize identity for requested action and resource
    alt Identity and permission valid
        B-->>C: Process request
    else Invalid identity or permission
        B-->>C: Reject request
    end
~~~

**গুরুত্বপূর্ণ:** mTLS ব্যবহার করলে peer certificate ও trust chain validate করে connection-level identity পাওয়া যায়। এরপরও Billing-কে caller identity, requested action, resource এবং প্রয়োজনীয় user delegation context যাচাই করতে হবে। Network location বা API Gateway দিয়ে request এসেছে বলেই caller trusted নয়।

## অধ্যায় শেষে পাঠক পারবে

- Service identity ও user identity আলাদা করতে
- Service-to-service trust boundary ব্যাখ্যা করতে
- Shared secret, mTLS ও short-lived workload credential-এর trade-off তুলনা করতে
- Authentication-এর পরে service authorization-এর প্রয়োজন বুঝতে
- User-এর হয়ে service কাজ করলে delegation context-এর ঝুঁকি reason করতে

## এই অধ্যায়ে থাকবে না

- Kubernetes বা cloud provider-এর নির্দিষ্ট setup
- পূর্ণ PKI বা certificate operations tutorial
- End-to-end architecture capstone; অধ্যায় ২৬
- নির্দিষ্ট workload identity product-কে একমাত্র সমাধান হিসেবে দেখানো

## Security invariants

1. একটি service-এর credential অন্য service-এর identity হিসেবে ব্যবহার করা যাবে না।
2. Valid workload identity মানেই সব downstream action-এর permission নয়।
3. User-এর হয়ে কাজ করলে user authorization context হারিয়ে ফেলা বা service-এর নিজের privilege দিয়ে তা প্রতিস্থাপন করা যাবে না।

## ধারাবাহিকতা

আগে: [অধ্যায় ২৪: MFA এবং Step-up Authentication](../23-mfa-step-up/README.md)

পরে: [অধ্যায় ২৬: Capstone](../26-capstone/README.md)

## প্রাসঙ্গিক reference

- [SPIFFE Concepts: SVID and Workload Identity](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/)
- [SPIFFE X.509-SVID Specification](https://spiffe.io/docs/latest/spiffe-specs/x509-svid/)
- [RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705.html)
