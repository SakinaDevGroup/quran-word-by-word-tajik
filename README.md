# Quran Word by Word — Tajik (Cyrillic)

<p align="center"><b>English</b> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="README.tg.md">Тоҷикӣ</a></p>

**The meaning of every word of the Qur’an in Tajik (Cyrillic script): 77,429 words of all 114 surahs and 6,236 ayahs, each with the Arabic word (Uthmani script), its Tajik meaning and a Latin transliteration. Open data in JSON, CSV and SQLite.**

*Тарҷумаи калима ба калимаи Қуръон бо забони тоҷикӣ · Пословный перевод Корана на таджикский язык*

| | |
|---|---|
| **GitHub** | https://github.com/SakinaDevGroup/quran-word-by-word-tajik |
| **Hugging Face** | https://huggingface.co/datasets/SakinaDevGroup/quran-word-by-word-tajik |
| **Download (zip: JSON + SQLite)** | [quran.word.by.word.tajik.zip](https://github.com/SakinaDevGroup/quran-word-by-word-tajik/releases/download/v1.1/quran.word.by.word.tajik.zip) |
| **Used in** | [SAKINA Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) (Windows, macOS) |

## Example — Al-Fatiha 1:1 and 1:7

| Arabic | Tajik | Transliteration |
|---|---|---|
| بِسْمِ | ба номи | bis'mi |
| ٱللَّهِ | Худованд | l-lahi |
| ٱلرَّحْمَـٰنِ | Бахшанда | l-raḥmāni |
| ٱلرَّحِيمِ | Меҳрубон | l-raḥīmi |

| صِرَٰطَ | ٱلَّذِينَ | أَنْعَمْتَ | عَلَيْهِمْ | غَيْرِ | ٱلْمَغْضُوبِ | عَلَيْهِمْ | وَلَا | ٱلضَّآلِّينَ |
|---|---|---|---|---|---|---|---|---|
| роҳи | касоне, ки | неъмат додӣ | ба онҳо | на | ғазабшудагон | бар онҳо | ва на | гумроҳон |

## Files

| File | What it is |
|---|---|
| [data/quran-word-by-word-tajik.json](data/quran-word-by-word-tajik.json) | All 77,429 words, one object per word (20 MB) |
| [data/quran-word-by-word-tajik.csv](data/quran-word-by-word-tajik.csv) | The same as a table: location, surah, ayah, position, arabic, tajik, transliteration |
| [data/quran-word-by-word-tajik.db](data/quran-word-by-word-tajik.db) | SQLite database, table `words` |
| [corrections/izofa.tsv](corrections/izofa.tsv) | 2,069 words that received the Tajik izofa «‑и» (before → after) |
| [corrections/from-arabic.tsv](corrections/from-arabic.tsv) | 216 meanings written from the Arabic original |
| [corrections/place-fixes.tsv](corrections/place-fixes.tsv) | 685 reviewed corrections at single places |
| [corrections/capital-letters.tsv](corrections/capital-letters.tsv) | 1,024 names of Allah and 51 other proper names written with a capital letter (before → after) |
| Release asset `quran.word.by.word.tajik.zip` | `quran_wbw_tg.json` + `quran_wbw_tg.db` (the form the app downloads) |

## Format

JSON — one object per word, in Qur’an order:

```json
{
 "location": "1:1:1",
 "surah": 1,
 "ayah": 1,
 "position": 1,
 "char_type": "word",
 "arabic": "بِسْمِ",
 "translation": "ба номи",
 "translation_lang": "tajik",
 "is_fallback": false,
 "transliteration": "bis'mi"
}
```

| Field | Meaning |
|---|---|
| `location` | `surah:ayah:word` |
| `surah`, `ayah`, `position` | Numbers; `position` counts the words of the ayah from 1 |
| `arabic` | The Arabic word in Uthmani script (with pause marks where the Mushaf has them) |
| `translation` | The Tajik meaning. Where one Tajik phrase covers two Arabic words, both words carry it |
| `transliteration` | Latin transliteration of the Arabic word |

SQLite: `words(id, location UNIQUE, surah, ayah, position, char_type, arabic, translation, translation_lang, is_fallback, transliteration)` with an index on `(surah, ayah)`.

## How it was made — sources

1. **Source data.** The Persian (Farsi) word-by-word set [SakinaDevGroup/quran-word-by-word-farsi](https://github.com/SakinaDevGroup/quran-word-by-word-farsi) (v1.0). The word division, the Arabic text and the transliteration are taken from it unchanged. **The Arabic text of the Qur’an is not changed anywhere.**
2. **Persian → Tajik Cyrillic.** Every Persian meaning was written in Tajik Cyrillic letters word by word with a Persian–Tajik word list made for this set. Persian script does not write short vowels, so words that look the same (for example مثل — «мисли» / «масал») were checked in context, place by place.
3. **Izofa.** Persian script does not write the izofa, but Tajik does: «ба ном» → «ба номи», «рӯз» → «рӯзи», «роҳ касоне, ки» → «роҳи касоне, ки». The izofa was added where the Arabic word is the first term of a construct (iḍāfa): a noun without al‑, tanween or a pronoun, followed by its second term. The grammar of each word was taken from the [Quranic Arabic Corpus](https://corpus.quran.com) morphology (used only as a reference; none of its data is copied here). List: [corrections/izofa.tsv](corrections/izofa.tsv).
4. **Checked against the Arabic original.** Where the Persian source has no meaning (`0`, `<null>`) or has the meanings moved by one word, the meaning was written from the Arabic — 216 words ([corrections/from-arabic.tsv](corrections/from-arabic.tsv)). Other mistakes of the source were corrected at their places, for example «қавми ман» (“my people”) for قَوْمِ مُوسَىٰٓ (“the people of Musa”) → «қавми» ([corrections/place-fixes.tsv](corrections/place-fixes.tsv)).
5. **Capital letters for names.** The names and attributes of Allah are written with a capital letter — «Бахшанда», «Меҳрубон», «Шикастнопазир», «Ҳаким», «Доно» — in all 1,024 places where the Arabic word refers to Allah. Each place was checked in its Arabic context: the same Arabic words used for people or things stay lowercase (ٱلْعَزِيزِ for the governor of Egypt, سَـٰحِرٍ عَلِيمٍ “a learned sorcerer”, عَذَابٌ عَظِيمٌ “a great punishment”). Other proper names that were only described are now written out — «Лот», «Уззо», «эй Молик», «Масҷид-ул-ҳаром», «Рӯҳ-ул-қудс», «Қадр» (97:1). List: [corrections/capital-letters.tsv](corrections/capital-letters.tsv).

The meanings follow the Persian word-by-word translation and stay close to the Arabic words; they are an aid to understanding, not a full translation of the Qur’an.

## Versions

| Version | Changes |
|---|---|
| v1.1 | Names of Allah and proper names with capital letters ([corrections/capital-letters.tsv](corrections/capital-letters.tsv)) |
| v1.0 | First release (replaced by v1.1 and removed) |

## Use

Python:

```python
import json
words = json.load(open("data/quran-word-by-word-tajik.json", encoding="utf-8"))
ayah = [w for w in words if (w["surah"], w["ayah"]) == (1, 1)]
print(" | ".join(f'{w["arabic"]} — {w["translation"]}' for w in ayah))
```

SQLite:

```sql
SELECT arabic, translation FROM words WHERE surah = 1 AND ayah = 1 ORDER BY position;
```

## Credit

Made by **SAKINA DevGroup** for SAKINA Quran Desktop. If you use the data, please credit this repository (`SakinaDevGroup/quran-word-by-word-tajik`) and the Persian source set. Corrections are welcome — open an issue with the `location` and the Arabic word.
