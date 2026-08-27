# 07 — Backend / API Spec

## 1. مصدر الحقيقة

`inventory/api_routes.json` يحتوي **1,058 مسار حقيقي** مستخرج من `src/app/api/**/route.ts`، كل عنصر يحوي:
```json
{"path": "/api/accounting/banks", "methods": ["GET", "POST"], "file": "src/app/api/accounting/banks/route.ts"}
```

> ملاحظة: قائمة الـ `methods` مستخرجة من توقيعات الدوال (`export function GET/POST/...`) فقط — **لا تحتوي منطق الدالة نفسه**. لمعرفة المنطق الفعلي (التحقق، الحسابات، الاستدعاءات لقاعدة البيانات)، يجب فتح ملف `route.ts` المحدد المذكور في حقل `file` وقراءته مباشرة عند العمل على تلك الميزة تحديداً — لا تخمّن المنطق من اسم المسار فقط.

## 2. هل نحتاج REST API فعلياً في تطبيق C++ سطح مكتب؟

**غالباً لا** — إذا كان القرار (من `02_CONTEXT.md` سؤال #1) هو تطبيق single-tenant محلي، فكل "API route" في النظام الأصلي يتحول ببساطة لدالة C++ عادية داخل Service class، بدون طبقة HTTP:

```
Next.js:  POST /api/accounting/banks/route.ts  →  دالة تستقبل JSON body، تتحقق، تكتب DB، ترجع JSON
C++:      BankAccountService::createBankAccount(BankAccountDto dto) → bool/Result
```

**لكن** إذا كان القرار الإبقاء على بنية SaaS متعددة المستأجرين مع خادم مركزي (سؤال #1)، فستحتاج بناء REST API فعلي بـ C++ عبر مكتبة مثل **Drogon** أو **Pistache** أو **Crow**، وعندها كل مسار في `api_routes.json` يتحول لمسار مكافئ حرفياً.

## 3. توليد OpenAPI Spec من الكود الأصلي (بدل كتابته يدوياً لـ 1058 مسار)

النظام الأصلي فيه أصلاً سكربت جاهز: `scripts/generate-openapi.js` (أمر `npm run openapi` في package.json)، ويستخدم `@asteasolutions/zod-to-openapi` — أي أن مخططات Zod للتحقق من المدخلات موجودة فعلاً في الكود.

**الخطوة الموصى بها:** شغّل هذا السكربت على المشروع الأصلي أولاً (`npm run openapi`) لإنتاج ملف OpenAPI JSON/YAML كامل وحقيقي بدل أي محاولة لكتابته يدوياً أو تخمين شكل كل endpoint. هذا الملف الناتج سيصبح المرجع الدقيق لكل حقول input/output لكل مسار من الـ 1058.

## 4. تصنيف الأولوية لتحويل الـ API حسب النطاق

راجع جدول الأولويات في `00_MASTER_INDEX.md`. لكل نطاق، `domain_stats.json` يعطيك القائمة المفلترة من مسارات ذلك النطاق فقط تحت المفتاح `"apis"`.

## 5. نمط موحّد مقترح لكل C++ Service Method (لضمان الاتساق عبر 1058 دالة)

```cpp
struct ServiceResult {
    bool success;
    QString errorMessage;   // فارغ إذا success == true
    QVariant data;          // البيانات المُرجعة عند النجاح
};

class AccountingService {
public:
    ServiceResult createBankAccount(const BankAccountDto& dto);
    ServiceResult listBankAccounts(int branchId, int page, int pageSize);
    // ... يوازي كل GET/POST/PUT/DELETE في نفس المجلد الأصلي
};
```

هذا يوازي نمط `{ success, error, data }` الشائع في استجابات Next.js API routes الأصلية، ويسهّل على Agent-QA كتابة اختبارات موحدة.
