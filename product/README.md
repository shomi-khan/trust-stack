# KenaKata product documents

এই directory-তে series-এর fictional business ও system-এর canonical context আছে। Chapter লেখার আগে এগুলো পড়বে। নতুন business rule বা feature যোগ হলে সংশ্লিষ্ট নথিও update করতে হবে।

| ফাইল | Source of truth |
| --- | --- |
| [product.md](product.md) | Product-এর উদ্দেশ্য, customer, capability ও sensitive operation |
| [characters.md](characters.md) | আরিফ, নীরা, রাফি এবং তাদের ভূমিকা |
| [domain-model.md](domain-model.md) | Entity, ownership, relationship, role ও authorization invariant |
| [timeline.md](timeline.md) | কোন chapter-এ কোন feature আগে থেকেই আছে |
| [architecture.md](architecture.md) | Final conceptual architecture ও trust boundary |

## Story premise

KenaKata একটি multi-tenant retail operations SaaS। রাফির একটি পোশাকের দোকান দিয়ে গল্প শুরু। ব্যবসা বাড়ে, branch ও employee বাড়ে, তারপর অন্য retail business-ও platform-এ আসে। নীরা business requirement আনে; আরিফ system design করে।

Business complexity গল্পের সাজসজ্জা নয়। Branch, Organization, employee, inventory, sale, refund এবং external integration প্রত্যেকটি Authentication, Authorization বা Web Security-র বাস্তব প্রশ্ন তৈরি করে।

## Consistency rules

- [timeline.md](timeline.md) নির্ধারণ করে chapter-এর সময় product-এ কোন feature আছে।
- [domain-model.md](domain-model.md) নির্ধারণ করে resource ownership, role ও scope।
- [architecture.md](architecture.md) final state; শুরু থেকেই এই architecture আছে বলে দেখানো যাবে না।
- Google sign-in এবং third-party application integration আলাদা flow।
- Human identity এবং machine identity আলাদা।
- Local assumption-কে canonical business rule বলে চালানো যাবে না।
