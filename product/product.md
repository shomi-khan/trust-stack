# KenaKata Business

এই ফাইল chapter নয়। KenaKata-র business ও product capability-র canonical description। Chapter লেখার আগে [domain model](domain-model.md), [timeline](timeline.md) এবং [architecture](architecture.md) মিলিয়ে নাও।

## KenaKata কী?

KenaKata একটি fictional **multi-tenant retail operations SaaS**। এটি ছোট ও মাঝারি retail business-কে দৈনন্দিন কাজ পরিচালনা করতে সাহায্য করে।

একটি business KenaKata ব্যবহার করে:
- Product catalogue ও inventory পরিচালনা করতে
- এক বা একাধিক branch/store-এর কাজ সামলাতে
- Sale, order, return ও refund পরিচালনা করতে
- Customer ও supplier record রাখতে
- Employee ও team member-দের access দিতে
- Subscription ও billing পরিচালনা করতে
- অনুমোদিত external application connect করতে

KenaKata নিজে কোনো দোকান নয়। এটি এমন platform, যেখানে আলাদা business নিজেদের Organization পায়। এক business-এর data অন্য business-এর কাছে প্রকাশ হওয়ার কথা নয়।

## গল্পের কেন্দ্রীয় business

রাফি একটি retail business চালায়। শুরুতে তার একটি পোশাকের দোকান। পরে branch, employee, inventory ও transaction বাড়ে। এরপর KenaKata অন্য business-কেও service দিতে শুরু করে।

এই growth স্বাভাবিকভাবে security question তৈরি করে:
- দোকানের কর্মী কি owner-এর সব কাজ করতে পারবে?
- এক branch-এর কর্মী কি অন্য branch-এর customer বা stock দেখতে পারবে?
- একটি business কি অন্য business-এর order পড়তে পারবে?
- Refund বা ownership transfer কে করতে পারবে?
- Mobile app, SPA ও external application কীভাবে পরিচয় ও permission প্রমাণ করবে?

## কারা KenaKata ব্যবহার করে?

- **Business owner:** Organization, branch, staff ও গুরুত্বপূর্ণ operation পরিচালনা করে।
- **Admin:** দৈনন্দিন account ও staff management করে।
- **Employee:** অনুমোদিত branch-এ product, inventory, customer, sale বা order নিয়ে কাজ করে।
- **Viewer:** অনুমোদিত তথ্য read-only দেখতে পারে।
- **Customer:** দোকানের ক্রেতা হিসেবে business record-এ থাকে। এই series-এ customer নিজে KenaKata-তে login করে না।
- **External application:** Organization-এর অনুমতি পেলে নির্দিষ্ট resource নিয়ে কাজ করতে পারে।

চরিত্রের বিস্তারিত [characters.md](characters.md)-এ।

## Product evolution

KenaKata শুরু থেকেই পূর্ণাঙ্গ SaaS নয়। এটি একটি দোকানের জন্য তৈরি server-rendered application হিসেবে শুরু হয়। পরে business growth ও নতুন requirement-এর কারণে capability যোগ হয়।

- Basic product, customer ও order record
- Employee login, password ও browser session
- Mobile client-এর জন্য token-based authentication
- SPA এবং browser-based token/cross-origin security
- Multiple Organization, Branch ও authorization
- Google sign-in এবং third-party integration
- Sensitive operation-এর জন্য step-up authentication
- একাধিক backend service

কোন feature কখন এসেছে, তার authoritative source [timeline.md](timeline.md)। Final state-এর ধারণাগত ছবি [architecture.md](architecture.md)-এ।

## Business boundary ও data ownership

প্রতিটি business-এর data একটি Organization-এর অধীনে থাকে। Organization-এর একাধিক Branch থাকতে পারে। Product, inventory, sale, order, return এবং customer record নির্দিষ্ট Organization-এর। Branch-specific record হলে সেটি একটি Branch-এর সঙ্গেও যুক্ত থাকে।

একজন User একাধিক Organization-এর member হতে পারে। তাই শুধু user কে, তা জানলেই request অনুমোদন করা যায় না। Request-টি কোন Organization ও Branch-এর resource নিয়ে, এবং ওই User-এর সেই scope-এ কী permission আছে, তা যাচাই করতে হয়।

**Authentication পরিচয় যাচাই করে। Authorization নির্ধারণ করে সেই পরিচয়ে কোন resource-এ কী কাজ করা যাবে।** Tenant ও branch boundary authorization-এর অংশ, login-এর বিকল্প নয়।

## Role ও permission

Organization membership-এ চারটি canonical role থাকে: Owner, Admin, Member, Viewer। Role-এর অর্থ [domain-model.md](domain-model.md)-এ।

Role কোনো resource-এর মালিকানা প্রমাণ করে না। Token-এ Admin লেখা থাকলেই request অনুমোদিত হবে না। Server-কে current membership, Organization/Branch scope, resource ownership এবং action permission যাচাই করতে হবে।

## Sensitive operation

নিচের কাজগুলো sensitive:
- Refund বা বড় return approve
- Billing ও payment method পরিবর্তন
- Staff invite/remove বা role পরিবর্তন
- Branch access পরিবর্তন
- Ownership transfer
- External application connect/disconnect বা permission বদল
- Organization বন্ধ করা বা data export

নির্দিষ্ট threshold বা approval rule দরকার হলে chapter-এ সেটিকে scenario assumption হিসেবে চিহ্নিত করবে। নতুন canonical role বা business rule বানাবে না।

## Final product state

Series-এর শেষে KenaKata-তে থাকবে multiple Organization ও Branch, membership/role/branch scope, product/inventory/supplier/customer/sale/order/return/refund, Web/SPA/Mobile client, Google sign-in, third-party application, MFA/step-up এবং API gateway-এর পিছনে বিভক্ত backend service।

এই final state-কে শুরুর chapter-গুলোর বর্তমান অবস্থা ধরে নেওয়া যাবে না। Timeline-ই বলে দেবে কোন অধ্যায়ে কোন capability আগে থেকেই আছে।
