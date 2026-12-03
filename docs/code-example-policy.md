# উদাহরণ ও Diagram লেখার নীতি

এই সিরিজের লক্ষ্য Authentication, Authorization এবং Web Security নিয়ে পাঠকের reasoning তৈরি করা। কোনো নির্দিষ্ট programming language শেখানো, runnable implementation বা hands-on practice দেওয়া এই সিরিজের লক্ষ্য নয়।

## মূল নীতি

1. **Language-specific runnable code নয়।** Go বা অন্য ভাষার implementation snippet, executable attack code, lab setup বা tool installation walkthrough যোগ করবে না। পুরোনো chapter-এর code rewrite-এর সময় concept-focused explanation, diagram বা ছোট illustrative example দিয়ে প্রতিস্থাপন করবে।
2. **Mermaid প্রধান visual tool।** Process ও security decision-এর জন্য flowchart; actor-দের request/response বা token exchange-এর জন্য sequence diagram।
3. **Pseudocode কেবল প্রয়োজন হলে।** Diagram-এ logic পরিষ্কার না হলে অল্প language-neutral pseudocode ব্যবহার করা যায়।
4. **Diagram implementation নয়।** Diagram ধারণা শেখায়; production-ready implementation বোঝায় না।
5. **Failure path দেখাও।** Validation, authorization, expiry, revocation বা recovery ব্যর্থ হলে কী হয়, প্রাসঙ্গিক জায়গায় দেখাতে হবে।
6. **Security invariant স্পষ্ট করো।** Diagram-এর পাশে ১–৩টি বাক্যে system-এর অপরিবর্তনীয় security rule লেখো।
7. **Authoritative reference ব্যবহার করো।** RFC, official standard, browser/vendor documentation এবং উপযুক্ত security guidance দিয়ে claim যাচাই করো।

## কোন ক্ষেত্রে কী ব্যবহার করবে?

| শেখানোর প্রয়োজন | পছন্দের মাধ্যম |
| --- | --- |
| Login, logout, session lifecycle, permission decision | Mermaid flowchart |
| Browser, application server, authorization server-এর interaction | Mermaid sequence diagram |
| Threat ও design trade-off | Comparison table; দরকার হলে flowchart |
| অপরিহার্য decision logic | অল্প language-neutral pseudocode |
| HTTP request/response, header, cookie বা token structure | ছোট illustrative example; runnable code নয় |
| Tool/library configuration | সাধারণত বাদ; core security property বোঝাতে একান্ত দরকার হলে সীমিত context |

## Diagram লেখার নিয়ম

- Diagram-এর আগে পাঠক কোন প্রশ্নের উত্তর খুঁজবে, বলো।
- Node ও arrow-এ নির্দিষ্ট label ব্যবহার করো।
- Decision node-এর প্রতিটি branch-এর ফলাফল স্পষ্ট করো।
- Trust boundary, actor ও data flow গুরুত্বপূর্ণ হলে দেখাও।
- Success path-এর পাশাপাশি গুরুত্বপূর্ণ failure path দেখাও।
- Diagram-এর পরে সেটি কী শেখায়, কী দেখায় না এবং trade-off কী, ব্যাখ্যা করো।
- Diagram render না হলেও মূল ব্যাখ্যা যেন বোঝা যায়।

## Theory-তে থাকা, tool-specific rabbit hole এড়ানো

প্রতিটি section-এর আগে জিজ্ঞেস করো: পাঠক কোন security concept শিখবে?

- **Problem:** কী সমস্যা হচ্ছে এবং কেন?
- **Mechanism:** control কীভাবে সমস্যাটি কমায়?
- **Boundary:** এটি কী সমাধান করে না?
- **Threat:** কোন attack বা failure mode এখনও গুরুত্বপূর্ণ?
- **Trade-off:** UX, performance, availability বা complexity-তে কী দাম দিতে হয়?
- **Engineering decision:** বাস্তব architecture-এ engineer কোন সিদ্ধান্ত নিতে পারবে?

কোনো tool-specific detail কেবল ভুল security assumption ঠেকাতে বা core mechanism বোঝাতে সত্যিই দরকার হলে রাখো। বিস্তারিত reference-এ পাঠানো যেতে পারে।

## Chapter review checklist

- [ ] Example কি core security concept শেখায়?
- [ ] Diagram কি logic আরও পরিষ্কার করে?
- [ ] গুরুত্বপূর্ণ failure path ও trust boundary দেখানো হয়েছে?
- [ ] Security invariant স্পষ্ট?
- [ ] Tool-specific detail বাদ দিলেও core theory বোঝা যায়?
- [ ] কোনো algorithm বা parameter-কে universal rule হিসেবে দেখানো হয়নি?
- [ ] Diagram থেকে ভুল security assumption তৈরি হয় না?
- [ ] Example-কে production-ready বলে ভুল বোঝার সুযোগ নেই?
- [ ] Protocol claim authoritative source দিয়ে যাচাই করা হয়েছে?
- [ ] Hands-on practice, runnable code বা tool setup ঢোকেনি?
