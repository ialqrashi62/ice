# 05 — Architecture Document (الهيكل المعماري المستهدف)

## 1. القرارات المعمارية الأساسية (يجب تثبيتها قبل أي كود)

| القرار | الخيار الموصى به | البديل | السبب |
|---|---|---|---|
| إطار الواجهة | **Qt 6 (Widgets)** | Qt Quick/QML، wxWidgets | Widgets أنسب لتطبيقات جداول/فورمز كثيفة البيانات (ERP)؛ QML أفضل لواجهات لمسية حديثة (قد يناسب POS تحديداً) |
| قاعدة البيانات | **PostgreSQL عبر libpqxx** (يبقي التوافق مع بنية 643 موديل الحالية) | SQLite عبر SOCI (أبسط للتوزيع single-user) | القرار يعتمد على إجابة السؤال المفتوح #1 و#4 في `02_CONTEXT.md` |
| طبقة ORM/DB Mapping | **SOCI** أو **ODB** فوق libpqxx | SQL يدوي كامل | يقلل الكود المتكرر لـ 643 جدول |
| إدارة الحالة (State) | Qt Signals/Slots + طبقة Service منفصلة (لا منطق أعمال داخل الـ widgets) | — | فصل UI عن Business Logic إلزامي لسهولة الاختبار |
| التدويل (i18n) | Qt Linguist (.ts/.qm files) + دعم RTL كامل | نظام مفاتيح مخصص كالأصلي | راجع `10_I18N_TRANSLATION.md` |
| البناء (Build System) | CMake | qmake | CMake هو المعيار الحديث، يسهّل CI/CD |
| إدارة الاعتماديات | vcpkg أو Conan | — | لإدارة Qt, libpqxx, gtest, إلخ |

## 2. الطبقات المعمارية (Layered Architecture)

```
┌─────────────────────────────────────────────┐
│  Presentation Layer (Qt Widgets)             │  ← MainWindow, per-module widgets
│  - MainWindow, SidebarNavigator, PageWidgets │
├─────────────────────────────────────────────┤
│  Application/Service Layer (Business Logic)  │  ← يوازي src/app/api/*/route.ts الأصلي
│  - AccountingService, InventoryService, ...  │
│  - Validation, calculations, workflows       │
├─────────────────────────────────────────────┤
│  Data Access Layer (Repository Pattern)      │  ← يوازي Prisma queries
│  - UserRepository, InvoiceRepository, ...    │
├─────────────────────────────────────────────┤
│  Database Layer (PostgreSQL / libpqxx+SOCI)  │  ← يوازي schema.prisma (643 model)
└─────────────────────────────────────────────┘
```

**قاعدة صارمة:** لا يستدعي أي Widget قاعدة البيانات مباشرة. كل استدعاء يمر عبر Service → Repository → DB.

## 3. مطابقة المفاهيم (Concept Mapping) — Next.js/Prisma → C++/Qt

| النظام الأصلي | المكافئ في C++/Qt |
|---|---|
| `page.tsx` (شاشة) | `class XxxPageWidget : public QWidget` |
| `route.ts` (API endpoint) | `class XxxService { ... }` (دالة عامة تُستدعى مباشرة من الـ widget عبر signal/slot) |
| Prisma model | C++ struct/class (POCO) + جدول SQL مقابل |
| `<Button onClick={...}>` | `QPushButton` + `connect(button, &QPushButton::clicked, this, &Widget::onXxxClicked)` |
| `<Table>` / `@tanstack/react-table` | `QTableView` + `QAbstractTableModel` مخصص |
| `<DropdownMenu>` | `QMenu` / `QComboBox` |
| React state (`useState`) | أعضاء خاصة (private members) داخل كائن الـ Widget + Qt Signals عند التغيير |
| React Query (server state caching) | طبقة Cache بسيطة داخل الـ Repository (اختياري) |
| Middleware (auth check) | طبقة `AuthGuard` تُستدعى في بداية كل Service method |
| Server-Sent state / real-time (لو موجود في POS) | Qt Signals عبر Local Socket أو WebSocket client (لو يحتاج مزامنة بين أجهزة) |

## 4. هيكل المجلدات المقترح للمشروع الجديد

```
namaweb-cpp/
├── CMakeLists.txt
├── src/
│   ├── main.cpp
│   ├── ui/                    # widget واحد أو أكثر لكل نطاق (يطابق مجلدات skills/)
│   │   ├── core/
│   │   ├── accounting/
│   │   ├── sales/
│   │   ├── inventory/
│   │   ├── purchasing/
│   │   ├── pos/
│   │   ├── hr/
│   │   └── ...
│   ├── services/               # منطق الأعمال، يطابق api_routes.json
│   ├── repositories/           # وصول البيانات، يطابق db_models.json
│   ├── models/                 # POCOs، يطابق Prisma models
│   ├── i18n/                   # ملفات .ts/.qm للترجمة
│   └── common/                 # أدوات مشتركة (validation, formatting, logging)
├── db/
│   └── migrations/             # SQL migrations (راجع 06_DATABASE_ERD_AND_MIGRATION.md)
├── tests/
│   ├── unit/
│   └── integration/
└── resources/
    ├── icons/
    └── translations/
```

## 5. ما الذي لن يُنقل مباشرة (ويحتاج قراراً صريحاً)

- **Server Actions المعتمدة على بيئة Node (cron jobs, webhooks)** → تحتاج إعادة تصميم كخدمة خلفية منفصلة (مثلاً Windows Task Scheduler + exe صغير، أو خيط داخلي في التطبيق) وليست جزءاً طبيعياً من تطبيق Qt سطح مكتب.
- **وحدات الذكاء الاصطناعي (LangChain/Gemini)** → راجع القسم المخصص في `skill_11_ai_modules.md` والسؤال المفتوح #2 في `02_CONTEXT.md`.
- **البنية متعددة المستأجرين (Multi-tenant SaaS billing/licensing)** → إذا تحول التطبيق لنسخة single-tenant desktop، فموديول `ice`/`tenant`/`license`/`subscriptions` بأكمله قد يُستبعد أو يُبسّط جذرياً.
