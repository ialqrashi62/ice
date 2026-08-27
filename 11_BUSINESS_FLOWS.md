# 11 — Business Flows

## 1. منهجية استخراج تدفقات العمل (لا تُخمَّن، تُستخرج من الكود)

تدفقات العمل الحقيقية (مثل: دورة الشراء الكاملة من طلب الشراء حتى الدفع) موزعة عبر عدة API routes وموديلات DB مترابطة. لا يمكن استخراجها بدقة من الأسماء فقط — يجب تتبع سلسلة الحالات (status enum) داخل كل موديل ذي علاقة.

### خطوات الاستخراج الموصى بها لكل تدفق (يُنفَّذ Agent-Biz لحظة العمل على النطاق):

1. افتح موديل DB الرئيسي في `db_models.json` (مثال: `PurchaseOrder`) وابحث عن حقل `status` أو `state`
2. ابحث في الكود الأصلي (`grep -rn "PurchaseOrderStatus\|enum.*Status" src/`) عن تعريف القيم الممكنة للحالة
3. تتبّع كل API route الذي يُحدّث هذا الحقل (`grep -rn "status:" src/app/api/purchase*`) لمعرفة الانتقالات المسموحة بين الحالات
4. ارسم مخطط State Machine فعلي بناءً على ما وجدته، وليس افتراضات عامة عن "كيف تعمل المشتريات عادة"

## 2. تدفقات معروفة يُرجَّح وجودها (بناءً على أسماء الموديولات — تحتاج تأكيد فعلي وليست نهائية)

هذه قائمة استرشادية فقط بناءً على أسماء الموديولات المستخرجة (`purchase-orders`, `approvals`, `grn`, إلخ) — **يجب تأكيد كل خطوة من الكود الفعلي قبل الاعتماد عليها**:

- **دورة المشتريات المرجّحة:** طلب شراء (Requisition) → موافقة (Approval) → أمر شراء (PO) → عرض أسعار موردين (RFQ) اختياري → استلام بضاعة (GRN) → فاتورة شراء → دفع
- **دورة المبيعات المرجّحة:** عرض سعر (Quotation) → أمر بيع (Sales Order) → مذكرة تسليم (Delivery Note) → فاتورة مبيعات → سند قبض
- **دورة الموافقات (Approval Workflow):** موديل `ApprovalRule` + `ApprovalRequest` + `ApprovalStep` (ظاهرة في علاقات موديل `User`) تشير لنظام موافقات متعدد المراحل قابل للتهيئة — هذا نمط عام يُستخدم عبر عدة نطاقات (مشتريات، مصروفات، إجازات) وليس فقط المشتريات.

## 3. تحويل التدفق إلى C++ State Machine

```cpp
enum class PurchaseOrderStatus {
    Draft, PendingApproval, Approved, Rejected,
    PartiallyReceived, FullyReceived, Invoiced, Closed
};

class PurchaseOrderWorkflow {
public:
    bool canTransition(PurchaseOrderStatus from, PurchaseOrderStatus to) const;
    ServiceResult transition(int orderId, PurchaseOrderStatus to, int userId);
private:
    // جدول انتقالات صريح — يُبنى من الـ enum الفعلي المكتشف في الكود الأصلي
    static const QMap<PurchaseOrderStatus, QSet<PurchaseOrderStatus>> allowedTransitions;
};
```

استخدم هذا النمط (enum صريح + جدول انتقالات) لكل تدفق عمل يحتوي حالة (status)، بدل شروط `if/else` متناثرة عبر الكود — هذا يسهّل جداً كتابة اختبارات الوحدة (Agent-QA يختبر كل انتقال ممكن وغير ممكن بشكل منهجي).
