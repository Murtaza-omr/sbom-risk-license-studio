# استوديو مخاطر SBOM والتراخيص | SBOM Risk & License Studio

**المبرمج مرتضى / Programmer Mortada**

🔗 المعاينة / Preview: https://murtaza-omr.github.io/sbom-risk-license-studio/

## العربية

أداة أمن سيبراني دفاعية حقيقية تعمل بالكامل في المتصفح لتحليل قائمة مكونات البرمجيات (SBOM):

- **إدخال حقيقي**: لصق أو رفع CycloneDX JSON أو SPDX 2.x JSON فقط (حتى 5MB، وحد 5000 مكوّن؛ SPDX 3.x وtag-value غير مدعومة)، أو قائمة purls يدوية (سطر لكل مكوّن)، أو الجمع بينهما.
- **فحص ثغرات حي عبر OSV.dev**: تُرسَل عناوين purl نظيفة فقط (بلا qualifiers/subpath، ومكرراتها مدمجة قبل الفحص) عبر `POST /v1/querybatch` على دفعات، ثم تفاصيل الثغرات الفريدة بتوازٍ محدود وسقف معلن 200 — وفشل التفاصيل أو رد OSV الناقص يظهر صراحة كـ«غير مفحوص/تفاصيل غير مجلوبة» لا كنظيف — لا يُرسَل SBOM كاملاً إلى أي خادم. استخراج الخطورة من `database_specific.severity` أو حساب درجة CVSS 3.0/3.1 من الـvector (درجات CVSS v4/v2 لا تُحسب — تُصنَّف من وصف الخطورة أو «غير مصنفة» مع خصم صحة)، وإصدارات الإصلاح من الـaffected المطابق لحزمة المكوّن فقط (دون نطاقات GIT). الثغرات المضمّنة في CycloneDX تُحتسب في المؤشرات والصحة وخطة الإصلاح دون ازدواج مع OSV.
- **حالة صادقة**: «نظيف» تعني فُحص فعلياً؛ عند فشل الشبكة أو غياب purl تكون الحالة «غير مفحوص» ولا تُقدَّم كأمان.
- **تصنيف تراخيص SPDX**: متساهل / كوبي‌لفت ضعيف / كوبي‌لفت قوي / مجهول، مع تفكيك تعبيرات `AND`/`OR`/`WITH` والأقواس.
- **جودة SBOM**: مفقود purl/إصدار/ترخيص/بصمة/مورّد، purls مكررة، ونسبة اكتمال البيانات.
- **رسم التبعيات**: مباشر / غير مباشر / يتيم من CycloneDX `dependencies` أو SPDX `relationships`، وثغرات مضمّنة من CycloneDX `vulnerabilities`.
- **لوحة تحكم بارزة**: 8 مؤشرات محسوبة من البيانات الفعلية + رسوم متحركة (أنظمة بيئية، تراخيص، دونات خطورة) + سجل أحداث.
- **درجة صحة شفافة** بخصومات معلنة بنداً بنداً، و**خطة إصلاح مرتبة** (الأخطر أولاً مع إصدار الإصلاح).
- **جدول مكونات** بحث متعدد الكلمات/فلترة/فرز (يُعرض أول 300 صف مطابق مع عدّاد) وتفاصيل بلوحة المفاتيح أو الضغط، وتصدير CSV (BOM+CRLF وتحصين صيغ)/JSON/Markdown بنطاق «الكل أو المفلتر» ونسخ الخطة. نتائج المثال موسومة «عينة» في الواجهة والصادرات والسجل.
- **مثال تجريبي** بـSBOM صغير وإصدارات قديمة معروفة — النتائج تُحسب وتُفحص حياً.
- **سجل تحليلات سابقة** (ملخصات فقط في localStorage).
- ثنائي اللغة عربي RTL / إنجليزي LTR، ومساعد **صابونة AI** داخل المشروع يجيب عن المشروع وبياناتك الحالية.
- أمان: كل مدخلات المستخدم تُعرض بـ`textContent` (لا حقن HTML من SBOM غير موثوق).

### طريقة الاستخدام
1. الصق SBOM أو ارفع ملفه، أو أدخل purls مثل `pkg:npm/lodash@4.17.20` سطراً لكل مكوّن — أو اضغط «تحميل مثال تجريبي».
2. اضغط «تحليل» مع تفعيل فحص OSV التلقائي، وانتظر اكتمال شريط التقدم.
3. راجع لوحة التحكم والرسوم ودرجة الصحة وخصوماتها.
4. ابحث/فلتر في جدول المكونات واضغط أي مكوّن لتفاصيل ثغراته وروابطها.
5. اتبع خطة الإصلاح المرتبة، وصدّر CSV/JSON/Markdown أو انسخ الخطة.
6. عند فشل الشبكة تظهر المكونات «غير مفحوص» — أعد الفحص بزر «إعادة فحص OSV».

## English

A real defensive cybersecurity tool that runs entirely in your browser to analyze a Software Bill of Materials (SBOM):

- **Real input**: paste or upload CycloneDX JSON or SPDX 2.x JSON only (up to 5MB, 5000-component cap; SPDX 3.x and tag-value unsupported), a manual purl list (one per line), or both combined.
- **Live vulnerability checks via OSV.dev**: only clean purls are sent (qualifiers/subpath stripped, duplicates merged before checking) via `POST /v1/querybatch` in batches, then unique vulnerability details with limited concurrency and a declared 200 cap — detail failures or truncated OSV responses surface explicitly as “unchecked / details not fetched”, never as clean — the full SBOM is never sent to any server. Severity comes from `database_specific.severity` or a CVSS 3.0/3.1 base score computed from the vector (CVSS v4/v2 scores are not computed — classified by severity word or “unclassified” with a health deduction); fixed versions come only from the affected entry matching the component package (GIT ranges excluded). CycloneDX-embedded vulnerabilities count toward KPIs, health and remediation without double-counting OSV.
- **Honest status**: “Clean” means actually checked; on network failure or missing purl the status is “Unchecked”, never presented as safe.
- **SPDX license classification**: permissive / weak copyleft / strong copyleft / unknown, parsing `AND`/`OR`/`WITH` expressions and parentheses.
- **SBOM quality**: missing purl/version/license/hash/supplier, duplicate purls, and data completeness %.
- **Dependency graph**: direct / transitive / orphan from CycloneDX `dependencies` or SPDX `relationships`, plus embedded CycloneDX `vulnerabilities`.
- **Prominent dashboard**: 8 indicators computed from your actual data + animated charts (ecosystems, licenses, severity donut) + event log.
- **Transparent health score** with itemized deductions, and a **prioritized remediation plan** (most dangerous first, with fixed versions).
- **Component table** with multi-word search/filter/sort (first 300 matching rows rendered, with a counter), keyboard/click details, and CSV (BOM+CRLF, formula-hardened)/JSON/Markdown export scoped to “all or filtered” plus plan copy. Sample results are labeled as sample in the UI, exports and history.
- **Sample input** with a small SBOM of known-old versions — results are computed and checked live.
- **Previous-analysis history** (summaries only in localStorage).
- Fully bilingual Arabic RTL / English LTR, with the **Sabouna AI** assistant inside answering about the project and your current data.
- Security: all user input is rendered via `textContent` (no HTML injection from an untrusted SBOM).

### How to use
1. Paste an SBOM or upload its file, or enter purls like `pkg:npm/lodash@4.17.20`, one per line — or press “Load sample”.
2. Press “Analyze” with auto OSV check enabled and wait for the progress bar.
3. Review the dashboard, charts, health score, and its deductions.
4. Search/filter the component table and click any component for its vulnerability details and links.
5. Follow the prioritized remediation plan and export CSV/JSON/Markdown or copy the plan.
6. If the network fails, components show “Unchecked” — retry with “Re-scan OSV”.

## التواصل / Contact

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732)
- Phone: [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
