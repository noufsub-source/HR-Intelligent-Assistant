# HR INTELLIGENT ASSISTANT | مساعد الموارد البشرية الذكي

**Multi-Agent RAG System**

*Reliable Answers | Verified Sources | Specialized Agents*

- **Course:** Advanced Engineering of Agentic AI Systems
- **Team Members:** Nouf Al-Subaie, Lamia Al-Shahrani
- **Submission Date:** December 31, 2026

## Project Overview | نظرة عامة على المشروع

يهدف المشروع إلى تطوير مساعد ذكي للموارد البشرية يعتمد على بنية متعددة الوكلاء (Multi-Agent AI System)، لمعالجة استفسارات الموظفين والإجابة عنها بالاستناد إلى مواد اللوائح والأنظمة المعتمدة. يتعاون ثلاثة وكلاء متخصصين في فحص الاستفسارات، واسترجاع المعلومات، وتوليد الإجابات، ومراجعتها قبل تقديمها للمستخدم.

**الهدف (Project Objective):** تقديم إجابات دقيقة وموثقة تساعد الموظفين على الوصول إلى المعلومات التنظيمية بسهولة.

### Problem Definition | تعريف المشكلة

تواجه إدارات الموارد البشرية تحدياً يتمثل في تكرار استفسارات الموظفين حول الأنظمة واللوائح الوظيفية، ومن أبرزها:

- الإجازات وأنواعها وشروط استحقاقها.
- ساعات العمل والدوام.
- الحضور والانصراف.
- الحقوق والاستحقاقات الوظيفية.

وتكمن المشكلة في طول اللوائح وتعدد موادها، مما يجعل الوصول إلى المعلومة الصحيحة يستغرق وقتاً وجهداً من الموظفين وموظفي الموارد البشرية.

**Main Challenge:** How can employees access accurate regulatory information quickly and reliably?

### Proposed Solution | الحل المقترح

تطوير مساعد ذكي يعتمد على تقنية Retrieval-Augmented Generation (RAG) للبحث داخل قاعدة معرفة تحتوي على مواد اللوائح والأنظمة المعتمدة:

1. استقبال استفسار الموظف وفهمه.
2. البحث في قاعدة المعرفة.
3. استرجاع المواد التنظيمية ذات الصلة.
4. صياغة إجابة واضحة بالاعتماد على النصوص المسترجعة.
5. مراجعة الإجابة قبل عرضها للمستخدم.

**المبدأ الأساسي (Core Principle):** لا يقدم النظام معلومات غير مدعومة بالمصادر. وعند عدم العثور على مادة مناسبة، يوضح أنه لم يجد إجابة موثقة ضمن قاعدة المعرفة.

### Target Users | الفئة المستهدفة

- **Government Employees:** موظفو الجهات الحكومية الخاضعون لنظام الخدمة المدنية في المملكة العربية السعودية.
- **HR Departments:** موظفو إدارات الموارد البشرية المسؤولون عن تقديم التوضيحات المتعلقة باللوائح والإجراءات الوظيفية.

### Expected Outcomes | النتائج المتوقعة

- تقليل الوقت المستغرق في الإجابة عن الاستفسارات المتكررة.
- تسهيل الوصول إلى مواد اللوائح والأنظمة.
- تقديم إجابات موثقة وقابلة للتحقق.
- تقليل احتمالية تقديم معلومات غير مدعومة.
- تحسين تجربة الموظفين في الوصول إلى المعلومات.

### Scope | نطاق المشروع

> مشروع تعليمي يغطي 8 مواد من اللائحة (10، 11، 130، 141، 148، 150، 151، 152) عن الدوام والإجازات، ولا يغني عن الرجوع إلى اللائحة وإدارة الموارد البشرية.

## Project Structure | هيكل المشروع

```
.
├── HR_Intelligent_Assistant.ipynb   # العرض والكود والتجارب ومخرجاتها
└── README.md
```

## Architecture Diagram | رسم المعمارية

```mermaid
flowchart TB
    U([HR Employee]) --> UI[User Interface]
    UI --> SA["secure_ask()"]
    SA --> S1

    subgraph G[LangGraph Orchestrator]
        subgraph SEC[Security Agent]
            S1[Input Validation] --> S2[PII Masking]
            S2 --> S3[Prompt Injection Detection]
            S3 --> S4{Safety Classification}
        end
        S4 -- Safe --> A[Answer Agent]
        A --> R{Review Agent}
        R -- Needs Revision --> A
        S1 -- Invalid Input --> B[Block Request]
        S3 -- Threat --> B
        S4 -- Threat / Out of Scope --> B
    end

    A <--> K[(HR Knowledge Base<br/>HR Articles + Embedding Model + ChromaDB)]
    A <--> T[Leave Calculator]
    R -- Final Decision --> O[Output Sanitization]
    B --> O
    O --> F([Final HR Response])
    SA -.-> LOG[Security Event Logging]
    O -.-> LOG
```

الوكلاء الثلاثة يستخدمون النموذج اللغوي `openai/gpt-oss-20b` عبر Groq، والفحوص الأمنية الأربعة تُنفَّذ داخل `safety_agent()`.

## Workflow Diagram | رسم سير العمل

```mermaid
flowchart TD
    Q([السؤال]) --> S{وكيل الأمان}
    S -- تهديد أو مدخل غير صالح --> X([موقوف])
    S -- خارج النطاق --> Y([خارج النطاق])
    S -- آمن --> A[وكيل الإجابة:<br/>بحث في المواد وكتابة الجواب]
    A --> R{وكيل المراجعة}
    R -- لا أعرف --> N([غير موجود في المواد])
    R -- صحيح ومعه رقم المادة --> D([تمت الإجابة])
    R -- مرفوض في المحاولة الأولى --> A
    R -- مرفوض في المحاولة الثانية --> H([يحتاج موظف])
```

| الخطوة | الوصف |
|---|---|
| 01 — User Input | يستقبل النظام استفسار الموظف. |
| 02 — Security Validation | يفحص Security Agent السؤال ويتحقق من سلامته وصلاحيته. |
| 03 — Knowledge Retrieval | يبحث Answer Agent في قاعدة المعرفة باستخدام RAG. |
| 04 — Answer Generation | يصيغ Answer Agent الإجابة اعتماداً على النصوص المسترجعة. |
| 05 — Review & Reflection | يراجع Review Agent الإجابة، ويعيدها للتصحيح عند وجود خطأ، مع السماح بمحاولة واحدة. |
| 06 — Final Response | يعرض النظام الإجابة الموثقة مع مصدرها، أو يوضح عدم توفر أدلة كافية. |

## Agents and Their Roles | الوكلاء وأدوارهم

| الوكيل | الدالة | المسؤولية | القرار |
|---|---|---|---|
| Security Agent (وكيل الأمان) | `safety_agent()` | فحص المدخلات، وإخفاء البيانات الشخصية، واكتشاف محاولات Prompt Injection | آمن، أو موقوف، أو خارج النطاق |
| Answer Agent (وكيل الإجابة) | `answer_agent()` | البحث باستخدام RAG، واسترجاع أقرب 4 مواد، وصياغة الإجابة مع رقم المادة | متى يستخدم أداة حساب الإجازة |
| Review Agent (وكيل المراجعة) | `review_agent()` | التحقق من الإجابة ومصادرها، وإعادتها للتصحيح عند اكتشاف أخطاء | يعتمد الجواب، أو يعيده، أو يحيله إلى موظف |

- **الحالة المشتركة:** يتبادل الوكلاء المعلومات عبر `HRState`.
- **نمط التفكير (Reflection):** الجواب المرفوض يعود إلى وكيل الإجابة مع ملاحظة، مع السماح بمحاولة تصحيح واحدة.
- **الأداة:** `remaining_leave` تحسب المتبقي من الإجازة العادية لسنة واحدة (36 يوماً).

### Security & Monitoring | الأمان والمراقبة

- **Input Validation:** إيقاف السؤال الفارغ أو الأطول من 300 حرف.
- **PII Masking:** إخفاء البريد الإلكتروني وأرقام الجوال والهوية.
- **Prompt Injection Detection:** قواعد ثابتة، ثم تصنيف السؤال بالنموذج اللغوي.
- **Fail-Safe:** إيقاف الطلب إذا تعذر الفحص الأمني.
- **Output Sanitization:** إخفاء البيانات الحساسة من الجواب قبل عرضه في واجهة المحادثة.
- **Security Logging:** تسجيل وقت كل حدث أمني وحالته، دون نص السؤال.

## Technologies & AI Tools Used | التقنيات وأدوات الذكاء الاصطناعي

| التقنية | الاستخدام |
|---|---|
| Python / Google Colab | لغة البرمجة وبيئة التشغيل |
| ipywidgets | واجهة المحادثة ولوحة المراقبة |
| pandas | عرض تقارير الأمان |
| LangGraph | ربط الوكلاء ومسارات القرار |
| LangChain | بناء وكيل الإجابة والأداة |
| Groq — `openai/gpt-oss-20b` | النموذج اللغوي |
| Chroma | تخزين المواد والبحث فيها (RAG) |
| `intfloat/multilingual-e5-small` | تحويل النصوص إلى متجهات (Embeddings) |
| Claude | المساعدة في المراجعة والتوثيق وإضافة بعض نصوص المواد |

## Installation and Setup Instructions | التثبيت والإعداد

1. افتح `HR_Intelligent_Assistant.ipynb` في Google Colab.
2. أنشئ مفتاحاً من [Groq Console](https://console.groq.com/keys).
3. أضفه في **Secrets** داخل Colab باسم `GROQ_API_KEY`، وفعّل **Notebook access**.
4. لا تكتب المفتاح داخل الكود.

المكتبات تُثبَّت من الخطوة 1 في الدفتر:

```bash
pip install langchain langgraph langchain-groq langchain-community chromadb sentence-transformers
```

## How to Run the Project | طريقة التشغيل

1. اختر **Runtime > Run all**.
2. **Step 11:** اختر سؤالاً جاهزاً من القائمة، ثم اضغط زر الإرسال.
3. **Step 12:** تعمل 8 اختبارات أمان تلقائياً ويظهر ملخصها.
4. **واجهة المحادثة:** في آخر الدفتر، اكتب سؤالك في تبويب **HR Assistant**. وتظهر السجلات في تبويب **Security Monitor**.

ولتجربة سؤال من الكود:

```python
result = secure_ask("كم يوم إجازة الوفاة؟")
```

> الواجهات تفاعلية وتحتاج إلى تشغيل الدفتر في Google Colab. وإذا ظهرت رسالة «تعذر التحقق الأمني من الطلب»، فقد يكون السبب بلوغ حد الاستخدام في Groq.

## Future Improvements | التحسينات المستقبلية

- تغطية بقية مواد اللائحة.
- إخفاء أرقام الجوال بجميع صيغها، مثل المكتوبة بمسافات أو بمفتاح الدولة.
- توسيع اختبارات أعطال النموذج.
- قياس دقة الإجابات على مجموعة أسئلة أكبر.
- نقل الواجهة إلى تطبيق ويب مستقل.

## SDAIA Academy | أكاديمية سدايا

[GitHub Repository Link](https://github.com/SDAIAAcademy)
