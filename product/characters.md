# চরিত্র

নিয়মিত চরিত্র তিনজন: আরিফ, নীরা ও রাফি। গল্পের প্রতিটি security problem business decision, product requirement অথবা engineering trade-off থেকে আসবে। নতুন recurring character যোগ করলে এই নথি, timeline এবং প্রভাবিত chapter update করতে হবে।

## আরিফ

আরিফ KenaKata-র backend-focused software engineer। সে system-এর প্রথম সংস্করণ তৈরি করে এবং product বড় হওয়ার সঙ্গে architecture-ও বদলায়।

সে programming জানে, কিন্তু শুরুতে security mental model অসম্পূর্ণ। Feature আগে কাজ করাতে চায়। তার প্রথম design happy path-এ ঠিক থাকলেও attacker, legacy behavior, business boundary বা operational failure বিবেচনা করে না।

তার ভুলগুলোকে বোকামি হিসেবে দেখানো হবে না। এগুলো বাস্তব engineering pressure: সময়, complexity, product requirement ও অসম্পূর্ণ threat model থেকে আসে।

## নীরা

নীরা KenaKata-র product manager এবং business analyst। সে customer ও business-এর প্রয়োজন বোঝে, requirement স্পষ্ট করে এবং নতুন capability-র প্রস্তাব আনে।

তার requirement-গুলো security problem-এর স্বাভাবিক উৎস:

> “রাফির ব্যবসায় নতুন branch খুলেছে। প্রতিটি branch-এর employee যেন নিজের কাজ করতে পারে।”

> “Owner যেন mobile থেকে সব sales দেখতে পারে, কিন্তু employee যেন অন্য branch-এর data না দেখে।”

> “একটি inventory application-কে KenaKata-র সঙ্গে connect করতে হবে।”

> “Refund approve করার আগে আবার পরিচয় যাচাই করা উচিত।”

নীরা security control নির্ধারণ করে না। সে business outcome ও constraint দেয়; আরিফের কাজ সেগুলোকে নিরাপদ system design-এ রূপ দেওয়া।

## রাফি

রাফি KenaKata-র প্রথম customer। সে একটি পোশাকের দোকান দিয়ে শুরু করে। ব্যবসা বাড়ার সঙ্গে একাধিক branch, employee, supplier এবং বেশি transaction হয়।

রাফির business growth-ই product evolution-এর anchor। তার দোকান প্রথমে single-tenant application-এর একমাত্র business। পরে সেটি KenaKata-র একটি Organization হয়। অন্য retail business-ও platform-এ যুক্ত হয়।

## অন্যান্য মানুষ

Chapter-এ প্রয়োজন অনুযায়ী employee, customer, supplier বা external application-এর প্রতিনিধি আসতে পারে। প্রত্যেককে recurring character বানানোর দরকার নেই। কোনো নতুন চরিত্রের স্থায়ী ভূমিকা থাকলে canonical নথি update করো।
