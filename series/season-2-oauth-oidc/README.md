# Season 2: OAuth, OIDC এবং Delegated Access

এই season-এ KenaKata-র identity boundary ও external application-এর সঙ্গে relationship তৈরি হয়। OAuth এবং OIDC কাছাকাছি হলেও তাদের উদ্দেশ্য এক নয়।

## এই season-এ কী শিখবে

- OAuth 2.0 কেন delegated authorization-এর জন্য দরকার
- Authorization Code flow, state, redirect URI এবং PKCE
- OAuth ও OpenID Connect-এর পার্থক্য
- Google sign-in-এ identity provider ও relying party-র ভূমিকা
- Organization-এর external application-কে সীমিত access দেওয়া
- Scope, consent, token validation এবং resource authorization-এর boundary

## গল্পের progression

KenaKata-র staff Google account দিয়ে sign-in করতে চায়। এটি user identity federation। আলাদা requirement-এ একটি Organization inventory/reporting application connect করতে চায়। এখানে KenaKata authorization server, আর external application OAuth client।

**এই দুটি flow এক নয়:** Google sign-in-এ KenaKata Google-এর কাছে identity যাচাই করে; third-party integration-এ external application KenaKata-র protected resource-এ access চায়।

## অধ্যায়

| # | অধ্যায় | অগ্রগতি |
| --- | --- | --- |
| 17 | [OAuth 2.0 কেন?](17-oauth/README.md) | Planned |
| 18 | [Authorization Code Flow এবং state](18-authorization-code-state/README.md) | Planned |
| 19 | [Redirect URI এবং Authorization Code Theft](19-redirect-uri-code-theft/README.md) | Planned |
| 20 | [PKCE](20-pkce/README.md) | Planned |
| 21 | [OIDC: OAuth-এর ওপর Identity Layer](21-oidc/README.md) | Planned |
| 22 | [Google Login এবং Token Validation](22-google-login/README.md) | Planned |
| 23 | [Third-party Application এবং Delegated Authorization](23-third-party-integration/README.md) | Planned |

**Continuity note:** Chapter 17–21 protocol ও design শেখায়; Google sign-in বা external integration তখনো live product feature নয়। Google sign-in Chapter 22-এ, third-party integration Chapter 23-এ আসে।
