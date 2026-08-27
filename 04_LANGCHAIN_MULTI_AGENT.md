# 04 — LangChain / Multi-Agent Chaining (طبقة التحكم الخارجية)

> ملاحظة مهمة: هذا الملف يصف كيف تُبنى طبقة **تنسيق خارجية** (خارج C++ نفسه) تدير عملية التحويل باستخدام LangChain/LangGraph — هذا اختياري ومفيد إذا كان التنفيذ يعتمد على عدة نماذج ذكاء اصطناعي تعمل شبه آلياً. إذا كان التنفيذ عبر جلسات محادثة يدوية (أنت تعطي الأوامر يدوياً لكل خطوة)، يمكنك تجاهل هذا الملف والاكتفاء بـ `03_WORKFLOW_ORCHESTRATION.md`.

## 1. لماذا LangChain هنا رغم أن الهدف C++؟

النظام الأصلي نفسه يستخدم LangChain (`@langchain/core`, `@langchain/google-genai`) لوحدات الذكاء الاصطناعي فيه (Copilot، CFO، RAG). لكن استخدامنا هنا **مختلف تماماً**: نستخدم LangChain/LangGraph كـ **أداة إدارة مشروع التحويل نفسه** (meta-tool)، وليس كجزء من التطبيق النهائي بـ C++.

## 2. تصميم السلسلة (Chain) المقترح

```python
# مخطط مفاهيمي (pseudocode) — يُبنى فعلياً بلغة Python باستخدام LangGraph

from langgraph.graph import StateGraph

class MigrationState(TypedDict):
    current_domain: str        # مثال: "02_accounting_finance_treasury"
    current_page: str          # مثال: "/accounting/banks"
    db_models_context: str     # مقتطف مفلتر من db_models.json فقط
    api_route_context: str     # مقتطف مفلتر من api_routes.json فقط
    generated_cpp_ui: str
    generated_cpp_logic: str
    test_result: str
    retry_count: int

graph = StateGraph(MigrationState)

graph.add_node("orchestrator", pick_next_page_node)
graph.add_node("agent_db",     generate_db_schema_node)
graph.add_node("agent_ui",     generate_qt_widget_node)
graph.add_node("agent_biz",    generate_business_logic_node)
graph.add_node("agent_qa",     run_unit_tests_node)
graph.add_node("agent_doc",    update_progress_node)

graph.add_edge("orchestrator", "agent_db")
graph.add_edge("agent_db", "agent_ui")
graph.add_edge("agent_ui", "agent_biz")
graph.add_edge("agent_biz", "agent_qa")

graph.add_conditional_edges(
    "agent_qa",
    lambda state: "retry" if (state["test_result"] == "fail" and state["retry_count"] < 3) else "done",
    {"retry": "agent_biz", "done": "agent_doc"}
)

graph.add_edge("agent_doc", "orchestrator")  # الحلقة تكمل للصفحة التالية
```

## 3. حقن السياق بكفاءة (Context Injection) — لتقليل التوكنز

كل عقدة (node) يجب أن تستقبل **فقط** الجزء المطلوب من ملفات `inventory/`، عبر فلترة برمجية قبل الاستدعاء:

```python
import json

def get_context_for_page(domain_key: str, page_path: str) -> dict:
    domain_stats = json.load(open("inventory/domain_stats.json", encoding="utf-8"))
    domain = domain_stats[domain_key]

    matching_apis = [a for a in domain["apis"] if page_path.strip("/").split("/")[0] in a["path"]]

    return {
        "menu_items": domain["menu_items"],
        "relevant_apis": matching_apis,
        # لا تُمرر db_models.json كاملاً — فلتر بالاسم أولاً
    }
```

## 4. متى تستخدم نموذج أرخص/أسرع مقابل نموذج أقوى

| المهمة | النموذج المقترح | السبب |
|---|---|---|
| استخراج/تلخيص صفحة واحدة (Agent-UI, Agent-DB) | نموذج صغير/سريع (Haiku أو مكافئ) | مهمة ميكانيكية متكررة، لا تحتاج استدلال عميق |
| تصميم منطق أعمال حسابي/ضريبي (Agent-Biz للنطاق المالي) | نموذج قوي (Sonnet/Opus أو مكافئ) | يحتاج دقة واستدلال منطقي عالي |
| مراجعة نهائية/قرارات معمارية (Orchestrator) | نموذج قوي | قرارات لها أثر طويل المدى |

هذا التوزيع (استخدام نموذج رخيص للمهام الميكانيكية) هو الوسيلة العملية الحقيقية لتقليل التكلفة/التوكنز عبر آلاف الصفحات، أكثر من أي حيلة أخرى.

## 5. بديل مبسّط بدون LangGraph

إذا لم تُرد بناء بنية تقنية منفصلة، يمكن محاكاة نفس التسلسل يدوياً داخل محادثة واحدة مع أي نموذج، بترتيب واضح للعناوين كما في `03_WORKFLOW_ORCHESTRATION.md` قسم 3 — النتيجة العملية متقاربة، لكن بدون أتمتة كاملة بين الجلسات.
