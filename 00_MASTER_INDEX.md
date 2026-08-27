# 00 — MASTER INDEX (نقطة الدخول الرئيسية)

هذه الحزمة (Blueprint) نتيجة استخراج آلي حقيقي من مشروع **Jumana Soft Plus** — نظام ERP/SaaS متكامل مبني بـ Next.js 16 + Prisma + PostgreSQL، بهدف إعادة بنائه كـ **تطبيق سطح مكتب مستقل بلغة C++ (Qt/wxWidgets)**.

> ⚠️ لأي ذكاء اصطناعي (AI Agent) سيقرأ هذه الحزمة: اتبع هذا الفهرس بالترتيب. لا تحاول قراءة كل الملفات دفعة واحدة — هذا مصمم خصيصاً لتقليل استهلاك التوكنز عبر تحميل ما تحتاجه فقط في كل مرحلة (راجع قسم "استراتيجية التوكنز" أسفل).

---

## 📊 حقائق المشروع (مستخرجة آلياً من الكود الفعلي، وليست تقديرات)

| المقياس | العدد |
|---|---|
| صفحات واجهة (UI Pages) | 570 |
| API Endpoints | 1,058 |
| جداول/موديلات قاعدة البيانات (Prisma models) | 643 |
| حقول قاعدة بيانات (total fields) | 7,078 |
| ملفات كود TS/TSX | 2,635 |
| عناصر قائمة تنقل (Menu Items) | 283 عبر 13 قسم |
| لغات واجهة مدعومة | 5 (عربي، إنجليزي، هندي، بنغالي، أردو) |
| نطاقات عمل (Domains) بعد التجميع | 16 |

**الخلاصة:** هذا ليس تطبيقاً صغيراً. هو بحجم منافس لأنظمة مثل Odoo / SAP Business One. أي خطة زمنية "بسيطة" لتحويله كامل بجلسة أو جلسات قليلة هي خطة غير واقعية. هذه الحزمة مصممة لمشروع تحويل تدريجي (incremental)، موديول بموديول، على مدى أسابيع/أشهر حسب حجم الفريق (بشري أو AI agents).

---

## 🗂️ ترتيب القراءة الموصى به

### المرحلة 0 — الفهم العام (اقرأها مرة واحدة، مرة كل مشروع)
1. `01_SYSTEM_PROMPT.md` — من أنت وقواعد عملك كـ AI agent على هذا المشروع
2. `02_CONTEXT.md` — خلفية المشروع، الستاك الأصلي، الستاك المستهدف
3. `05_ARCHITECTURE_DOCUMENT.md` — الهيكل المعماري المستهدف بـ C++/Qt

### المرحلة 1 — التخطيط والتنسيق (تُقرأ عند بدء كل جلسة عمل)
4. `03_WORKFLOW_ORCHESTRATION.md` — نظام العمل الآلي (Autopilot) والحلقات (Loop Engineering) وتوزيع الأدوار بين الوكلاء (Multi-Agent)
5. `04_LANGCHAIN_MULTI_AGENT.md` — كيف يُبنى تنسيق الوكلاء المتعددين عملياً (لو التنفيذ سيستخدم LangChain/LangGraph كطبقة تحكم خارج C++)

### المرحلة 2 — المرجعية التقنية (تُقرأ جزئياً/عند الحاجة فقط)
6. `06_DATABASE_ERD_AND_MIGRATION.md` + `inventory/db_models.json` (643 موديل)
7. `07_API_BACKEND_SPEC.md` + `inventory/api_routes.json` (1058 مسار)
8. `08_FRONTEND_UI_UX.md` + `inventory/menu_tree.json` + `inventory/pages.json`
9. `09_STYLE_GUIDE_DESIGN_SYSTEM.md`
10. `10_I18N_TRANSLATION.md`

### المرحلة 3 — التنفيذ الفعلي (skills/) — **هنا يبدأ العمل الحقيقي**
11. اختر نطاق عمل واحد فقط من `skills/skill_01` إلى `skill_16` حسب الأولوية في القسم أدناه
12. حمّل **دائماً معه** الملفين العابرين `skill_17_visual_design_system.md` و `skill_18_arabic_rtl_localization.md`
13. نفّذ حلقة التحويل الموصوفة داخل ملف الـ skill نفسه

### المرحلة 4 — الجودة والإطلاق (تُقرأ عند اقتراب الإطلاق، ليس من أول يوم)
13. `11_BUSINESS_FLOWS.md`
14. `12_USER_STORIES_ACCEPTANCE_CRITERIA.md`
15. `13_TEST_PLAN_AND_CASES.md`
16. `14_SECURITY_PLAN.md`
17. `15_DEPLOYMENT_PLAN_CICD.md`
18. `16_SAMPLE_DATA_SEEDERS.md`
19. `17_MIGRATION_SCRIPTS_GUIDE.md`
20. `18_USER_MANUAL_TEMPLATE.md`
21. `19_TRAINING_VIDEOS_SCRIPT_OUTLINE.md`
22. `20_LEGAL_COMPLIANCE_NOTES.md`

---

## 🎯 أولوية التنفيذ المقترحة للنطاقات (skills/)

مبنية على: (أ) الاعتماد المعماري (ماذا يحتاجه غيره)، (ب) الحجم، (ج) الأهمية التجارية:

| الترتيب | النطاق | السبب |
|---|---|---|
| 1 | `skill_01_core_platform_admin.md` | البنية التحتية (Auth, Tenants, Settings) — كل شيء آخر يعتمد عليه |
| 2 | `skill_02_accounting_finance_treasury.md` | أكبر نطاق (271 API) وقلب النظام المالي |
| 3 | `skill_05_inventory_warehouse_logistics.md` | يتقاطع مع المبيعات والمشتريات والتصنيع |
| 4 | `skill_03_sales_crm_marketing.md` | يعتمد على المخزون والمحاسبة |
| 5 | `skill_04_purchasing_procurement.md` | يعتمد على المخزون والمحاسبة |
| 6 | `skill_07_pos_restaurant_retail.md` | قد يكون الأولوية التجارية الفعلية — عدّل الترتيب حسب هدف العميل |
| 7 | `skill_08_hr_payroll.md` | مستقل نسبياً، يمكن تنفيذه بالتوازي |
| 8-11 | `skill_06`, `skill_09`, `skill_10`, `skill_12` | حسب الحاجة الفعلية |
| 12-16 | الباقي (AI، مستندات، قطاعات متخصصة، تكاملات، أرشيف) | أولوية منخفضة للنسخة الأولى (MVP) |

> 💡 **قرار عملي:** ابدأ بـ MVP يغطي فقط (Core + Accounting + Inventory + Sales + Purchasing) = حوالي 218 صفحة و 612 API من أصل 570/1058. هذا يمثل تطبيق ERP كامل وقابل للاستخدام قبل التوسع لبقية النطاقات.

---

## 💰 استراتيجية تقليل استهلاك التوكنز (كما طلب المستخدم)

1. **لا تُحمّل كل ملفات inventory/*.json دفعة واحدة.** كل ملف JSON فُلتر مسبقاً حسب النطاق في `inventory/domain_stats.json` — استخدم مفتاح النطاق فقط.
2. **لا تُعِد قراءة نفس ملف الـ skill أكثر من مرة في نفس الجلسة.**
3. **اعمل صفحة-بصفحة أو مجموعة صغيرة (3-5 صفحات مترابطة).** لا تطلب "حوّل كل نطاق المحاسبة الآن".
4. **استخدم `modules_summary.json` فقط للحصول على أرقام سريعة** بدل فتح `modules_full.json` الكامل (130 كيلوبايت).
5. **سجّل التقدم في ملف `PROGRESS.md`** (أنشئه بنفسك في مجلد العمل) بدل الاعتماد على الذاكرة السياقية للمحادثة — كل جلسة جديدة تبدأ بقراءة `PROGRESS.md` فقط، لا كل الحزمة من جديد.

---

## 📁 هيكل هذه الحزمة

```
CPP_ERP_Migration_Blueprint/
├── 00_MASTER_INDEX.md                     ← أنت هنا
├── 01_SYSTEM_PROMPT.md
├── 02_CONTEXT.md
├── 03_WORKFLOW_ORCHESTRATION.md           ← Autopilot + Multi-Agent + Loop Engineering
├── 04_LANGCHAIN_MULTI_AGENT.md
├── 05_ARCHITECTURE_DOCUMENT.md
├── 06_DATABASE_ERD_AND_MIGRATION.md
├── 07_API_BACKEND_SPEC.md
├── 08_FRONTEND_UI_UX.md
├── 09_STYLE_GUIDE_DESIGN_SYSTEM.md
├── 10_I18N_TRANSLATION.md
├── 11_BUSINESS_FLOWS.md
├── 12_USER_STORIES_ACCEPTANCE_CRITERIA.md
├── 13_TEST_PLAN_AND_CASES.md
├── 14_SECURITY_PLAN.md
├── 15_DEPLOYMENT_PLAN_CICD.md
├── 16_SAMPLE_DATA_SEEDERS.md
├── 17_MIGRATION_SCRIPTS_GUIDE.md
├── 18_USER_MANUAL_TEMPLATE.md
├── 19_TRAINING_VIDEOS_SCRIPT_OUTLINE.md
├── 20_LEGAL_COMPLIANCE_NOTES.md
├── inventory/                              ← بيانات خام مستخرجة آلياً (JSON)
│   ├── db_models.json                     (643 موديل، 7078 حقل)
│   ├── api_routes.json                    (1058 مسار)
│   ├── pages.json                         (570 صفحة)
│   ├── menu_tree.json                     (283 عنصر قائمة، 13 قسم)
│   ├── modules_summary.json               (193 موديول خام + إحصائيات)
│   ├── modules_full.json                  (تفاصيل كل موديول)
│   └── domain_stats.json                  (16 نطاق مجمّع + كل ما سبق مصفّى)
└── skills/                                 ← 18 ملف عمل فعلي
    ├── skill_01_core_platform_admin.md     ← 16 نطاق عمل (موديولات وظيفية)
    ├── skill_02_accounting_finance_treasury.md
    ├── ... (13 ملف نطاق إضافي)
    ├── skill_17_visual_design_system.md    ← 🎨 عابر لكل النطاقات (ألوان/خطوط/مكونات حقيقية)
    └── skill_18_arabic_rtl_localization.md ← 🇸🇦 عابر لكل النطاقات (عربي/RTL/ترميز/تشكيل)
```

> ⚠️ **الملفان 17 و18 ليسا نطاق عمل بل "طبقة جودة عابرة" (Cross-Cutting Concern):** يجب تحميلهما **مع** أي ملف نطاق آخر (01-16) عند بناء أي شاشة فعلية، وليس بدلاً عنه. مثال: عند العمل على `skill_02_accounting_finance_treasury.md`، حمّل معه أيضاً `skill_17` و`skill_18` لأن كل شاشة محاسبية تحتاج ألوان/خطوط صحيحة (17) ونصاً عربياً سليماً غير مكسور (18).
