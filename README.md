# Trust Stack

**বাংলায় Authentication, Authorization এবং Web Security শেখার গল্পভিত্তিক সিরিজ।**

একটি ছোট retail business-এর software কীভাবে multi-tenant SaaS platform হয়ে ওঠে, আর প্রতিটি product decision কীভাবে নতুন security boundary তৈরি করে? আরিফ, নীরা ও রাফির সঙ্গে KenaKata তৈরি করতে করতে সেই প্রশ্নগুলোর উত্তর খুঁজি।

> **শেখার লক্ষ্য:** শুধু Session, JWT বা OAuth-এর সংজ্ঞা মুখস্থ করা নয়। বাস্তব business context-এ authentication ও authorization architecture নিয়ে নিজে reasoning করতে শেখা।

## এই প্রজেক্টে কী আছে?

- ২৬ অধ্যায়ের পরিকল্পিত বাংলা technical series
- Browser session ও cookie থেকে token, OAuth/OIDC এবং production security পর্যন্ত ধাপে ধাপে শেখা
- একটি evolving multi-tenant retail operations SaaS-এর ধারাবাহিক গল্প
- Threat model, trust boundary, Mermaid diagram এবং design trade-off-ভিত্তিক ব্যাখ্যা
- RFC, specification ও authoritative security reference

### বর্তমান অগ্রগতি

| Season | অধ্যায় | অবস্থা |
| --- | --- | --- |
| Season 1: Browser, Session এবং Token | ১–১৬ | Draft |
| Season 2: OAuth, OIDC এবং Delegated Access | ১৭–২৩ | Planned |
| Season 3: Production Security | ২৪–২৬ | Planned |

**Status-এর অর্থ:** Draft মানে অধ্যায়ের লেখা আছে, কিন্তু প্রকাশের জন্য প্রস্তুত বলে ঘোষণা করা হয়নি। Planned মানে পূর্ণাঙ্গ chapter এখনো লেখা হয়নি।

## কার জন্য?

বাংলাভাষী junior software engineer-দের জন্য, যারা programming-এর বেসিক জানেন এবং HTTP ও REST API-এর সঙ্গে পরিচিত। Authentication, Authorization, Session, Cookie, JWT, OAuth, OIDC, CSRF, CORS ও XSS-এর নাম শুনেছেন, কিন্তু ধারণাগুলো কীভাবে একে অন্যের সঙ্গে সম্পর্কিত, সেটা পরিষ্কার করতে চান।

এটি programming-এর প্রাথমিক কোর্স নয়, framework tutorial নয়, এবং hands-on lab collection-ও নয়।

## KenaKata-র গল্প

KenaKata একটি fictional multi-tenant retail operations SaaS। রাফির একটি পোশাকের দোকান দিয়ে গল্প শুরু। ব্যবসা বাড়ার সঙ্গে branch, employee, inventory, sale, refund এবং external integration আসে। নীরা business requirement আনে; আরিফ system design করে।

একটি feature যোগ হলেই security boundary-ও বদলায়:

- Employee login এলে identity ও password security আসে।
- Browser session এলে cookie, hijacking, CSRF ও XSS-এর প্রশ্ন আসে।
- Mobile ও SPA এলে token lifecycle এবং browser storage-এর প্রশ্ন আসে।
- একাধিক Organization ও Branch এলে tenant isolation, membership, role এবং resource-level authorization আসে।
- Google sign-in ও external app integration এলে identity federation ও delegated authorization আলাদা করে বুঝতে হয়।
- Sensitive operation ও service separation এলে step-up এবং machine identity আসে।

Canonical premise [product docs](product/README.md)-এ। Feature chronology [timeline](product/timeline.md)-এ।

## শেখানোর পদ্ধতি

প্রতিটি অধ্যায় একটি business বা engineering problem দিয়ে শুরু হয়। সহজ সমাধানটি কোথায় ব্যর্থ হয়, সেই failure কী security risk তৈরি করে, এবং বিকল্প design-এর সুবিধা ও সীমাবদ্ধতা কী, তা ধাপে ধাপে দেখা হয়।

~~~text
Business context
  ↓
Problem and threat
  ↓
Simple approach
  ↓
Failure / security risk
  ↓
How the mechanism works
  ↓
Design decision
  ↓
Trade-off and limitation
~~~

মূল ফোকাস security mental model, threat model, trust boundary এবং design trade-off। Mermaid diagram ধারণা পরিষ্কার করে। Runnable implementation বা hands-on practice এই series-এর লক্ষ্য নয়।

## অধ্যায়সূচি

### Season 1: Browser, Session এবং Token

| # | অধ্যায় | অগ্রগতি |
| --- | --- | --- |
| 1 | [কেন Authentication দরকার?](series/season-1-browser-session-token/01-why-authentication/README.md) | Draft |
| 2 | [Authentication বনাম Authorization](series/season-1-browser-session-token/02-authentication-vs-authorization/README.md) | Draft |
| 3 | [প্রথম Login System এবং Password Security](series/season-1-browser-session-token/03-password-security/README.md) | Draft |
| 4 | [Session এবং Cookie](series/season-1-browser-session-token/04-session-and-cookie/README.md) | Draft |
| 5 | [Session Hijacking এবং Session Fixation](series/season-1-browser-session-token/05-session-hijacking-fixation/README.md) | Draft |
| 6 | [CSRF](series/season-1-browser-session-token/06-csrf/README.md) | Draft |
| 7 | [CORS: Browser কোন Response পড়তে পারবে?](series/season-1-browser-session-token/07-cors/README.md) | Draft |
| 8 | [XSS এবং HttpOnly-এর সীমাবদ্ধতা](series/season-1-browser-session-token/08-xss-and-httponly/README.md) | Draft |
| 9 | [Token কেন দরকার?](series/season-1-browser-session-token/09-tokens/README.md) | Draft |
| 10 | [JWT আসলে কী?](series/season-1-browser-session-token/10-jwt/README.md) | Draft |
| 11 | [SPA-তে Token কোথায় রাখব?](series/season-1-browser-session-token/11-spa-token-storage/README.md) | Draft |
| 12 | [Token Expiration এবং Replay Window](series/season-1-browser-session-token/12-token-expiration-replay/README.md) | Draft |
| 13 | [Refresh Token কেন?](series/season-1-browser-session-token/13-refresh-token/README.md) | Draft |
| 14 | [Refresh Token Rotation এবং Reuse Detection](series/season-1-browser-session-token/14-refresh-token-rotation/README.md) | Draft |
| 15 | [Logout, Revocation এবং Session Recovery](series/season-1-browser-session-token/15-logout-revocation/README.md) | Draft |
| 16 | [IDOR/BOLA এবং Authorization Design](series/season-1-browser-session-token/16-idor-bola-authorization/README.md) | Draft |

### Season 2: OAuth, OIDC এবং Delegated Access

| # | অধ্যায় | অগ্রগতি |
| --- | --- | --- |
| 17 | [OAuth 2.0 কেন?](series/season-2-oauth-oidc/17-oauth/README.md) | Planned |
| 18 | [Authorization Code Flow এবং state](series/season-2-oauth-oidc/18-authorization-code-state/README.md) | Planned |
| 19 | [Redirect URI এবং Authorization Code Theft](series/season-2-oauth-oidc/19-redirect-uri-code-theft/README.md) | Planned |
| 20 | [PKCE](series/season-2-oauth-oidc/20-pkce/README.md) | Planned |
| 21 | [OIDC: OAuth-এর ওপর Identity Layer](series/season-2-oauth-oidc/21-oidc/README.md) | Planned |
| 22 | [Google Login এবং Token Validation](series/season-2-oauth-oidc/22-google-login/README.md) | Planned |
| 23 | [Third-party Application এবং Delegated Authorization](series/season-2-oauth-oidc/23-third-party-integration/README.md) | Planned |

### Season 3: Production Security

| # | অধ্যায় | অগ্রগতি |
| --- | --- | --- |
| 24 | [MFA এবং Step-up Authentication](series/season-3-production-security/23-mfa-step-up/README.md) | Planned |
| 25 | [Machine-to-Machine Authentication](series/season-3-production-security/24-machine-to-machine/README.md) | Planned |
| 26 | [Capstone: পুরো KenaKata Security Architecture](series/season-3-production-security/26-capstone/README.md) | Planned |

## Repository guide

| জায়গা | কী আছে |
| --- | --- |
| [product/](product/README.md) | Canonical business, character, domain model, timeline ও architecture |
| [docs/chapter-template.md](docs/chapter-template.md) | Chapter-এর narrative ও teaching structure |
| [docs/content-roadmap.md](docs/content-roadmap.md) | Chapter mapping, migration ও review priorities |
| [references/](references/README.md) | RFC, specification এবং security reference |
| [notes/glossary.md](notes/glossary.md) | Security terminology |
| [notes/misconceptions.md](notes/misconceptions.md) | প্রচলিত ভুল ধারণা |
| [docs/code-example-policy.md](docs/code-example-policy.md) | Code ও diagram ব্যবহারের নীতি |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Chapter লেখার নির্দেশনা |

## লেখার নীতি

- Security claim-এর জন্য current RFC, specification বা authoritative guidance যাচাই করো।
- নতুন terminology প্রথম ব্যবহারের সময় ব্যাখ্যা করো।
- Browser behavior পরীক্ষা না করলে test result হিসেবে উপস্থাপন কোরো না।
- প্রতিটি control-এর limitation ও trade-off ব্যাখ্যা করো।
- Chapter-এর story ও example canonical product model এবং timeline-এর সঙ্গে মিলিয়ে লেখো।

## License

এই repository MIT License-এর অধীনে প্রকাশিত। বিস্তারিত: [LICENSE](LICENSE)।
