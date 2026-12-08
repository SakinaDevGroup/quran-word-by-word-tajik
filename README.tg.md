# Тарҷумаи калима ба калимаи Қуръон бо забони тоҷикӣ (кириллӣ)

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <b>Тоҷикӣ</b></p>

**Маънои ҳар калимаи Қуръон бо забони тоҷикӣ (хатти кириллӣ): 77 429 калимаи ҳамаи 114 сура ва 6 236 оят. Барои ҳар калима матни арабӣ (хатти усмонӣ), маънои тоҷикӣ ва транслитератсияи лотинӣ дода шудааст. Маълумоти кушода дар шаклҳои JSON, CSV ва SQLite.**

| | |
|---|---|
| **GitHub** | https://github.com/SakinaDevGroup/quran-word-by-word-tajik |
| **Hugging Face** | https://huggingface.co/datasets/SakinaDevGroup/quran-word-by-word-tajik |
| **Боргирӣ (zip: JSON + SQLite)** | [quran.word.by.word.tajik.zip](https://github.com/SakinaDevGroup/quran-word-by-word-tajik/releases/download/v1.1/quran.word.by.word.tajik.zip) |
| **Дар барнома** | [SAKINA Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) (Windows, macOS) |

## Намуна: сураи Фотиҳа, 1:1 ва 1:7

| Арабӣ | Тоҷикӣ | Транслитератсия |
|---|---|---|
| بِسْمِ | ба номи | bis'mi |
| ٱللَّهِ | Худованд | l-lahi |
| ٱلرَّحْمَـٰنِ | Бахшанда | l-raḥmāni |
| ٱلرَّحِيمِ | Меҳрубон | l-raḥīmi |

| صِرَٰطَ | ٱلَّذِينَ | أَنْعَمْتَ | عَلَيْهِمْ | غَيْرِ | ٱلْمَغْضُوبِ | عَلَيْهِمْ | وَلَا | ٱلضَّآلِّينَ |
|---|---|---|---|---|---|---|---|---|
| роҳи | касоне, ки | неъмат додӣ | ба онҳо | на | ғазабшудагон | бар онҳо | ва на | гумроҳон |

## Файлҳо

| Файл | Чист |
|---|---|
| [data/quran-word-by-word-tajik.json](data/quran-word-by-word-tajik.json) | Ҳамаи 77 429 калима, барои ҳар калима як объект (20 МБ) |
| [data/quran-word-by-word-tajik.csv](data/quran-word-by-word-tajik.csv) | Ҳамин маълумот ба шакли ҷадвал: location, surah, ayah, position, arabic, tajik, transliteration |
| [data/quran-word-by-word-tajik.db](data/quran-word-by-word-tajik.db) | Пойгоҳи SQLite, ҷадвали `words` |
| [corrections/izofa.tsv](corrections/izofa.tsv) | 2 069 калимае, ки изофаи «‑и» гирифтанд (пеш → баъд) |
| [corrections/from-arabic.tsv](corrections/from-arabic.tsv) | 216 маъное, ки аз рӯи матни аслии арабӣ навишта шуд |
| [corrections/place-fixes.tsv](corrections/place-fixes.tsv) | 685 ислоҳи санҷидашуда дар ҷойҳои алоҳида |
| [corrections/capital-letters.tsv](corrections/capital-letters.tsv) | 1 024 номи Аллоҳ ва 51 номи хоси дигар, ки бо ҳарфи калон навишта шуданд (пеш → баъд) |
| Файли релиз `quran.word.by.word.tajik.zip` | `quran_wbw_tg.json` + `quran_wbw_tg.db` (барнома онро ба ҳамин шакл боргирӣ мекунад) |

## Шакли маълумот

JSON: барои ҳар калима як объект, бо тартиби Қуръон.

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

| Майдон | Маъно |
|---|---|
| `location` | `сура:оят:калима` |
| `surah`, `ayah`, `position` | Рақамҳо; `position` рақами калима дар оят аст, аз 1 сар карда |
| `arabic` | Калимаи арабӣ бо хатти усмонӣ (бо аломатҳои вақф, чунон ки дар Мусҳаф аст) |
| `translation` | Маънои тоҷикӣ. Агар як ибораи тоҷикӣ маънои ду калимаи арабиро диҳад, он дар назди ҳар ду калима меистад |
| `transliteration` | Транслитератсияи лотинии калимаи арабӣ |

SQLite: `words(id, location UNIQUE, surah, ayah, position, char_type, arabic, translation, translation_lang, is_fallback, transliteration)`, бо индекс аз рӯи `(surah, ayah)`.

## Чӣ тавр сохта шуд ва аз кадом маълумот

1. **Маълумоти аслӣ.** Тарҷумаи калима ба калимаи форсӣ [SakinaDevGroup/quran-word-by-word-farsi](https://github.com/SakinaDevGroup/quran-word-by-word-farsi) (v1.0). Тақсими калимаҳо, матни арабӣ ва транслитератсия бе тағйир аз он гирифта шуданд. **Матни арабии Қуръон дар ҳеҷ ҷо тағйир дода нашудааст.**
2. **Аз хатти форсӣ ба хатти кириллии тоҷикӣ.** Ҳар маънои форсӣ калима ба калима бо луғати форсӣ‑тоҷикие, ки барои ҳамин маҷмӯа тартиб дода шуд, бо хатти кириллӣ навишта шуд. Дар хатти форсӣ садонокҳои кӯтоҳ навишта намешаванд, бинобар ин калимаҳои якхелнавис (масалан, مثل: «мисли» ё «масал») дар ҳар ҷо аз рӯи матн санҷида шуданд.
3. **Изофа.** Дар хатти форсӣ изофа навишта намешавад, вале дар хатти тоҷикӣ навишта мешавад: «ба ном» → «ба номи», «рӯз» → «рӯзи», «роҳ касоне, ки» → «роҳи касоне, ки». Изофа дар ҷое илова шуд, ки калимаи арабӣ узви якуми таркиби изофӣ аст: исм бе «ал», бе танвин ва бе ҷонишин, ки пас аз он узви дуюм меояд. Грамматикаи ҳар калима аз морфологияи [Quranic Arabic Corpus](https://corpus.quran.com) гирифта шуд. Он танҳо ҳамчун манбаи маълумот истифода шуд, худи маълумоти он дар ин ҷо нест. Рӯйхат: [corrections/izofa.tsv](corrections/izofa.tsv).
4. **Санҷиш бо матни аслии арабӣ.** Дар ҷое, ки дар манбаи форсӣ маъно набуд (`0`, `<null>`) ё маъноҳо як калима ҷой иваз карда буданд, маъно аз рӯи матни арабӣ навишта шуд. Чунин калимаҳо 216 то мебошанд ([corrections/from-arabic.tsv](corrections/from-arabic.tsv)). Дигар хатоҳои манбаъ дар ҷойи худ ислоҳ шуданд. Масалан, барои قَوْمِ مُوسَىٰٓ («қавми Мусо») «қавми ман» навишта шуда буд, акнун «қавми» аст ([corrections/place-fixes.tsv](corrections/place-fixes.tsv)).
5. **Ҳарфи калон дар номҳо.** Номҳо ва сифатҳои Аллоҳ бо ҳарфи калон навишта мешаванд — «Бахшанда», «Меҳрубон», «Шикастнопазир», «Ҳаким», «Доно» — дар ҳамаи 1 024 ҷое, ки калимаи арабӣ ба Аллоҳ ишора мекунад. Ҳар ҷо аз рӯи матни арабӣ санҷида шуд: ҳамон калимаҳои арабӣ, ки дар бораи одамон ё чизҳо омадаанд, бо ҳарфи хурд мемонанд (ٱلْعَزِيزِ дар бораи ҳокими Миср, سَـٰحِرٍ عَلِيمٍ «ҷодугари доно», عَذَابٌ عَظِيمٌ «азоби бузург»). Номҳои хоси дигар, ки пештар танҳо шарҳ дода шуда буданд, акнун пурра навишта шуданд — «Лот», «Уззо», «эй Молик», «Масҷид-ул-ҳаром», «Рӯҳ-ул-қудс», «Қадр» (97:1). Рӯйхат: [corrections/capital-letters.tsv](corrections/capital-letters.tsv).

Маъноҳо аз паи тарҷумаи калима ба калимаи форсӣ мераванд ва ба калимаҳои арабӣ наздиканд. Ин барои фаҳмидани калимаҳо ёрӣ медиҳад, вале тарҷумаи пурраи Қуръон нест.

## Версияҳо

| Версия | Тағйирот |
|---|---|
| v1.1 | Номҳои Аллоҳ ва номҳои хос бо ҳарфи калон ([corrections/capital-letters.tsv](corrections/capital-letters.tsv)) |
| v1.0 | Нашри аввал (бо v1.1 иваз ва нест карда шуд) |

## Истифода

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

## Ишора ба манбаъ

Ин маҷмӯаро **SAKINA DevGroup** барои SAKINA Quran Desktop омода кардааст. Агар ин маълумотро истифода баред, лутфан ба ин махзан (`SakinaDevGroup/quran-word-by-word-tajik`) ва ба маҷмӯаи аслии форсӣ ишора кунед. Ислоҳҳои шумо бо хушнудӣ қабул мешаванд: issue кушоед ва `location` ва калимаи арабиро нависед.
