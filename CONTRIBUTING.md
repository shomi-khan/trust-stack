# Contributing to Trust Stack

Trust Stack বাংলায় Authentication, Authorization ও Web Security শেখানোর narrative-first technical series। লক্ষ্য definition মুখস্থ করানো নয়; বাস্তব business context-এ security decision reason করতে শেখানো।

## 1. Chapter লেখার আগে

প্রথমে পড়ো:
1. [Product overview](product/README.md)
2. [Product timeline](product/timeline.md)
3. [Domain model](product/domain-model.md)
4. [Final architecture](product/architecture.md)
5. [Chapter template](docs/chapter-template.md)
6. [Content roadmap](docs/content-roadmap.md)
7. [Examples and diagram policy](docs/code-example-policy.md)

Chapter-এর ঘটনা product timeline-এর কোন stage-এ ঘটছে, তা আগে ঠিক করো। Future feature-কে current capability হিসেবে ব্যবহার কোরো না।

## 2. Teaching principles

- **Story first, concept second:** নির্দিষ্ট business problem বা incident দিয়ে শুরু করো।
- **Simple language:** সহজ, স্বাভাবিক বাংলা; প্রয়োজনমতো English technical term।
- **Explain before use:** নতুন term প্রথম ব্যবহারের সময় অর্থ ও প্রয়োজন বোঝাও।
- **One idea at a time:** এক paragraph-এ অনেক নতুন abstraction গুঁজে দিও না।
- **Mechanism, not magic:** control কীভাবে কাজ করে, কোন threat কমায়, কী সমাধান করে না এবং trade-off কী, বোঝাও।
- **No false certainty:** কোনো control-কে absolute protection বলো না।
- **Conceptual accuracy:** RFC, specification, browser behavior ও security guidance authoritative source দিয়ে যাচাই করো।

## 3. Narrative model

KenaKata একটি multi-tenant retail operations SaaS। রাফির একটি পোশাকের দোকান দিয়ে গল্প শুরু; পরে branch, employee, inventory, sales, Organization এবং external integration যুক্ত হয়।

- আরিফ: engineer; system design ও security decision নেয়।
- নীরা: product/business requirement আনে।
- রাফি: প্রথম customer; তার retail business-এর growth product evolution চালায়।

Conflict যেন requirement, business growth, engineering shortcut বা incident থেকে স্বাভাবিকভাবে আসে। শুধু security term ঢোকাতে অপ্রাসঙ্গিক attack scene বানিও না।

## 4. Chapter structure

[Chapter template](docs/chapter-template.md) default structure। প্রয়োজন অনুযায়ী section ছোট বা বড় করা যায়, কিন্তু story → problem → mechanism → threat/failure → design decision → trade-off-এর reasoning chain অক্ষুণ্ণ রাখো।

প্রতিটি chapter-এ:
- নির্দিষ্ট learning outcomes
- Problem ও threat model
- নতুন terminology-র প্রথম ব্যাখ্যা
- প্রাসঙ্গিক Mermaid flowchart বা sequence diagram
- গুরুত্বপূর্ণ failure path
- Security invariant ও trust boundary
- Solution-এর limitation ও trade-off
- Recap এবং পরের chapter-এর bridge

## 5. Diagrams and examples

[Code and diagram policy](docs/code-example-policy.md) অনুসরণ করো। Mermaid প্রধান visual tool। Runnable code, framework-specific setup বা hands-on lab এই series-এর scope নয়। ছোট illustrative HTTP/header/token example বা language-neutral pseudocode প্রয়োজন হলে ব্যবহার করা যায়।

Diagram paragraph-এর বিকল্প নয়। Diagram-এর আগে প্রশ্নটি বলো, পরে flow ব্যাখ্যা করো।

## 6. References

- Protocol claim-এর জন্য relevant RFC/specification দেখো।
- Browser behavior-এর জন্য browser/vendor documentation ব্যবহার করো।
- Security control-এর জন্য উপযুক্ত OWASP, NIST বা authoritative guidance ব্যবহার করো।
- OWASP/NIST-এর নাম শুধু citation হিসেবে রেখো না; কোন recommendation বা threat model-এর সঙ্গে reference প্রাসঙ্গিক তা বলো।
- Source version/date গুরুত্বপূর্ণ হলে উল্লেখ করো।
- যাচাই না করা claim-কে tested fact হিসেবে লিখবে না।

## 7. Review checklist

- [ ] Chapter timeline-এর সঠিক stage-এ?
- [ ] Story ও example canonical product model-এর সঙ্গে মেলে?
- [ ] Opening একটি বাস্তব business/engineering problem তৈরি করে?
- [ ] Learning outcomes নির্দিষ্ট?
- [ ] নতুন term আগে ব্যাখ্যা করা হয়েছে?
- [ ] Online/offline threat বা browser/server boundary প্রাসঙ্গিকভাবে আলাদা?
- [ ] Diagram actor, flow ও decision সঠিকভাবে দেখায়?
- [ ] Failure path, trust boundary ও invariant আছে?
- [ ] Authentication, authorization, tenant scope ও branch scope গুলিয়ে যায়নি?
- [ ] Solution-এর limitation ও trade-off ব্যাখ্যা করা হয়েছে?
- [ ] OWASP/NIST/RFC reference contextualized ও authoritative?
- [ ] অপ্রয়োজনীয় tool-specific detail বা hands-on exercise ঢোকেনি?
- [ ] পরের chapter-এর transition স্বাভাবিক?

## 8. Scope discipline

এই repository conceptual learning series। এটি framework tutorial, runnable lab collection বা production implementation guide নয়। Hands-on practice, setup instruction, executable attack simulation এবং tool installation section যোগ কোরো না।

কোনো change product premise, entity, role, feature timeline বা architecture বদলালে একই PR-এ canonical document, chapter index এবং affected chapter reference update করো।

## 9. Pull request

PR description-এ উল্লেখ করো:
- কোন chapter বা canonical document বদলেছে
- কোন learning outcome বা consistency issue address হয়েছে
- কোন RFC/specification/security reference যাচাই হয়েছে
- কোন related document update হয়েছে
- কী intentionally out of scope
