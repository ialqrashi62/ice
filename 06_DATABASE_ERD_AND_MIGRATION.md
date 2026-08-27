# 06 — Database ERD & Migration Strategy

## 1. مصدر الحقيقة

الملف `inventory/db_models.json` يحتوي **643 موديل حقيقي** مستخرج مباشرة من `prisma/schema.prisma` (12,695 سطر)، بكل الحقول (7,078 حقل) والعلاقات. هذا هو المرجع الوحيد — لا تُعِد اختراع أي جدول من الذاكرة.

بنية كل عنصر في `db_models.json`:
```json
{
  "model": "User",
  "field_count": 12,
  "relation_count": 25,
  "fields": [{"name": "id", "type": "Int"}, {"name": "username", "type": "String"}, ...],
  "relations": [{"name": "permissions", "type": "UserPermission[]"}, ...]
}
```

## 2. استراتيجية توليد ERD كامل (لا تُنشئه يدوياً لـ 643 جدول)

المشروع الأصلي فيه أصلاً مولّد ERD جاهز (`prisma-dbml-generator` في `schema.prisma` يُخرج لـ `docs/database/erd/schema.dbml`). الخطوات الموصى بها:

1. من المشروع الأصلي، شغّل: `npx prisma generate` لإنتاج `schema.dbml`
2. حوّل DBML إلى صورة/رسم عبر [dbdiagram.io](https://dbdiagram.io) أو أداة محلية
3. لا تحاول رسم كل الـ 643 جدول في مخطط واحد — قسّمها حسب النطاقات الـ 16 (كل نطاق ERD منفصل، تجد الجداول المرتبطة بكل نطاق عبر مطابقة أسماء الموديلات بالكلمات المفتاحية في كل `skill_XX.md`)

## 3. خطة الهجرة (Migration Plan) من Prisma إلى C++

| الخطوة | الأداة/الطريقة |
|---|---|
| 1. تصدير هيكل الجداول الحالي | `npx prisma migrate diff --from-empty --to-schema-datamodel prisma/schema.prisma --script > full_schema.sql` (من المشروع الأصلي) |
| 2. تنظيف الـ SQL الناتج | يحتاج مراجعة يدوية — Prisma تُخرج أسماء قيود (constraints) بصيغتها الخاصة |
| 3. توليد C++ POCO classes | إما يدوياً (Agent-DB في الحلقة) أو عبر أداة توليد كود من SQL schema |
| 4. تصدير البيانات الحالية (إن وجدت بيانات حقيقية للترحيل) | `pg_dump` من قاعدة postgres الأصلية → استيراد لقاعدة البيانات الجديدة (نفس المحرك إن كان القرار PostgreSQL) |

## 4. أنماط مهمة لاحظناها في الـ Schema (يجب المحافظة عليها في C++)

- **Multi-tenancy pattern**: أغلب الجداول الكبرى تحتوي حقل `branchId` أو ما يشابهه للفصل بين الفروع/المستأجرين — تأكد من ترحيل هذا المنطق كـ query filter إلزامي في كل Repository، وليس اختيارياً.
- **Audit fields**: `createdAt`, نمط `AuditLog` منفصل — حافظ على نفس مبدأ التتبع.
- **Soft delete / active flags**: حقول مثل `active: Boolean` بدل حذف فعلي — لا تستبدلها بـ `DELETE` حقيقي في C++.
- **Encrypted fields**: حقول مثل `totpSecretEncrypted`, `totpIv`, `totpAuthTag` تشير لتشفير AES على مستوى التطبيق (ليس فقط تشفير القرص) — يجب إعادة بناء نفس منطق التشفير/فك التشفير بمكتبة C++ مكافئة (مثل OpenSSL أو libsodium)، وعدم تخزين أي بيانات حساسة بنص صريح.

## 5. قاعدة عمل لكل نطاق

عند العمل على أي `skill_XX.md`، لا تحاول ترحيل كل 643 جدول — استخدم `domain_stats.json` للحصول على السياق، ثم افتح `db_models.json` وابحث فقط عن الموديلات التي أسماؤها تحتوي كلمات مرتبطة بنطاقك الحالي (مثال: نطاق المحاسبة → ابحث عن `Account`, `Invoice`, `Voucher`, `Tax`, `Treasury`, `Bank`, إلخ).
