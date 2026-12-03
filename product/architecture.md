# Architecture

এটি series-এর **শেষ অবস্থার conceptual architecture**। শুরুর chapter-গুলোর architecture নয়। Service separation final stages-এ আসে; তার আগে system-কে এক application হিসেবে দেখাতে হবে।

## Final system context

~~~mermaid
flowchart TB
    Web["Server-rendered Web / SPA"]
    Mobile["Staff Mobile App"]
    External["Approved External Apps"]
    Google["Google Identity Provider"]
    Gateway["API Gateway"]
    AuthZ["Authorization Decision"]
    User["Identity & User Service"]
    Commerce["Commerce Service"]
    Billing["Billing Service"]
    Notify["Notification Service"]

    Web --> Gateway
    Mobile --> Gateway
    External --> Gateway
    Gateway --> AuthZ
    AuthZ --> User
    AuthZ --> Commerce
    AuthZ --> Billing
    AuthZ --> Notify
    Web -. "OIDC sign-in" .-> Google
    Mobile -. "OIDC sign-in" .-> Google
~~~

Diagramটি logical responsibility দেখায়, deployment topology নয়। Authorization cross-cutting decision; এটিকে অবশ্যই আলাদা deployable service করতে হবে, এমন দাবি করা হচ্ছে না।

## প্রধান অংশ

| অংশ | দায়িত্ব |
| --- | --- |
| Web / SPA | Business owner ও employee-দের browser client |
| Staff Mobile App | Owner ও employee-দের mobile client |
| External App | Organization-এর অনুমোদিত third-party client |
| API Gateway | Client request-এর entry point ও routing |
| Identity & User Service | User, credential, session ও external identity |
| Commerce Service | Organization/Branch-scoped product, inventory, customer, sale/order ও return |
| Billing Service | KenaKata subscription ও billing operation |
| Notification Service | Email বা product notification |
| Authorization Decision | Identity, membership, tenant, branch, resource ও action বিবেচনা করে access decision |

## Trust boundary

- **Browser/mobile boundary:** Client-controlled input, storage ও execution environment trusted server নয়।
- **Tenant boundary:** Organization-এর data অন্য Organization-এর কাছে প্রকাশ করা যাবে না।
- **Branch boundary:** Branch-scoped employee কেবল অনুমোদিত branch-এর resource access করবে।
- **External identity boundary:** Google authentication result KenaKata-র local authorization decision নয়।
- **Third-party client boundary:** OAuth client কেবল granted scope ও resource boundary-র মধ্যে কাজ করবে।
- **Service boundary:** Internal network-এ আছে বলেই service request trusted নয়; caller identity ও permission যাচাই করতে হবে।

## Authorization context

Protected operation-এর আগে প্রশ্ন করো: কে request করছে, কোন Organization-এর context-এ, কোন Branch/resource scope-এ, কোন action করতে চায়, Membership এখনো valid কি না, এবং operation-এর জন্য step-up assurance দরকার কি না।

Token claim context-এর কিছু অংশ বহন করতে পারে, কিন্তু claim-কে resource ownership বা current permission-এর একমাত্র source of truth ধরা যাবে না।

## Google ও OAuth-এর আলাদা direction

Google sign-in-এ Google identity provider এবং KenaKata relying party। External application integration-এ KenaKata authorization server এবং external application OAuth client। দুই flow এক নয়।

## Machine identity

Service-to-service request-এ caller service নিজের পরিচয় প্রমাণ করে। Human user's browser session, password বা refresh token service identity-র বিকল্প নয়।

## Final architecture-এ যা নেই

Message bus, service mesh, cloud-provider-specific deployment, database sharding এবং platform-admin console এই series-এর canonical architecture-এর অংশ নয়। কোনো chapter-এ এগুলো দরকার হলে scope ও assumptions স্পষ্ট করো; canonical model নীরবে বদলাবে না।
