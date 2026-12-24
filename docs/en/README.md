<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# unicode_algorithms

**Unicode normalization, text boundaries, direction and character categories**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

The algorithms for text beyond single characters: making two spellings of the same text equal, and finding where a visible character, a word or a sentence ends, where a line may break, and in which order text is shown. The data is Unicode 18.0.

## Features

- The four normalization forms: NFC, NFD, NFKC and NFKD
- Boundaries of visible characters, words and sentences (UAX #29)
- The general category of any character, and its script
- The order of Arabic text with Latin letters and numbers (UAX #9)
- The places where a line may break (UAX #14)
- How Arabic letters connect to the ones beside them
- The standard `U+0041` spelling of a character

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add unicode_algorithms
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `unicode_algorithms.normalization` | `خوارزميات_يونيكود.تطبيع` | Normalization |
| `unicode_algorithms.grapheme` | `خوارزميات_يونيكود.عناقيد` | Visible character boundaries |
| `unicode_algorithms.word_boundary` | `خوارزميات_يونيكود.حدود_الكلمات` | Word boundaries |
| `unicode_algorithms.sentence_boundary` | `خوارزميات_يونيكود.حدود_الجمل` | Sentence boundaries |
| `unicode_algorithms.general_category` | `خوارزميات_يونيكود.الفئة_العامة` | General categories |
| `unicode_algorithms.script` | `خوارزميات_يونيكود.نظام_الكتابة` | The script of a character |
| `unicode_algorithms.bidi` | `خوارزميات_يونيكود.اتجاه` | The direction of text and its visual order |
| `unicode_algorithms.line_break` | `خوارزميات_يونيكود.فواصل_الأسطر` | Where lines may break |
| `unicode_algorithms.joining` | `خوارزميات_يونيكود.وصل_الحروف` | How letters connect |
| `unicode_algorithms.code_point_text` | `خوارزميات_يونيكود.نص_نقطة` | The `U+` spelling |
| `unicode_algorithms.algorithms.normalization_engine` | `خوارزميات_يونيكود.خوارزميات.محرك_التطبيع` | The normalization algorithm |
| `unicode_algorithms.algorithms.canonical_order` | `خوارزميات_يونيكود.خوارزميات.ترتيب_قانوني` | Ordering of combining marks |
| `unicode_algorithms.algorithms.hangul` | `خوارزميات_يونيكود.خوارزميات.هانغول` | Composing and decomposing Hangul syllables |
| `unicode_algorithms.algorithms.segmentation_engine` | `خوارزميات_يونيكود.خوارزميات.محرك_التقطيع` | The boundary rules |
| `unicode_algorithms.data.normalization` | `خوارزميات_يونيكود.بيانات.تطبيع` | Normalization tables |
| `unicode_algorithms.data.segmentation` | `خوارزميات_يونيكود.بيانات.تقطيع` | Boundary tables |
| `unicode_algorithms.data.script` | `خوارزميات_يونيكود.بيانات.نظام_الكتابة` | The script table |
| `unicode_algorithms.data.bidi` | `خوارزميات_يونيكود.بيانات.اتجاه` | Direction and bracket tables |
| `unicode_algorithms.data.line_break` | `خوارزميات_يونيكود.بيانات.فواصل_الأسطر` | The line break table |
| `unicode_algorithms.data.joining` | `خوارزميات_يونيكود.بيانات.وصل_الحروف` | The joining table |

## Notes

- Boundaries are counted in characters (code points), not bytes.
- Word boundaries follow the default rules, which do not split languages written without spaces.
- Direction levels work on one paragraph, line breaks on the whole text.
- Text is never normalized implicitly; the program asks for it.

## Dependencies

Installed automatically: [data_encoding](https://github.com/supax0/data_encoding)

## License

[MIT](../../LICENSE)
