---
chapter: 26
season: 3
title: "Capstone: পুরো KenaKata Security Architecture"
status: planned
---

# Capstone: পুরো KenaKata Security Architecture

> **অবস্থা:** পরিকল্পনা (Brief প্রস্তুত, পূর্ণাঙ্গ অধ্যায় লেখা হয়নি)

## অধ্যায়ের কাজ

সিরিজের সব concept একত্র করে KenaKata-র security architecture review করা। এটি নতুন protocol-এর অধ্যায় নয়। পাঠককে আগের design decision-গুলো যুক্ত করে reasoning দেখাতে হবে, এবং কোথায় ঝুঁকি পুরোপুরি দূর হয়নি তা ব্যাখ্যা করতে হবে।

## গল্পের শুরু

KenaKata এখন বহু Organization ও Branch-সহ retail SaaS। Staff web, SPA ও mobile client ব্যবহার করে; Google sign-in চালু; Organization external application connect করতে পারে; refund ও role change-এর মতো sensitive operation আছে; backend service-এ ভাগ হয়েছে। নীরা architecture review ডাকে: প্রতিটি request-এর identity, credential, permission, tenant scope এবং failure path কোথায় যাচাই হয়?

## Review-এর ক্রম

1. **Business assets:** কোন data ও operation গুরুত্বপূর্ণ, এবং কোন Organization/Branch-এর মালিকানাধীন?
2. **Actors and clients:** Staff, Owner/Admin, browser, mobile app, external client এবং backend workload কারা?
3. **Authentication:** প্রতিটি actor বা workload কীভাবে identity প্রমাণ করে?
4. **Authorization:** Membership, BranchAccess, delegated grant, resource ownership ও action permission কোথায় যাচাই হয়?
5. **Credential lifecycle:** Password, session, access/refresh token, external grant এবং service credential কীভাবে issue, expire, rotate, revoke ও recover হয়?
6. **Threat and failure:** Credential theft, account recovery abuse, cross-tenant access, over-privileged client, service compromise এবং logging gap-এর প্রভাব কী?
7. **Operations:** Detection, audit, incident response, containment ও recovery কীভাবে কাজ করে?
8. **Residual risk:** কোন risk কমেছে, কোনটি রয়ে গেছে এবং কোন assumption বদলালে design revisit করতে হবে?

## আলোচ্য বিষয়

- System context ও component diagram
- Browser session, mobile token lifecycle এবং Google OIDC login-এর পৃথক flow
- OAuth delegated integration-এর scope, consent ও resource authorization boundary
- Access/refresh token expiry, rotation, revocation ও recovery
- Organization/Branch resource ownership, authorization ও IDOR/BOLA threat
- Sensitive action-এ MFA/step-up policy
- Service-to-service identity, audience এবং least privilege
- Logging, monitoring, incident response এবং credential compromise recovery
- Threat model: attacker capability, assets, trust boundary ও abuse case
- Architecture decision: context, options, constraints, residual risk ও revisit trigger

## Capstone-এর reasoning outcome

- System context diagram এবং গুরুত্বপূর্ণ authentication/authorization sequence diagram
- Credential lifecycle ও authorization boundary-এর ব্যাখ্যা
- প্রধান abuse case এবং corresponding control-এর mapping
- Trade-off ও architecture decision summary
- Residual risk এবং কোন assumption বদলালে architecture পুনর্বিবেচনা করতে হবে তার তালিকা

এটি কোনো runnable lab বা implementation exercise নয়। Chapter-এর লক্ষ্য হলো system-টির security design ব্যাখ্যা ও সমালোচনামূলকভাবে review করতে শেখা।

## অধ্যায় শেষে পাঠক পারবে

- Authentication, authorization ও delegated identity-র পূর্ণ flow trace করতে
- Organization/Branch boundary-সহ protected request reason করতে
- Architecture-কে threat model-এর সঙ্গে যুক্ত করতে
- Security control-এর সীমা ও residual risk যুক্তি দিয়ে ব্যাখ্যা করতে
- নতুন system design review-এ ব্যবহারযোগ্য প্রশ্ন করতে

## এই অধ্যায়ে থাকবে না

- Production certification বা formal penetration test-এর দাবি
- সব environment-এর জন্য copy-paste deployment recipe
- আগের chapter-এর ধারণা নতুন করে পূর্ণাঙ্গভাবে ব্যাখ্যা
- Hands-on lab বা runnable security exercise

## Security invariants

1. প্রত্যেক request-এর authenticated principal স্পষ্ট হতে হবে, human বা workload।
2. Authentication, delegated grant, tenant/resource scope এবং action authorization আলাদা decision।
3. Internal network, valid token বা MFA success কোনোটিই একা সব resource access-এর অনুমতি নয়।

## ধারাবাহিকতা

আগে: [অধ্যায় ২৫: Machine-to-Machine Authentication](../24-machine-to-machine/README.md)
