<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# خوارزميات يونيكود

**تطبيع يونيكود وحدود النص واتجاهه وفئات المحارف**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

خوارزميات النص الذي يتجاوز المحرف الواحد: مساواة كتابتين للنص نفسه، ومعرفة أين ينتهي المحرف المرئي والكلمة والجملة، وأين يكسر السطر، وبأي ترتيب يعرض النص. والبيانات من يونيكود 18.0.

## الميزات

- صور التطبيع الأربع: NFC وNFD وNFKC وNFKD
- حدود المحارف المرئية والكلمات والجمل (UAX #29)
- الفئة العامة لأي محرف، ونظام كتابته
- ترتيب النص العربي مع اللاتيني والأرقام (UAX #9)
- المواضع التي يجوز كسر السطر عندها (UAX #14)
- اتصال الحروف العربية بما يجاورها
- الكتابة المعيارية للمحرف بصورة `U+0041`

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add unicode_algorithms
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `خوارزميات_يونيكود.تطبيع` | `unicode_algorithms.normalization` | التطبيع |
| `خوارزميات_يونيكود.عناقيد` | `unicode_algorithms.grapheme` | حدود المحارف المرئية |
| `خوارزميات_يونيكود.حدود_الكلمات` | `unicode_algorithms.word_boundary` | حدود الكلمات |
| `خوارزميات_يونيكود.حدود_الجمل` | `unicode_algorithms.sentence_boundary` | حدود الجمل |
| `خوارزميات_يونيكود.الفئة_العامة` | `unicode_algorithms.general_category` | الفئات العامة |
| `خوارزميات_يونيكود.نظام_الكتابة` | `unicode_algorithms.script` | نظام كتابة المحرف |
| `خوارزميات_يونيكود.اتجاه` | `unicode_algorithms.bidi` | اتجاه النص وترتيب عرضه |
| `خوارزميات_يونيكود.فواصل_الأسطر` | `unicode_algorithms.line_break` | مواضع كسر الأسطر |
| `خوارزميات_يونيكود.وصل_الحروف` | `unicode_algorithms.joining` | اتصال الحروف |
| `خوارزميات_يونيكود.نص_نقطة` | `unicode_algorithms.code_point_text` | الكتابة بصورة `U+` |
| `خوارزميات_يونيكود.خوارزميات.محرك_التطبيع` | `unicode_algorithms.algorithms.normalization_engine` | خوارزمية التطبيع |
| `خوارزميات_يونيكود.خوارزميات.ترتيب_قانوني` | `unicode_algorithms.algorithms.canonical_order` | ترتيب العلامات المركبة |
| `خوارزميات_يونيكود.خوارزميات.هانغول` | `unicode_algorithms.algorithms.hangul` | تركيب مقاطع الهانغل وتفكيكها |
| `خوارزميات_يونيكود.خوارزميات.محرك_التقطيع` | `unicode_algorithms.algorithms.segmentation_engine` | قواعد الحدود |
| `خوارزميات_يونيكود.بيانات.تطبيع` | `unicode_algorithms.data.normalization` | جداول التطبيع |
| `خوارزميات_يونيكود.بيانات.تقطيع` | `unicode_algorithms.data.segmentation` | جداول الحدود |
| `خوارزميات_يونيكود.بيانات.نظام_الكتابة` | `unicode_algorithms.data.script` | جدول أنظمة الكتابة |
| `خوارزميات_يونيكود.بيانات.اتجاه` | `unicode_algorithms.data.bidi` | جداول الاتجاه والأقواس |
| `خوارزميات_يونيكود.بيانات.فواصل_الأسطر` | `unicode_algorithms.data.line_break` | جدول كسر الأسطر |
| `خوارزميات_يونيكود.بيانات.وصل_الحروف` | `unicode_algorithms.data.joining` | جدول اتصال الحروف |

## ملاحظات

- تحسب الحدود بالمحارف (نقاط الترميز) لا بالبايتات.
- تتبع حدود الكلمات القواعد الافتراضية، وهي لا تقسم اللغات التي تكتب بلا مسافات.
- تعمل مستويات الاتجاه على فقرة واحدة، ومواضع كسر السطر على النص كله.
- لا يطبع النص ضمنا أبدا، بل بطلب من البرنامج.

## الاعتماديات

تثبت تلقائيا: [data_encoding](https://github.com/supax0/data_encoding)

## الترخيص

[MIT](LICENSE)

</div>
