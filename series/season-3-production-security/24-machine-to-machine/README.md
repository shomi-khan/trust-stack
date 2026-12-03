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

## গল্পের শুরু

Commerce service invoice তৈরি করতে Billing service-কে ডাকে। আরিফ দ্রুত সমাধান হিসেবে একটি স্থায়ী shared API key সব service-এ বসিয়ে দেয়। নীরা জানতে চায়, একটি service compromise হলে কত service-এর access হারাবে এবং credential rotate কীভাবে হবে।

## আলোচ্য বিষয়

- Human identity বনাম workload/service identity
- Shared static secret-এর blast radius ও rotation cost
- Service credential, short-lived credential এবং least privilege
- Service-to-service authentication ও authorization আলাদা করা
- Audience, scope/permission এবং service-specific access
- API gateway থাকলেও downstream service কেন নিজস্ব trust boundary রাখে
- mTLS, workload identity ও signed token-এর high-level trade-off
- Secret distribution, rotation, revocation এবং audit logging
- User context service call-এ বহন করলে delegation/confused-deputy risk
- Credential leak, wrong audience ও overly broad privilege-এর failure mode

## অধ্যায় শেষে পাঠক পারবে

- Service identity ও user identity আলাদা করতে
- Service-to-service trust boundary ব্যাখ্যা করতে
- Shared secret-এর বিকল্প ও trade-off তুলনা করতে
- Service credential lifecycle ও minimum privilege-এর প্রয়োজন বুঝতে

## এই অধ্যায়ে থাকবে না

- Kubernetes বা cloud provider-এর নির্দিষ্ট setup
- পূর্ণ PKI বা certificate operations tutorial
- End-to-end architecture capstone; অধ্যায় ২৬

## ধারাবাহিকতা

আগে: [অধ্যায় ২৪: MFA এবং Step-up Authentication](../23-mfa-step-up/README.md)

পরে: [অধ্যায় ২৬: Capstone](../26-capstone/README.md)
