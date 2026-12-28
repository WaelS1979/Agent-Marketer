<div align="center" dir="rtl">

<img src="docs/assets/agent-marketer-hero.jpg" alt="Agent-Marketer — إطار تشغيل لوكلاء التسويق" width="100%"/>

# إطار تشغيل وكلاء التسويق — `Agent-Marketer v0.19.0`
### إطار تشغيل مفتوح المصدر لوكلاء التسويق

**مهارات تسويقية قابلة لإعادة الاستخدام وأدوات Runtime محلية ومسارات مزودين وضوابط تشغيل لوكلاء البرمجة.**

[![Version](https://img.shields.io/badge/Version-v0.19.0-6D28D9?style=for-the-badge)](VERSION)
[![License](https://img.shields.io/badge/License-AGPL--3.0%20%7C%20Commercial-DC2626?style=for-the-badge)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](pyproject.toml)
[![MCP Ready](https://img.shields.io/badge/MCP-Google%20Ads%20%7C%20Meta%20%7C%20Pipeboard%20%7C%20Adspirer-0284C7?style=for-the-badge)](tools/google_ads/tools_config.yaml)
[![Video Studio](https://img.shields.io/badge/Studio-Remotion%20%7C%20FFmpeg%20%7C%20Veo-0F766E?style=for-the-badge)](docs/content-and-cro/video-studio.ar.md)
[![RTL Ready](https://img.shields.io/badge/RTL-العربية%20%26%20English-4F46E5?style=for-the-badge)](README.md)

[ English ](README.md) • [ العربية ](README.ar.md) • [ بوابة التوثيق الكاملة ](https://alwkala-digital-labs.github.io/Agent-Marketer/ar/) • [ مجتمع النقاشات ](https://github.com/Alwkala-Digital-Labs/Agent-Marketer/discussions) • [ الدعم ](SUPPORT.md)

</div>

---

> [!NOTE]
> **Agent-Marketer هو إطار التشغيل المحيط بوكيلك التسويقي.**
> يربط وكلاء مثل Codex وClaude Code بمهارات تسويقية وأدوات Runtime محلية عبر MCP وCLI وPython SDK وHTTP/OpenAPI. استخدمه لمسارات محددة في SEO والتنقيب عن شركات B2B وتحليل الحملات وإعداد التقارير، مع حدود واضحة بين الأدوات المحلية والمزودين الخارجيين والإجراءات التي تتطلب موافقة بشرية.

---

<div dir="rtl">

## لماذا Agent-Marketer؟

| لمشغلي التسويق والوكالات | لمطوري الوكلاء | للمساهمين |
|---|---|---|
| **مسارات عمل قابلة للتكرار**: استخدم أدلة لـSEO والتنقيب ومراجعة الحملات والتقارير. يتطلب وصول الحسابات موصلاً خارجياً معدّاً على حدة. | **Runtime واحد ومضيفون متعددون**: اربط عبر MCP أو CLI أو Python SDK أو HTTP/OpenAPI دون نسخ منطق التسويق لكل وكيل. | **وسّع طبقة واحدة في كل مرة**: أضف مهارة أو قدرة Runtime حتمية أو محول مزود أو حزمة مضيف وفق حدود المساهمة الموثقة. |
| **راجع قبل التنفيذ**: ميّز النتائج المرتبطة بالمصادر والتوصيات عن الإجراءات التي تحتاج وصول المزود وموافقة المستخدم. | **حدود قدرات واضحة**: اكتشف الأدوات ومخططاتها وآثارها ومزوديها المدعومين دون الإيحاء بوصول حي غير متاح. | **توثيق ثنائي اللغة وقابل للتحقق**: اتبع المعمارية والأمثلة الاصطناعية وبوابات التحقق وإرشادات الإصدار. |

---

## قدرات إطار تشغيل وكلاء التسويق

### 1. تسويق الأداء وإدارة الحملات (`Google Ads` و`Meta Ads`)
- **التكامل الرسمي مع Google Ads MCP (`googleads/google-ads-mcp` `v0.0.6`)**: استعلامات GAQL مهيكلة عبر [`tools/google_ads/gaql_library.yaml`](tools/google_ads/gaql_library.yaml)، فحص حقول الموارد (`metadata_get_resource_metadata`)، اكتشاف الحسابات والـ MCC، وإدارة الأصول والتصنيفات عبر آلية **Propose & Confirm** المحكومة بملف [`tools/google_ads/tools_config.yaml`](tools/google_ads/tools_config.yaml).
- **موصل Pipeboard All Ads MCP (`https://ads.mcp.pipeboard.co/`)**: موصل OAuth اختياري يعرض أدوات Google Ads وMeta Ads وGA4 وSearch Console المتاحة لديه. يعتمد الوصول والكتابة على نطاقات المزود وإعداد الحساب والخطة الحالية وبوابات الموافقة؛ ولا يتحكم Agent-Marketer في توفر الموصل أو حصصه.
- **طبقة التحليل القرائي (`Adspirer`)**: فحص أسعار النقرات وحجم البحث من `Keyword Planner`، ترجمة المعرفات الجغرافية (`geoTargetConstants`)، تقييم صحة تتبع التحويلات (`A–F`)، كشف الهدر الإعلاني، وتحليل حملات وإعلانات ومواضع ميتا مع الحفاظ على حصة الاستدعاءات.
- **جسر `Google Ads Editor v2.14.2`**: توليد ملفات CSV متكاملة ومحققة الأحرف برمجياً (15 عنوان RSA، 4 أوصاف، روابط أقسام، مزايا، كلمات `Exact/Phrase`، وقوائم سلبية) مع إغلاق `AI Max` وتأكيد `EU political ads = No` ووضع الجمهور `Observation`.
- **تحسين قائم على البيانات الفعلية**: تفكيك تكلفة بدء المحادثة والرد والعميل المؤهل في ميتا دون جمع الأحداث المتداخلة، قياس قمع الفيديو (`25% -> 50% -> 75% -> 100%`)، كشف الإجهاد الإعلاني، وقواعد الإيقاف والتوسيع (`+20% / 48h`).

### 2. التنقيب عن العملاء واستخبارات الأسواق (`B2B Intelligence`)
- **خط التنقيب المتكرر (`tools/prospect_pipeline.py`)**: دورة حياة موثقة في قاعدة `SQLite` (`اكتشاف ← حفظ الأدلة ← توحيد ← منع التكرار ← تحقق ← إثراء ← تقييم ← تصدير`) وفق [`tools/PROSPECT_PIPELINE.md`](tools/PROSPECT_PIPELINE.md).
- **اكتشاف متدرج من الويب العام (`tools/discover_prospects.py`)**: يستخدم أدوات البحث/المتصفح المهيأة مثل Camoufox أو Playwright أو بديل DuckDuckGo لأبحاث الأعمال العامة، مع احترام ضوابط الوصول وعدم تجاوز المصادقة أو CAPTCHA.
- **التحقق من القنوات والبريد (`tools/scout/`)**: استخراج الحسابات الرسمية للشركات عبر المنصات الاجتماعية وفحص صلاحية البريد الإلكتروني عبر `DNS / SMTP`.
- **الزحف والاستخراج الذكي (`crawl4ai` و`scrapegraphai` عبر `requirements.txt`)**: تحويل صفحات الويب إلى Markdown نظيف واستخراج الأسعار والكيانات محلياً عبر `llama-cpp`.

### 3. لوحة التحكم المحلية والتكامل مع الـ CRM
- **لوحة التنقيب المحلية (`web/app.py`)**: واجهة FastAPI عربية RTL (`http://127.0.0.1:8000`) لتصفية النتائج حسب الدولة والفئة والحالة وتصدير CSV.
- **ملفات استيراد CRM (`tools/export_crm.py`)**: توليد CSV بصيغ HubSpot وZoho وSalesforce وGoogle Contacts لمراجعتها واستيرادها يدوياً؛ لا تمثل مزامنة حية عبر API. تبقى مخرجات التشغيل في `data/` مستبعدة من Git.

### 4. هندسة التقارير والمستندات التنفيذية (`QAHERA-PRINT-001` و`doc-craft`)
- **قالب التقارير التنفيذية [`tools/google_ads/qahera_report_template.html`](tools/google_ads/qahera_report_template.html)**: صفحات `A4` قياسية (`210mm × 297mm`)، غلاف داكن بفهرس `2×2`، خطوط `Alexandria / Cairo / Inter`، عزل ثنائي الاتجاه بـ `<bdi>`، أيقونات `SVG` خالية من الإيموجي، وشريط طباعة عائم.
- **محرك المستندات المتعدد (`tools/doc-craft/`)**: توليد متزامن لتقارير `PDF` و`HTML` و`DOCX` وعروض `PPTX` (16:9).

### 5. محرك الذكاء الاصطناعي ولوحة التحكم الموحّدة `FastAPI + HTMX` (`v0.17.0`+)
- **محرك `AIEngine` الموحّد ([`src/agent_marketer/ai/`](src/agent_marketer/ai/__init__.py)، [`docs/architecture/ai-engine.ar.md`](docs/architecture/ai-engine.ar.md))**: محولات `Gemini` و`OpenAI` و`LlamaCpp` مع توجيه `ProviderRouter` بالتبديل التلقائي (`AI_PROVIDER_ORDER`) وقاطع دائرة وسجل `ai_request_log` وحلقة `AgentLoop` مع أمر `agent-marketer ai health`.
- **محفظة `TokenVault` المشفرة وجسر OAuth ([`meta_token_vault.py`](src/agent_marketer/integrations/meta_token_vault.py)، [`tools/oauth_bridge/callback.php`](tools/oauth_bridge/callback.php))**: تخزين مشفّر بـ `Fernet` لبيانات اعتماد `meta` و`google_ads` مع توقيع `appsecret_proof` ومسارات `/auth/{meta,google}/*` وجسر PHP بدون تخزين.
- **لوحة التحكم الموحّدة `FastAPI + HTMX` ([`web/htmx/`](web/htmx_routes.py)، [`docs/architecture/htmx-dashboard.ar.md`](docs/architecture/htmx-dashboard.ar.md))**: واجهة عربية RTL / وضع داكن على `/ui` تضم 13 وحدة HTMX (`overview`, `accounts`, `campaigns`, `google_ads`, `google_builder`, `publishing`, `video_studio`, `settings`) مع الفرز والبحث وتخصيص الأعمدة وضابط `run=1` وحماية `AGENT_MARKETER_UI_TOKEN` و6+1 تبويبات إعدادات (`general`, `ai`, `integrations`, `video`, `google`, `meta`, `doctor`).
- **استوديو `Google Ads CSV` ثنائي النمط ([`google_ads_builder.py`](src/agent_marketer/modules/google_ads_builder.py))**: نمط سهل بالذكاء الاصطناعي ونمط متقدم متعدد الحملات يولّد ملفات `Google Ads Editor CSV` بحالة `Paused` افتراضياً مع إصلاح السياسات وعدّادات الأحرف.
- **النشر والأتمتة المحسّنة لـ Meta ([`meta_publisher.py`](src/agent_marketer/modules/meta_publisher.py)، [`config/meta_inbox_automation_pack.yaml`](config/meta_inbox_automation_pack.yaml))**: إنشاء حملات `PAUSED`، والنشر العضوي (FB/IG)، وجدولة الدفعات، وقواعد `adrules_library`، ومراقب صحة الحسابات `Watchdog`.

### 6. استوديو الفيديو `Alwkala Video Studio` و`Audio Studio` وجسر `Remotion` (`v0.18.0`)
- **مهارات الفيديو والريلز ([`alwkala-video-studio`](.agents/skills/alwkala-video-studio/SKILL.md)، [`remotion-brand-video-studio`](.agents/skills/remotion-brand-video-studio/SKILL.md)، [`docs/content-and-cro/video-studio.ar.md`](docs/content-and-cro/video-studio.ar.md))**: مسار عمل متكامل من الـ Storyboard حتى التجميع النهائي مع خطوط عربية مدمجة (`Cairo`, `tmanya-display`) ومناطق أمان إعلانات Meta Reels (`270 / 672 / 65`) وقواعد [`config/video_playbooks.yaml`](config/video_playbooks.yaml).
- **قالب `Remotion` المشترك ([`templates/remotion-brand-video-boilerplate/`](templates/remotion-brand-video-boilerplate/README.md)، [`toolchains/remotion/`](toolchains/remotion/README.md))**: مكتبة حركة `src/motion/` قابلة لإعادة الاستخدام مع `TransitionSeries` ومدقق ثابت لمناطق الأمان والخطوط العربية.
- **خدمات `VideoStudioService` و`AudioStudio` ومزودو `AV` ([`video_studio.py`](src/agent_marketer/modules/video_studio.py)، [`audio_studio.py`](src/agent_marketer/modules/audio_studio.py)، [`av_providers.py`](src/agent_marketer/modules/av_providers.py))**: مزود `GeminiVeoProvider` بحارس منع التراجع الصامت و`CustomHttpVideoProvider` ومزودو الصوت (`edge_tts`/`gemini_tts`/`openai_tts`) ومزج صوتي من 3 طبقات عبر CLI (`video`, `audio`) وHTTP (`/v1/video/remotion/*`) وMCP (`video_remotion_*`).

### 7. Runtime التسويق وواجهات المضيفين (`v0.18.0`)
- **دليل Codex وقناة ChatGPT Ads:** راجع [دليل تكامل Codex](docs/integrations/codex.ar.md) لربط خادم MCP المحلي. يدعم Agent-Marketer تخطيط إعلانات ChatGPT وتحليل البيانات المصدّرة والتقارير عبر [دليل OpenAI Ads Manager](docs/integrations/openai-ads.ar.md)؛ ولا يوجد عقد API/MCP عام موثّق حتى الآن.
- **Runtime واحد ووكلاء متعددون:** استخدم [استراتيجية تكامل الوكلاء](docs/integrations/agent-hosts.ar.md) لـCodex وClaude Code وعملاء MCP وCLI وHTTP. الإضافات الأصلية محولات اختيارية تضيف قيمة خاصة بالمضيف؛ لا يوجد منتج مستقل لإنشاء الإضافات.
- **نمو المجتمع والمساهمة:** راجع [خطة التبني والمجتمع](docs/product/adoption-and-community.ar.md) و[دليل المساهمة](docs/development/contributing.ar.md) و[قائمة محولات الوكلاء](docs/development/host-adapters.ar.md).
- **حزمة Python SDK وأمر `agent-marketer` ([`pyproject.toml`](pyproject.toml))**: تثبيت معياري بتبعيات اختيارية (`[web]`، `[crawl]`، `[browser]`، `[reports]`، `[mcp]`) وتضمين `MarketingRuntime` مع عزل `WorkspaceContext` و`SQLite WAL`.
- **جسر المهارات والتكامل العام ([`docs/architecture/runtime-sdk.ar.md`](docs/architecture/runtime-sdk.ar.md))**: تشغيل `agent-marketer serve --mode http` (مخطط `OpenAPI` وطابور `/v1/jobs`) أو `agent-marketer serve --mode mcp` مع استكشاف مهارات `.agents/skills/` عبر `SkillsRegistry`.

---

## المعمارية العامة للمنظومة

```mermaid
flowchart TB
    User["مشغل تسويق / مطور وكيل"] --> Host["مضيف الوكيل: Codex أو Claude Code أو MCP أو CI"]
    Host --> Interfaces["MCP / CLI / Python SDK / HTTP Sidecar"]
    Host --> UI["لوحة FastAPI + HTMX (/ui)"]
    Host --> Skills["13 مهارة تسويق وفيديو (.agents/skills/)"]
    Interfaces --> Runtime["MarketingRuntime"]
    UI --> Runtime
    Skills --> Runtime
    Runtime --> AI["AIEngine (Gemini / OpenAI / LlamaCpp)"]
    Runtime --> Modules["SEO / التنقيب / منشئ الإعلانات / استوديو الفيديو والصوت"]
    Runtime --> Vault[("محفظة TokenVault مشفرة (SQLite + Fernet)")]
    Modules --> Remotion["قالب Remotion + FFmpeg"]
    Modules --> External["مزودون خارجيون (Google / Meta / Pipeboard / Adspirer / Veo)"]
    Modules --> Outputs["QAHERA A4 / Editor CSV / CRM CSV / MP4 Reels"]
```

---

## هيكلية المستودع

```text
Agent-Marketer/
├── LICENSE                            # ترخيص المصادر المفتوحة AGPL-3.0
├── COMMERCIAL_LICENSE.md              # شروط الترخيص التجاري المزدوج للشركات
├── SECURITY.md                        # سياسة الإبلاغ الأمني وأمان المفاتيح
├── CONTRIBUTING.md                    # دليل المساهمة ومعايير الكود
├── GEMINI.md                          # قواعد مساحة العمل: معيار QAHERA-PRINT-001 وأمان المفاتيح
├── agent.md                           # الموجه المركزي ومصفوفة التوجيه والحوكمة
├── VERSION                            # رقم الإصدار المعتمد (0.19.0)
├── CHANGELOG.md                       # سجل التغييرات الدلالي (SemVer)
├── ROADMAP.md                         # خارطة الطريق والإصدارات
├── status.md                          # تقرير الحالة التشغيلية الحالية
├── requirements.txt                   # تبعيات بايثون الجذرية (WebUI, crawl4ai, doc-craft, scout)
├── .env.example                       # نموذج متغيرات البيئة (بدون بيانات سرية)
├── config/
│   ├── vertical_preset.yaml           # إعدادات القطاعات والأسواق القابلة للتخصيص
│   ├── meta_inbox_automation_pack.yaml # قوالب أتمتة رسائل Meta متعددة القطاعات
│   └── video_playbooks.yaml           # قواعد الريلز ومناطق الأمان والخطوط
├── src/agent_marketer/                # مكتبة وقت التشغيل وCLI وSidecar
│   ├── ai/                            # محرك AIEngine وProviderRouter وAgentLoop
│   ├── core/                          # SettingsRegistry وSettingsService وSkills وSafety وDoctor
│   ├── integrations/                  # TokenVault وMetaGraphClient وGoogleAdsClient وOAuth
│   ├── modules/                       # video_studio وaudio_studio وav_providers وmeta_publisher وgoogle_ads_builder
│   └── adapters/                      # http_sidecar.py (OpenAPI 3.1) وmcp_server.py
├── templates/
│   └── remotion-brand-video-boilerplate/ # قالب Remotion ومكتبة الحركة ومدقق القوالب
├── toolchains/
│   └── remotion/                      # بيئة Remotion المشتركة وملف القفل
├── .github/                           # فحص الأسرار والروابط CI، Dependabot، CODEOWNERS والقوالب
├── .agents/
│   ├── plugins/marketer/              # محول الإضافة، خطاف الأمان ووكلاء auditor/guardian/operator
│   └── skills/                        # 13 مهارة (الإعلانات، النشر، SEO، البحث، التنقيب، الفيديو)
├── tests/                             # 15 ملف اختبار pytest آلي
├── tools/
│   ├── google_ads/                    # tools_config.yaml وgaql_library.yaml وقالب A4 HTML
│   ├── oauth_bridge/                  # جسر OAuth وسيط بلغة PHP بدون تخزين
│   ├── doc-craft/                     # محرك المستندات المتعدد (PDF, HTML, DOCX, PPTX)
│   ├── scout/                         # اكتشاف القنوات وفحص البريد عبر SMTP
│   ├── seo_landing_audit.py           # فحص حتمي لـ SEO وJSON-LD وOpenGraph وTTFB
│   ├── safety_gate.py                 # بوابة حماية ما قبل تنفيذ الأوامر والأسرار
│   ├── discover_prospects.py          # محرك الاكتشاف الموحد بلغة بايثون
│   ├── prospect_pipeline.py           # إدارة حالة ومنع تكرار العملاء
│   ├── merge_prospects_master.py      # دمج وإزالة تكرار ملفات العملاء بشكل عام
│   └── export_crm.py                  # تصدير متزامن لأنظمة CRM
├── web/
│   ├── app.py                         # نقطة دخول FastAPI + Uvicorn (/ و/ui)
│   ├── htmx_routes.py                 # مجمّع مسارات HTMX
│   └── htmx/                          # 13 وحدة واجهة (نظرة عامة، إعلانات، نشر، فيديو، إعدادات)
└── data/
    └── examples/                      # أمثلة هيكلية وهمية (بيانات العملاء متجاهَلة في Git)
```

---

## التشغيل السريع والإعداد التقني

### 0. أول نجاح (تثبيت خفيف، بدون مفاتيح API)

استنسخ المشروع وثبّت النواة وحزمة الويب فقط وافتح لوحة التحكم المحلية.
لا حاجة لأي بيانات اعتماد لمنصات إعلانية في هذه الخطوة:

```powershell
git clone https://github.com/Alwkala-Digital-Labs/Agent-Marketer.git
cd Agent-Marketer
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[web]"
copy .env.example .env
uvicorn web.app:app --host 127.0.0.1 --port 8000 --reload
```

افتح `http://127.0.0.1:8000/ui` ثم تابع
[جولة مشروعك الأول](docs/getting-started/first-project.ar.md)
(بيانات وهمية، نحو 10 دقائق). أضف حزم `crawl` و`browser` و`reports`
و`mcp` — أو `pip install -e ".[all]"` — فقط عندما تحتاجها وحدة ما.
راجع [صفحة التثبيت](docs/getting-started/installation.ar.md) لمسارات
التثبيت الخفيف والكامل والمطوّر.

### 1. تجهيز البيئة الكاملة (كل الأدوات)
```powershell
git clone https://github.com/Alwkala-Digital-Labs/Agent-Marketer.git
cd Agent-Marketer
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
```

### 2. تثبيت وتشغيل خادم Google Ads MCP (`v0.0.6`)
يتطلب **Python 3.11+** وأداة **`uv`**:

```powershell
# تثبيت الحزمة محلياً كأداة دائمة
uv tool install "google-ads-mcp==0.0.6"

# تسجيل دخول Application Default Credentials (ملف OAuth Desktop JSON — لا يتطلب فواتير GCP)
gcloud auth application-default login --scopes="https://www.googleapis.com/auth/adwords,https://www.googleapis.com/auth/cloud-platform" --client-id-file="PATH_TO_DESKTOP_CLIENT.json"
```

> [!TIP]
> **إرشادات صلاحيات Google Cloud والمنافذ:**
> - إنشاء `OAuth Desktop Client` في Google Cloud مجاني ولا يتطلب تفعيل `Free Trial` أو بطاقة فواتير؛ احرص على إضافة بريدك في قائمة **Test users** إذا كان التطبيق في وضع *Testing*.
> - ترقية المشروع إلى **Explorer Access** للوصول إلى حسابات الإنتاج تتطلب حساب فواتير مدفوعاً ونشطاً؛ وفي حال بقاء المشروع على **Test Access**، استخدم موصل **Adspirer Marketing Analytics** القرائي للتحليل الفوري لحسابات Google Ads وMeta Ads.
> - المنفذ `8080` مخصص لـ `llama-cpp` في `.env.example`؛ عند تشغيل وضع HTTP OAuth Proxy استخدم `PORT=8090` و`GOOGLE_ADS_MCP_BASE_URL=http://localhost:8090`.

### 3. تشغيل لوحة التحكم الموحّدة (`FastAPI + HTMX`) وأوامر CLI
```powershell
pip install -e ".[web]"
uvicorn web.app:app --host 127.0.0.1 --port 8000 --reload
```
ثم افتح المتصفح على: `http://127.0.0.1:8000/ui` (أو `http://127.0.0.1:8000/`).

```powershell
agent-marketer ai health
agent-marketer meta status
agent-marketer meta probe --account act_<id>
agent-marketer meta insights --account act_<id> --range last_7d
agent-marketer meta sweep --range last_7d
agent-marketer meta rules list --account act_<id>
agent-marketer meta watchdog --account act_<id>
agent-marketer google status
agent-marketer video env --with-remotion
agent-marketer video remotion check
agent-marketer audio synthesize --text "مرحباً" --out data/vo.mp3
```

---

## مصفوفة المهارات والتوجيه

| المجال | المهارة المرتبطة | طبقة التنفيذ | المخرجات |
|---|---|---|---|
| **إعلانات جوجل** | [google-ads-performance](.agents/skills/google-ads-performance/SKILL.md) | `google-ads-mcp` + `pipeboard-ads` + Editor CSV | `data/reports/google_ads/*.html, *.md, *.csv` |
| **إعلانات ميتا** | [meta-ads-performance](.agents/skills/meta-ads-performance/SKILL.md) | `TokenVault` + `meta-ads` + `pipeboard-ads` + `adspirer-analytics` | `data/reports/meta_ads/*.html, *.md` |
| **النشر العضوي لميتا** | [meta-organic-publishing](.agents/skills/meta-organic-publishing/SKILL.md) | Graph API `v21.0` + `MetaPublisherService` | منشورات وستوريز وريلز FB/IG |
| **إعلانات OpenAI / ChatGPT** | [openai-ads-performance](.agents/skills/openai-ads-performance/SKILL.md) | Ads Manager + بيانات المستخدم المصدّرة | `data/reports/openai_ads/*.html, *.md, *.csv` |
| **مهندس صفحات الهبوط** | [landing-page-architect](.agents/skills/landing-page-architect/SKILL.md) | محركات الواجهات + فحص `tidyfactor-seo` | صفحات هبوط جاهزة للتحويل |
| **إنتاج الفيديو بالذكاء الاصطناعي** | [alwkala-video-studio](.agents/skills/alwkala-video-studio/SKILL.md) | `VideoStudioService` + `AudioStudio` + `Veo` / `Flow` / `FFmpeg` | `Storyboard`, `shots.csv`, `plan.json`, `.mp4` |
| **فيديوهات `Remotion` للعلامات** | [remotion-brand-video-studio](.agents/skills/remotion-brand-video-studio/SKILL.md) | `templates/remotion-brand-video-boilerplate/` + `toolchains/remotion/` | ريلز `9:16` بمناطق أمان وخطوط عربية |
| **تشغيل الوكالات** | [agency-ops](.agents/skills/agency-ops/SKILL.md) | `MarketingRuntime` + `QAHERA-PRINT-001` | خطط تهيئة وتدقيق وعروض |
| **النصوص والـ CRO** | [tidyfactor-marketing](.agents/skills/tidyfactor-marketing/SKILL.md) | طبقة القرارات CDL + فحص `P/H/E/S/R/V/D` | إعلانات، صفحات هبوط، سلاسل بريد |
| **أبحاث السوق** | [market-research](.agents/skills/market-research/SKILL.md) | `crawl4ai` + `scrapegraphai` (`requirements.txt`) | `data/crawls/*.json`, `data/insights/*.json` |
| **تنقيب B2B** | [prospect-pipeline](.agents/skills/prospect-pipeline/SKILL.md) | `tools/prospect_pipeline.py` + `tools/scout/` | `data/prospects/*.xlsx, *.sqlite3` |
| **SEO التقني وصفحات الهبوط** | [tidyfactor-seo](.agents/skills/tidyfactor-seo/SKILL.md) | `tools/seo_landing_audit.py` + Search Console MCP | تقارير الجاهزية، `JSON-LD`، خرائط `Sitemap XML` |
| **بنية الإضافة والأمان** | [`plugins/marketer`](.agents/plugins/marketer/plugin.json) | `auditor` · `guardian` · `operator` + `safety_gate.py` | فحوصات DoD الإلزامية ومنع أوامر الخطر |
| **التقارير التنفيذية** | [GEMINI.md](GEMINI.md) | `tools/google_ads/qahera_report_template.html` + `tools/doc-craft/` | `A4 HTML`, `PDF`, `DOCX`, `PPTX` |

---

## الحوكمة ومعايير الجودة

- **انضباط المسارات النسبية**: تعتمد كافة ملفات التوثيق والمهارات والتقارير على المسارات النسبية للمشروع فقط (يُحظر استخدام روابط `file:///` داخل المستودع).
- **سلامة وشفافية البيانات**: يُذكر في كل تقرير العملة والنطاق الزمني الدقيق ونافذة الإسناد، مع فصل صريح بين القراءة فقط (`Read-Only`) والتعديلات الفعلية.
- **تزامن الإصدارات**: كل تحديث وظيفي أو توثيقي يعكس نفسه مباشرة عبر `VERSION` و`CHANGELOG.md` و`ROADMAP.md` و`status.md` وفق معايير `SemVer`.

---

## منظومة Alwkala Digital Labs

ينتمي مشروع `Agent-Marketer` إلى منظومة **[Alwkala Digital Labs](https://github.com/Alwkala-Digital-Labs)**، الذراع البحثية وهندسة المنتجات والمصادر المفتوحة لـ **[شركة الوكالة للحلول الرقمية](https://alwkala.com/agency/home)** في القاهرة:

| المشروع / النموذج | الدور | الرابط |
|---|---|---|
| **آخت-رع (`Akhet-Ra`)** | بيئة تشغيل ذكاء اصطناعي محلية بذاكرة `SQLite` دائمة وعزل للسياق | [العربية](https://alwkala.com/akhet-ra/?lang=ar) · [EN](https://alwkala.com/akhet-ra/) |
| **alwkala/Akhet-Ra1** | نموذج لغوي محلي داعم للعربية بحجم `4.2B` (`GGUF`, `llama.cpp`) | [Hugging Face](https://huggingface.co/alwkala/Akhet-Ra1) |
| **alwkala/Aton** | نموذج حافة ثنائي اللغة بحجم `2B` (`Qwen3.5-2B` + رؤية `CLIP` اختيارية) | [Hugging Face](https://huggingface.co/alwkala/Aton) |
| **Qahera UI Kit** | لغة تصميم قابلة للتنفيذ وسجل مكونات موحد للوكلاء والمطورين | [الموقع](https://alwkala.com/qahera/) · [المعرض](https://alwkala.com/qahera/showcase/) |
| **ALWKALA Creative Studios** | جناح إنتاج إبداعي بالذكاء الاصطناعي ومختبر إعلانات وتوليد صور | [Studios](https://alwkala.com/studios/) |
| **ClientX وSHAHEEN-OPS** | أنظمة إدارة وتشغيل الوكالات وتسليم المشاريع | [ClientX](https://alwkala.com/agency/products/clientx) · [المنتجات](https://alwkala.com/agency/products) |

---

## المشاريع والمصادر المعتمدة

يعتمد مشروع `Agent-Marketer` ويبني فوق المشروعات والأطر مفتوحة المصدر وموصلات MCP التالية:

| المشروع / المنظومة | الرابط | الدور داخل `Agent-Marketer` |
|---|---|---|
| **مكتبة تصميم قاهرة (`Qahera UI Kit`)** | [alwkala/Qahera-UI-Kit](https://github.com/alwkala/Qahera-UI-Kit) | الأساس التصميمي وهوية طباعة `A4` ثنائية الاتجاه لمعيار `QAHERA-PRINT-001` في [`qahera_report_template.html`](tools/google_ads/qahera_report_template.html). |
| **مشروع ومهارات `TidyFactor`** | [TidyFactor](https://github.com/TidyFactor) · [TidyFactor/Marketing](https://github.com/TidyFactor/Marketing) | طبقة القرارات (`CDL`) وفحص الجودة `7-Axis` ومهارات الاستجابة المباشرة بالأسواق العربية في [`.agents/skills/tidyfactor-marketing/`](.agents/skills/tidyfactor-marketing/SKILL.md) وحوكمة GitHub وCI. |
| **خادم Google Ads MCP الرسمي** | [googleads/google-ads-mcp](https://github.com/googleads/google-ads-mcp) | موصل Google Ads API (`v0.0.6`) لاستعلامات `GAQL` وفحص الموارد والتعديلات المحمية. |
| **Pipeboard وAdspirer** | [Pipeboard](https://pipeboard.co/) · [Adspirer](https://www.adspirer.com/) | الموصل الموحد لإعلانات المنصات (`ads.mcp.pipeboard.co`) وطبقات التدقيق التحليلية القرائية. |
| **Scout وCrawl4AI وScrapeGraphAI** | [kiryano/Scout](https://github.com/kiryano/Scout) · [Crawl4AI](https://github.com/unclecode/crawl4ai) · [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) | استكشاف القنوات الرسمية والتحقق عبر `DNS / SMTP` والزحف والاستخراج الذكي محلياً. |
| **محرك `doc-craft`** | [`tools/doc-craft/`](tools/doc-craft/pyproject.toml) | محرك توليد مستندات `PDF` و`HTML` و`DOCX` و`PPTX` (مرخص بـ MIT). |

</div>

---

## الترخيص (`Open-Core Dual License`)

يُطرح مشروع `Agent-Marketer` بنموذج **الترخيص المزدوج**:
- **الترخيص المفتوح (`AGPL-3.0`):** متاح بموجب [`LICENSE`](LICENSE) للاستخدام البحثي والتطويري والمشاريع الملتزمة بشروط `AGPL-3.0`.
- **الترخيص التجاري (`Commercial License`):** مخصص للشركات والوكالات الراغبة في التضمين التجاري المغلق أو إعادة البيع كخدمة SaaS أو White-Label (انظر [`COMMERCIAL_LICENSE.md`](COMMERCIAL_LICENSE.md)).

---

<div align="center" dir="rtl">

**تطوير وإدارة [شركة الوكالة للحلول الرقمية — Alwkala Digital Agency](https://alwkala.com)**
<br/>
<sub>Agent-Marketer `v0.19.0` • استخبارات التسويق، تسويق الأداء، والتقارير التنفيذية</sub>

</div>
