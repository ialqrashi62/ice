# 17 — Migration Scripts Guide

## 1. نوعان مختلفان من "الهجرة" في هذا المشروع — لا تخلط بينهما

1. **هجرة هيكل قاعدة البيانات (Schema Migration)**: من Prisma migrations إلى نظام هجرة C++ (راجع `06_DATABASE_ERD_AND_MIGRATION.md`)
2. **هجرة البيانات الفعلية (Data Migration)**: نقل بيانات عميل حقيقي موجودة فعلاً في قاعدة postgres الأصلية إلى قاعدة النظام الجديد — هذا القسم يغطي هذه الحالة تحديداً

## 2. أدوات هجرة الـ Schema المقترحة لـ C++

استخدم أداة migration versioned بدل SQL يدوي متناثر:
- **Flyway** أو **golang-migrate** (رغم الاسم، تعمل مستقلة عن اللغة) أو أبسط: مجلد `db/migrations/001_init.sql`, `002_add_zatca_fields.sql` ... مع جدول `schema_migrations` يتتبع ما نُفِّذ فعلياً — نفس المبدأ الذي تستخدمه Prisma migrations حالياً.

## 3. خطوات هجرة البيانات الفعلية (إن وُجدت بيانات عميل حقيقية للترحيل)

```bash
# 1. تصدير من postgres الأصلي (يعمل بغض النظر عن لغة التطبيق المستهدف)
pg_dump -Fc --no-owner --no-acl -d namaweb_production > namaweb_backup.dump

# 2. استعادة في قاعدة بيانات النظام الجديد (إن كان القرار PostgreSQL أيضاً)
pg_restore -d namaweb_cpp_production namaweb_backup.dump

# 3. إن كان القرار SQLite (تطبيق single-user محلي)، يحتاج تحويل عبر أداة مثل pgloader
pgloader postgresql://user@host/namaweb_production sqlite:///namaweb_cpp.db
```

## 4. تحقق ما بعد الهجرة (إلزامي، ليس اختيارياً)

بعد أي هجرة بيانات فعلية:
- قارن عدد السجلات في كل جدول بين المصدر والهدف (643 جدول — استخدم سكربت آلي للمقارنة، لا يدوياً)
- قارن مجاميع الحقول المالية الحرجة تحديداً (مجموع أرصدة العملاء، مجموع القيود المحاسبية) — أي فرق ولو بسيط يعني خطأ في الهجرة يجب حله قبل المتابعة
- لا تحذف/تعطّل النظام الأصلي إلا بعد تأكيد كامل من صاحب البيانات
