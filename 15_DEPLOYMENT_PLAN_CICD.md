# 15 — Deployment Plan & CI/CD

## 1. ملاحظة مهمة: لا يوجد CI/CD في المشروع الأصلي

تم فحص مجلد `.github` في المشروع الأصلي — **لا يحتوي أي workflow** (لا GitHub Actions ولا أي أتمتة CI/CD موجودة فعلياً). أي CI/CD في النسخة الجديدة يُبنى من الصفر، وليس نقلاً من نظام موجود.

## 2. خط أنابيب CI/CD مقترح للمشروع C++ الجديد (GitHub Actions)

```yaml
# .github/workflows/build-and-test.yml (مثال أولي، يحتاج تخصيص فعلي)
name: Build & Test
on: [push, pull_request]
jobs:
  build:
    runs-on: windows-latest   # التطبيق الأصلي مبني لـ Windows (electron-builder --win)
    steps:
      - uses: actions/checkout@v4
      - name: Setup Qt
        uses: jurplel/install-qt-action@v4
        with:
          version: '6.7.*'
      - name: Configure CMake
        run: cmake -B build -DCMAKE_BUILD_TYPE=Release
      - name: Build
        run: cmake --build build --config Release
      - name: Run Tests
        run: ctest --test-dir build --output-on-failure
```

## 3. استراتيجية التوزيع (بناءً على أن الأصل موزَّع كـ Electron لـ Windows)

النظام الأصلي يستخدم `electron-builder --win` — أي أن الجمهور المستهدف حالياً Windows بشكل أساسي. للنسخة C++:
- استخدم **Qt Installer Framework** أو **NSIS** لإنتاج مثبّت Windows (.exe/.msi)
- إذا كان مطلوباً لاحقاً دعم macOS/Linux، Qt يدعم ذلك أصلاً بنفس الكود — لكن يحتاج بناء واختبار منفصل لكل منصة

## 4. بيئات التوزيع

| البيئة | الغرض |
|---|---|
| Development | جهاز المطور، قاعدة بيانات محلية تجريبية |
| Staging/QA | نسخة اختبار كاملة قبل الإطلاق، تُستخدم لاختبار الانحدار وتطابق النتائج مع النظام الأصلي |
| Production | النسخة الفعلية لدى العميل/المستخدم النهائي |

## 5. خطة الترحيل (Migration/Rollout) الموصى بها لعميل حقيقي يستخدم النظام الأصلي حالياً

**لا تُشغَّل نسخة C++ كبديل كامل فوري** لأي عميل يستخدم بيانات حقيقية — الخطة الآمنة:
1. تشغيل النسختين بالتوازي (Node.js الأصلي + C++ الجديد) لفترة اختبار
2. مقارنة النتائج يومياً على نفس البيانات (خصوصاً التقارير المالية) للتأكد من التطابق
3. الانتقال الكامل فقط بعد فترة تحقق كافية (أسابيع على الأقل للنطاق المالي)
