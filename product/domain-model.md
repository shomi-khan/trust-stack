# Domain model

এটি series-এর conceptual model, production database schema নয়। Chapter-এ ছোট model দেখানো যাবে, কিন্তু এখানে নির্ধারিত ownership ও relationship-এর সঙ্গে বিরোধ করা যাবে না।

## মূল ধারণা

| Entity | অর্থ |
| --- | --- |
| User | যে ব্যক্তি KenaKata-তে sign in করতে পারে |
| Organization | একটি customer business-এর tenant boundary |
| Membership | User ও Organization-এর সম্পর্ক; canonical role এখানে থাকে |
| Branch | Organization-এর physical বা operational location |
| BranchAccess | কোন Membership কোন Branch-এ কাজ করতে পারে তার scope |
| Product | Organization-এর catalogue item |
| Inventory | Branch-ভিত্তিক product stock |
| Supplier | Organization-এর supplier record |
| Customer | Organization-এর ক্রেতার record; series-এ login করে না |
| Sale / Order | Organization-এর বিক্রয় বা order record |
| Return / Refund | Sale বা Order-এর বিপরীতে ফেরত ও অর্থ ফেরতের record |
| Session | Server-side login state; browser cookie session-কে reference করে |
| OAuthClient | Organization কর্তৃক অনুমোদিত external application |
| ExternalIdentity | User-এর সঙ্গে Google-এর মতো identity provider account-এর mapping |
| ServiceIdentity | Backend service-এর নিজস্ব machine identity |

## Relationship

~~~text
User
  |
  +---- Membership ---- Organization
  |                         |
  |                         +---- Branch
  |                         |       +---- Inventory
  |                         +---- Product
  |                         +---- Supplier
  |                         +---- Customer
  |                         +---- Sale / Order
  |                         +---- Return / Refund
  |                         +---- OAuthClient
  |
  +---- Session
  +---- ExternalIdentity

Membership ---- BranchAccess ---- Branch

ServiceIdentity ---- Service
~~~

একজন User একাধিক Organization-এর member হতে পারে। একটি Membership ঠিক একটি User ও একটি Organization-কে যুক্ত করে। Role Membership-এ থাকে, User-এর global profile-এ নয়।

একটি Organization-এর একাধিক Branch থাকতে পারে। Branch সবসময় একটি Organization-এর। BranchAccess হলো Membership ও Branch-এর মধ্যকার association; এটি নির্ধারণ করে কোন Membership কোন Branch-এ কাজ করতে পারে। Organization-wide permission এবং branch-scoped permission এক জিনিস নয়।

Product, Supplier, Customer, Sale/Order এবং OAuthClient একটি Organization-এর মালিকানাধীন। Inventory একটি Organization-এর Product এবং একটি Branch-এর সঙ্গে যুক্ত। Branch-specific Sale/Order-এর Branch-ও একই Organization-এর হতে হবে।

Session ও ExternalIdentity একজন User-এর সঙ্গে যুক্ত। OAuthClient একটি Organization-এর পক্ষে connect করা হয়। ServiceIdentity কোনো human User নয়; service-to-service call-এ ব্যবহৃত হয়।

## Canonical role

Canonical role-গুলো হলো:

- Owner
- Admin
- Member
- Viewer

এগুলোকে স্বয়ংক্রিয় inheritance-সহ strict hierarchy হিসেবে ধরে নেওয়া যাবে না। কোন role কী করতে পারবে, তা action, resource, Organization scope ও Branch scope-এর সঙ্গে মিলিয়ে নির্ধারণ করতে হবে।

| Role | সাধারণ সীমা |
| --- | --- |
| Owner | Admin-এর কাজ, ownership transfer, Organization বন্ধ করা এবং সর্বোচ্চ sensitive setting |
| Admin | Member management, branch access, integration, operational settings এবং অনুমোদিত refund |
| Member | নিজের Branch scope-এ product, inventory, customer ও sale/order পরিচালনা |
| Viewer | অনুমোদিত Organization/Branch data read-only দেখা |

এটি series-এর স্থিতিশীল teaching model, পূর্ণ permission matrix নয়। নির্দিষ্ট action বিশ্লেষণ করলে role, resource, scope এবং action আলাদা করে দেখাও। নতুন role তৈরি কোরো না।

## Authorization invariant

1. **Tenant isolation:** resource অবশ্যই authenticated context-এর Organization-এর হতে হবে এবং User-এর active Membership থাকতে হবে।
2. **Branch scope:** branch-specific resource-এর ক্ষেত্রে BranchAccess বা Organization-wide authority যাচাই করতে হবে।
3. **Action permission:** resource দেখা যায় বলেই edit, refund, export বা delete করা যাবে না।
4. **Current authority:** token-এর role claim একা চূড়ান্ত authority নয়। Membership revoke হলে design-এ সেই পরিবর্তন কার্যকর হতে হবে।
5. **Relationship integrity:** Branch, Inventory, Order বা Refund-এর ID জানলেই অন্য Organization-এর resource access পাওয়া যাবে না।

এই invariant-গুলো IDOR/BOLA, token validation, OAuth scope এবং service authorization-এর chapter-এ ব্যবহার করতে হবে।

## ইচ্ছাকৃতভাবে অনির্ধারিত

পূর্ণ database schema, pricing plan, currency, tax model, inventory reservation algorithm, branch hierarchy-এর গভীরতা এবং সব action-এর permission matrix এই series-এর scope নয়। Chapter-এ detail দরকার হলে local scenario assumption হিসেবে স্পষ্ট করো।
