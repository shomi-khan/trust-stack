# Chapter template

এই template chapter-এর narrative ও reasoning flow ধারাবাহিক রাখার জন্য। সব section প্রতিটি chapter-এ একই দৈর্ঘ্যের হবে না। Topic অনুযায়ী section merge বা বাদ দেওয়া যাবে, কিন্তু মূল teaching journey অক্ষুণ্ণ রাখো।

## 1. Opening scene: business context

KenaKata-র কোন business stage-এ ঘটনা ঘটছে, তা পাঠককে বোঝাও। আরিফ, নীরা বা রাফির একটি নির্দিষ্ট requirement, decision বা incident দিয়ে শুরু করো। অপ্রয়োজনীয় নাটকীয়তা নয়; বাস্তব engineering problem তৈরি করো।

## 2. এই অধ্যায়ে কী বুঝবে

৩–৬টি নির্দিষ্ট learning outcome। Chapter শেষে পাঠক কী explain, distinguish বা reason করতে পারবে তা লেখো।

## 3. Problem: সহজ সমাধান কোথায় আটকে যায়?

আরিফের প্রথম approach দেখাও। কেন সেটি তখন reasonable মনে হয়েছিল, সেটাও বলো। তারপর কোন assumption ভাঙে এবং কী risk তৈরি হয়, ধাপে ধাপে দেখাও।

## 4. Mental model: concept-টি বোঝা

নতুন terminology প্রথম ব্যবহারের সময় সহজ ভাষায় ব্যাখ্যা করো। আগে থেকে না বোঝা term দিয়ে নতুন concept ব্যাখ্যা কোরো না। প্রয়োজনে ছোট analogy বা comparison table ব্যবহার করো।

## 5. Mechanism: system-এর ভিতরে কী ঘটে?

Request/response, actor, state transition বা decision-এর flow বোঝাও। Mermaid flowchart বা sequence diagram ব্যবহার করো। Diagram-এর আগে প্রশ্ন, পরে diagram-এর ব্যাখ্যা দাও।

## 6. Threat and failure paths

Attacker কী করতে পারে, কোন asset বা trust boundary ঝুঁকিতে, এবং control ব্যর্থ হলে কী ঘটে তা দেখাও। সব সম্ভাব্য edge case নয়; topic-এর গুরুত্বপূর্ণ failure path বেছে নাও।

## 7. Design decision and alternatives

সম্ভাব্য approach-গুলো তুলনা করো। কোন context-এ কোনটি যুক্তিযুক্ত, কোন constraint সিদ্ধান্ত বদলাতে পারে, তা ব্যাখ্যা করো। Universal best solution ঘোষণা কোরো না।

## 8. Limitations and trade-offs

Security benefit-এর পাশাপাশি usability, availability, latency, complexity, operational burden ও recovery-এর প্রভাব দেখাও। Control কী সমাধান করে না, সেটি স্পষ্ট করো।

## 9. Security invariants

১–৩টি সংক্ষিপ্ত rule লেখো, যা system-এ সবসময় সত্য থাকতে হবে। যেমন: অন্য Organization-এর resource ID জানলেই access পাওয়া যাবে না।

## 10. Recap and next chapter

মূল takeaway ৩–৫টি bullet-এ। পরের chapter-এর problem-এ স্বাভাবিক bridge দাও।

## Chapter metadata

প্রতিটি chapter-এর শুরুতে YAML frontmatter রাখো:

~~~yaml
---
chapter: 1
season: 1
title: "Chapter title"
status: draft
---
~~~

Status হবে `planned`, `draft`, `review` বা `published`। Index-এর status-এর সঙ্গে মিল রাখতে হবে।

## Chapter quality bar

- গল্পের ঘটনা product timeline-এর সঠিক stage-এ।
- Business problem ছাড়া concept হঠাৎ এসে পড়ে না।
- নতুন term আগে ব্যাখ্যা করা হয়েছে।
- Diagram, text ও security claim পরস্পরের সঙ্গে consistent।
- Authentication, authorization, tenant scope ও branch scope আলাদা রাখা হয়েছে।
- Reference কেবল নাম হিসেবে নয়, প্রাসঙ্গিক claim-এর পাশে ব্যাখ্যাসহ ব্যবহৃত।
- Hands-on lab, runnable code বা tool setup যোগ করা হয়নি।
