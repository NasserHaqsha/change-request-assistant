# Contract change request assistant

Nasser Al-Haqshah · Building Applications on Large Language Models, SDAIA Academy

**Status: in progress.** The last section of `project.ipynb` replaces this file with the final README and the real results.

## 1. Problem

Project managers in Saudi government entities ask to add work, cut work or extend a contract. The limit depends on the law that applies: tenders announced before the new procurement law starts stay under the previous one. Today they look up both laws by hand, and it is easy to use the wrong limit.

**Where the data comes from:** public legal texts (sources in `data/documents.json`). All requests are invented. Learning project, not legal advice.

## 2. Five example inputs

1. السلام عليكم، عقد التشغيل قيمته 5 مليون وطرحناه في مارس 2026، ونبي نزيد الكميات الموجودة بـ 700 ألف. يمشي؟
2. منافسه بنطرحها 1 فبراير 2027 بقيمة 5 ملايين، لو احتجنا بعدين نزيد البنود الحاليه 700 الف وش المطلوب
3. المقاول طالب تمديد 60 يوم لأن موقع العمل ما تسلمه منا إلا متأخر، المنافسة مطروحة بتاريخ 10/5/2025
4. ابي اضيف بند تدريب جديد ب 200 الف على العقد
5. contract 2M SAR, tender announced 15 Feb 2027. client wants a new dashboard module that was never in the scope, +250k. ok or not??
