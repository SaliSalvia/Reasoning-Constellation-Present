# Data Card — Reasoning Constellations Evidence Ledger

**English** · [فارسی](#fa)

## 1. Identification

| Field | Value |
|---|---|
| Title | Reasoning Constellations: evidence ledger |
| Author / steward | Salar Farzaneh, independent researcher — [ORCID 0009-0008-7236-9241](https://orcid.org/0009-0008-7236-9241) |
| Manuscript version | 1.4 |
| Evidence cut-off | 2026-10-30 |
| Status | Supports an unpublished manuscript; not peer reviewed |
| Location | Embedded in `index.html`, element `<script type="application/json" id="rc-data">` |
| Format | JSON (UTF-8) |
| Languages | English (authoritative); Persian interface strings in `<script id="rc-fa">` |
| License | Text and data: CC BY 4.0 · Code: MIT |
| Persistent identifier | Companion archive DOI to be added after deposit |

## 2. Purpose

The ledger is the dated record behind every documented element of the eight visual topologies. It lets a reader follow any visual element back to a graded public source, or see that the element is a declared design choice (E5). It is not a benchmark, a ranking or a measurement of model quality.

## 3. Composition

| Component | Count | Description |
|---|---|---|
| `systems` | 8 | One record per AI system: id, name, figure number, foregrounded axes, and its encoded elements (33 in total), each with grades, ledger rows, claim, abstraction rule and caption role. |
| `ledger` | 19 rows | Dated evidence records `L01`–`L19`. |
| `ledgerMeta` | 1 | Title, manuscript version, cut-off date and note. |
| `scene` | 1 | Procedural parameters of the DeepSeek-V4-Pro re-render (Figure 11): seed, 8 × 8 × 6 grid, jitter, camera and node positions. |
| `figCaps`, `figAlt` | 9 each | Three-part captions (documented, derived, schematic) and alt texts for Figures 3–11. |
| `axisNames`, `specKey` | — | Axis labels and the design-target key for each schematic. |

Rows per system: GPT-6 Astra 4 · DeepSeek-V4-Pro 3 · Claude Mythos 5.1 / Fable 5.1 2 · Gemini 4 Argon 2 · Grok 4.7 2 · Muse Wonder Full 2 · Qwen3.7-Max 2 · Mistral Large 4 2.

### Ledger fields

| Field | Meaning |
|---|---|
| `row_id` | Stable row identifier (`L01`–`L19`) |
| `system` | System the claim belongs to |
| `claim_used` | The claim as used in the topology |
| `source_cited` | Short citation (author, year) |
| `grade` | Evidence grade(s), E1–E4 |
| `status` | Provenance status, e.g. "Provider-stated." |
| `reference_entries` | Full reference entries |
| `urls` | Source URLs |
| `retrieved` | Access date (month level) |

## 4. Evidence grades

| Grade | Source type | Permitted use | Caveat |
|---|---|---|---|
| E1 | Official product, API or model-card documentation; system cards; announcements | Model identity, modalities, context limits, deployment controls, stated capabilities | Provider claims remain attributable to the provider |
| E2 | Official technical report or developer-authored paper, including preprints | Architecture, active-parameter counts, routing and attention details | Preprint status and version must be stated |
| E3 | Provider-reported benchmark or task demonstration | Illustrative behaviour under the reported benchmark or harness | Not generalised; not independently reproduced |
| E4 | Independent secondary source | Corroborating dates, availability and figures | Not used to support architectural claims |
| E5 | Rendering or composition parameter | Material, scale, colour, line width, camera, visual counts | Design choice only; never a model measurement |

Grade distribution across the 19 rows: E1 11 · E3 5 · E2 1 · E2 + E3 1 · E1 + E4 1 (21 grade assignments). E5 never appears in the ledger because it is never a property of a model.

## 5. Collection and processing

- Sources: public provider documentation, technical reports, provider-reported benchmarks and independent secondary sources, retrieved up to the cut-off (access dates are month level).
- Undisclosed properties were recorded as *not disclosed*, never inferred.
- Each element passes a caption-to-ledger check: 16 of 16 documented caption values occur in the ledger.
- One gap is flagged openly: the gateway ring in the Grok 4.7 schematic has no ledger row.

## 6. Known limitations

- Provider-reported figures were not independently reproduced; no cross-provider comparison is made.
- The eight systems are a purposive sample chosen by the designer, not a ranking.
- The four axes (sparsity, modality, temporal persistence, safety and verification) are a designer assignment and are never combined into a score.
- The data describe the public record as of 30 October 2026; later releases are not covered.
- No audience or expert testing has been done.

## 7. AI involvement

Figures 3–10 were generated with Nano Banana Pro (Google) through Flow on 18 November 2026 from the author's written specifications. The ledger values come from the manuscript; the page and the Persian translation were produced with AI assistance (Claude, Anthropic) under the author's direction. The English text is authoritative.

## 8. Extracting the data

```js
// In the browser console on the live page:
JSON.parse(document.getElementById('rc-data').textContent).ledger
```

---

<a id="fa"></a>

<div dir="rtl" lang="fa">

# شناسنامهٔ داده — دفتر شواهد Reasoning Constellations

[English](#data-card--reasoning-constellations-evidence-ledger) · **فارسی**

## ۱. مشخصات

| فیلد | مقدار |
|---|---|
| عنوان | Reasoning Constellations: دفتر شواهد |
| نویسنده / متولی | Salar Farzaneh، پژوهشگر مستقل — [ORCID 0009-0008-7236-9241](https://orcid.org/0009-0008-7236-9241) |
| نسخهٔ دست‌نوشته | 1.4 |
| تاریخ قطع شواهد | 2026-10-30 |
| وضعیت | پشتوانهٔ یک دست‌نوشتهٔ منتشرنشده؛ داوری همتا نشده |
| محل | درون `index.html`، در عنصر `<script type="application/json" id="rc-data">` |
| قالب | JSON (UTF-8) |
| زبان‌ها | انگلیسی (نسخهٔ معتبر)؛ رشته‌های رابط فارسی در `<script id="rc-fa">` |
| مجوز | متن و داده: CC BY 4.0 · کد: MIT |
| شناسهٔ پایدار | DOI بایگانیِ همراه پس از بارگذاری افزوده می‌شود |

## ۲. هدف

دفتر شواهد سابقهٔ تاریخ‌دارِ پشت هر عنصر مستند در هشت توپولوژی بصری است. با آن خواننده می‌تواند هر عنصر بصری را تا یک منبع عمومیِ درجه‌بندی‌شده دنبال کند، یا ببیند که آن عنصر یک انتخاب طراحیِ اعلام‌شده (E5) است. این داده بنچمارک، رتبه‌بندی یا اندازه‌گیری کیفیت مدل نیست.

## ۳. ترکیب داده

| بخش | تعداد | توضیح |
|---|---|---|
| `systems` | 8 | یک رکورد برای هر سامانه: شناسه، نام، شمارهٔ شکل، محورهای برجسته و عناصر کدگذاری‌شده (در مجموع 33 عنصر)، هرکدام با درجه، ردیف دفتر، ادعا، قاعدهٔ انتزاع و نقش در زیرنویس. |
| `ledger` | 19 ردیف | رکوردهای شواهدِ تاریخ‌دار `L01` تا `L19`. |
| `ledgerMeta` | 1 | عنوان، نسخهٔ دست‌نوشته، تاریخ قطع و یادداشت. |
| `scene` | 1 | پارامترهای رویه‌ایِ بازرندر DeepSeek-V4-Pro (شکل 11): seed، شبکهٔ 8 × 8 × 6، لرزش، دوربین و مختصات گره‌ها. |
| `figCaps`، `figAlt` | هرکدام 9 | زیرنویس‌های سه‌بخشی (مستند، مشتق‌شده، طرح‌وار) و متن جایگزین شکل‌های 3 تا 11. |
| `axisNames`، `specKey` | — | نام محورها و کلید هدف‌های طراحی هر طرح‌واره. |

ردیف‌ها به تفکیک سامانه: GPT-6 Astra ‏4 · DeepSeek-V4-Pro ‏3 · Claude Mythos 5.1 / Fable 5.1 ‏2 · Gemini 4 Argon ‏2 · Grok 4.7 ‏2 · Muse Wonder Full ‏2 · Qwen3.7-Max ‏2 · Mistral Large 4 ‏2.

### فیلدهای دفتر شواهد

| فیلد | معنی |
|---|---|
| `row_id` | شناسهٔ پایدار ردیف (`L01` تا `L19`) |
| `system` | سامانه‌ای که ادعا به آن تعلق دارد |
| `claim_used` | ادعا به همان شکلی که در توپولوژی به کار رفته |
| `source_cited` | استناد کوتاه (نویسنده، سال) |
| `grade` | درجهٔ شواهد، E1 تا E4 |
| `status` | وضعیت منشأ، مثلاً «اعلام‌شده توسط ارائه‌دهنده» |
| `reference_entries` | مدخل کامل منابع |
| `urls` | نشانی منابع |
| `retrieved` | تاریخ دسترسی (در سطح ماه) |

## ۴. درجه‌های شواهد

| درجه | نوع منبع | کاربرد مجاز | هشدار |
|---|---|---|---|
| E1 | مستندات رسمی محصول، API یا کارت مدل؛ کارت‌های سامانه؛ اطلاعیه‌ها | هویت مدل، وجهیت‌ها، محدودیت بافتار، کنترل‌های استقرار، قابلیت‌های اعلام‌شده | ادعاهای ارائه‌دهنده به خود او نسبت داده می‌شوند |
| E2 | گزارش فنی رسمی یا مقالهٔ نوشته‌شده توسط توسعه‌دهندگان، از جمله پیش‌چاپ‌ها | معماری، شمار پارامترهای فعال، جزئیات مسیریابی و توجه | وضعیت پیش‌چاپ و نسخه باید ذکر شود |
| E3 | بنچمارک یا نمایش وظیفهٔ گزارش‌شده توسط ارائه‌دهنده | رفتار نمونه در شرایط همان بنچمارک یا چارچوب آزمون | تعمیم داده نمی‌شود؛ به‌طور مستقل بازتولید نشده |
| E4 | منبع ثانویهٔ مستقل | تأیید تاریخ‌ها، دسترس‌پذیری و ارقام | برای ادعاهای معماری به کار نمی‌رود |
| E5 | پارامتر رندر یا ترکیب‌بندی | ماده، مقیاس، رنگ، ضخامت خط، دوربین، شمارش‌های بصری | فقط انتخاب طراحی؛ هرگز اندازه‌گیری مدل نیست |

توزیع درجه‌ها در 19 ردیف: E1 ‏11 · E3 ‏5 · E2 ‏1 · E2 + E3 ‏1 · E1 + E4 ‏1 (در مجموع 21 تخصیص درجه). E5 هرگز در دفتر شواهد نمی‌آید، چون هرگز ویژگیِ یک مدل نیست.

## ۵. گردآوری و پردازش

- منابع: مستندات عمومی ارائه‌دهندگان، گزارش‌های فنی، بنچمارک‌های گزارش‌شده توسط ارائه‌دهنده و منابع ثانویهٔ مستقل، تا تاریخ قطع شواهد (تاریخ‌های دسترسی در سطح ماه‌اند).
- ویژگی‌های افشانشده به‌صورت «افشا نشده» ثبت شدند و هرگز استنباط نشدند.
- هر عنصر از بررسی زیرنویس در برابر دفتر شواهد می‌گذرد: هر 16 مقدار مستندِ زیرنویس‌ها در دفتر شواهد وجود دارند.
- یک شکاف آشکارا اعلام شده است: رینگ دروازه در طرح‌وارهٔ Grok 4.7 ردیفی در دفتر شواهد ندارد.

## ۶. محدودیت‌های شناخته‌شده

- ارقام گزارش‌شده توسط ارائه‌دهندگان به‌طور مستقل بازتولید نشده‌اند؛ هیچ مقایسه‌ای میان ارائه‌دهندگان انجام نمی‌شود.
- این هشت سامانه نمونه‌ای هدفمند‌اند که طراح برگزیده است، نه یک رتبه‌بندی.
- چهار محور (تنکی، وجهیت، پایداری زمانی، ایمنی و راستی‌آزمایی) تخصیصِ طراح‌اند و هرگز در یک امتیاز ترکیب نمی‌شوند.
- داده‌ها سابقهٔ عمومی را تا 30 اکتبر 2026 توصیف می‌کنند؛ انتشارهای بعدی را پوشش نمی‌دهند.
- هیچ آزمونی با مخاطبان یا کارشناسان انجام نشده است.

## ۷. نقش هوش مصنوعی

شکل‌های 3–10 در 18 نوامبر 2026 با Nano Banana Pro (Google) از طریق Flow و بر پایهٔ مشخصات نوشته‌شدهٔ نویسنده تولید شدند. مقادیر دفتر شواهد از دست‌نوشته گرفته شده‌اند؛ صفحه و ترجمهٔ فارسی با کمک هوش مصنوعی (Claude، Anthropic) و زیر نظر نویسنده ساخته شده‌اند. متن انگلیسی نسخهٔ معتبر است.

## ۸. استخراج داده

</div>

```js
// در کنسول مرورگر روی صفحهٔ زنده:
JSON.parse(document.getElementById('rc-data').textContent).ledger
```
