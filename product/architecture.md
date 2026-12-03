# Architecture

এটি series-এর **শেষ অবস্থার conceptual architecture**। শুরুর chapter-গুলোর architecture নয়। Service separation final stages-এ আসে; তার আগে system-কে এক application হিসেবে দেখাতে হবে।

## Final system context

নিচের diagram logical responsibility ও প্রধান request path দেখায়। API Gateway request route করে; target service-ও নিজের protected operation-এর authorization enforce করে। Authorization Decision cross-cutting capability, Gateway থেকে সব service-এ request পাঠানোর মধ্যবর্তী hop নয়।

~~~mermaid
flowchart TB
    Web["Server-rendered Web / SPA"]
    Mobile["Staff Mobile App"]
    External["Approved External Apps"]
    Google["Google Identity Provider"]

    Gateway["API Gateway"]
    Identity["Identity & User Service / OAuth Authorization Server"]
    AuthZ["Authorization Decision"]
    Commerce["Commerce Service"]
    Billing["Billing Service"]
    Notify["Notification Service"]

    Web --> Gateway
    Mobile --> Gateway
    External --> Gateway

    Gateway --> Identity
    Gateway --> Commerce
    Gateway --> Billing
    Gateway --> Notify

    Identity -. "identity, membership and grant context" .-> AuthZ
    Commerce -. "authorize protected action" .-> AuthZ
    Billing -. "authorize protected action" .-> AuthZ
    Notify -. "authorize protected action" .-> AuthZ

    Web -. "OIDC sign-in" .-> Google
    Mobile -. "OIDC sign-in" .-> Google
    External -. "OAuth authorization" .-> Identity
~~~

Diagramটি logical responsibility দেখায়, deployment topology নয়। Authorization Decision cross-cutting capability; এটিকে অবশ্যই আলাদা deployable service করতে হবে, এমন দাবি করা হচ্ছে না। Gateway routing বা coarse-grained token validation করতে পারে, কিন্তু business service-কে তার resource ও action-এর authorization নিশ্চিত করতে হবে।

## প্রধান অংশ

| অংশ | দায়িত্ব |
| --- | --- |
| Web / SPA | Business owner ও employee-দের browser client |
| Staff Mobile App | Owner ও employee-দের mobile client |
| External App | Organization-এর অনুমোদিত third-party client |
| API Gateway | Client request-এর entry point ও routing; এটি একমাত্র authorization enforcement point নয় |
| Identity & User Service | User, credential, session, external identity এবং OAuth authorization server-এর logical responsibility |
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

Token claim context-এর কিছু অংশ বহন করতে পারে, কিন্তু claim-কে resource ownership বা current permission-এর একমাত্র source of truth ধরা যাবে না। Gateway-তে token valid হওয়া মানেই target service-এর business authorization সম্পন্ন হয়েছে, এমন নয়।

## Google ও OAuth-এর আলাদা direction

Google sign-in-এ Google identity provider এবং KenaKata relying party। External application integration-এ KenaKata authorization server এবং external application OAuth client। দুই flow এক নয়।

## Machine identity

Service-to-service request-এ caller service নিজের পরিচয় প্রমাণ করে। Human user's browser session, password বা refresh token service identity-র বিকল্প নয়। Peer identity যাচাইয়ের পরেও target service-কে requested action authorize করতে হবে।

## Final architecture-এ যা নেই

Message bus, service mesh, cloud-provider-specific deployment, database sharding এবং platform-admin console এই series-এর canonical architecture-এর অংশ নয়। কোনো chapter-এ এগুলো দরকার হলে scope ও assumptions স্পষ্ট করো; canonical model নীরবে বদলাবে না।
