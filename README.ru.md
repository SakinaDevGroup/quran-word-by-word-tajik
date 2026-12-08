# Пословный перевод Корана на таджикский язык (кириллица)

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <b>Русский</b> &nbsp;·&nbsp; <a href="README.tg.md">Тоҷикӣ</a></p>

**Значение каждого слова Корана на таджикском языке (кириллица): 77 429 слов всех 114 сур и 6 236 аятов. У каждого слова есть арабский текст (усмани), таджикское значение и латинская транслитерация. Открытые данные в форматах JSON, CSV и SQLite.**

| | |
|---|---|
| **GitHub** | https://github.com/SakinaDevGroup/quran-word-by-word-tajik |
| **Hugging Face** | https://huggingface.co/datasets/SakinaDevGroup/quran-word-by-word-tajik |
| **Скачать (zip: JSON + SQLite)** | [quran.word.by.word.tajik.zip](https://github.com/SakinaDevGroup/quran-word-by-word-tajik/releases/download/v1.1/quran.word.by.word.tajik.zip) |
| **Используется в** | [SAKINA Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) (Windows, macOS) |

## Пример: аль-Фатиха 1:1 и 1:7

| Арабский | Таджикский | Транслитерация |
|---|---|---|
| بِسْمِ | ба номи | bis'mi |
| ٱللَّهِ | Худованд | l-lahi |
| ٱلرَّحْمَـٰنِ | Бахшанда | l-raḥmāni |
| ٱلرَّحِيمِ | Меҳрубон | l-raḥīmi |

| صِرَٰطَ | ٱلَّذِينَ | أَنْعَمْتَ | عَلَيْهِمْ | غَيْرِ | ٱلْمَغْضُوبِ | عَلَيْهِمْ | وَلَا | ٱلضَّآلِّينَ |
|---|---|---|---|---|---|---|---|---|
| роҳи | касоне, ки | неъмат додӣ | ба онҳо | на | ғазабшудагон | бар онҳо | ва на | гумроҳон |

## Файлы

| Файл | Что это |
|---|---|
| [data/quran-word-by-word-tajik.json](data/quran-word-by-word-tajik.json) | Все 77 429 слов, по объекту на слово (20 МБ) |
| [data/quran-word-by-word-tajik.csv](data/quran-word-by-word-tajik.csv) | То же в виде таблицы: location, surah, ayah, position, arabic, tajik, transliteration |
| [data/quran-word-by-word-tajik.db](data/quran-word-by-word-tajik.db) | База SQLite, таблица `words` |
| [corrections/izofa.tsv](corrections/izofa.tsv) | 2 069 слов, получивших таджикскую изофу «‑и» (до → после) |
| [corrections/from-arabic.tsv](corrections/from-arabic.tsv) | 216 значений, написанных по арабскому оригиналу |
| [corrections/place-fixes.tsv](corrections/place-fixes.tsv) | 685 проверенных исправлений в отдельных местах |
| [corrections/capital-letters.tsv](corrections/capital-letters.tsv) | 1 024 имени Аллаха и 51 другое имя собственное с заглавной буквы (до → после) |
| Файл релиза `quran.word.by.word.tajik.zip` | `quran_wbw_tg.json` + `quran_wbw_tg.db` (в этом виде его скачивает приложение) |

## Формат

JSON: по объекту на каждое слово, в порядке Корана.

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

| Поле | Значение |
|---|---|
| `location` | `сура:аят:слово` |
| `surah`, `ayah`, `position` | Номера; `position` — номер слова в аяте, считая с 1 |
| `arabic` | Арабское слово письмом усмани (со знаками остановки, как в Мусхафе) |
| `translation` | Таджикское значение. Если одна таджикская фраза передаёт два арабских слова, она стоит у обоих |
| `transliteration` | Латинская транслитерация арабского слова |

SQLite: `words(id, location UNIQUE, surah, ayah, position, char_type, arabic, translation, translation_lang, is_fallback, transliteration)`, индекс по `(surah, ayah)`.

## Как сделано и на основе каких данных

1. **Исходные данные.** Персидский (фарси) пословный перевод [SakinaDevGroup/quran-word-by-word-farsi](https://github.com/SakinaDevGroup/quran-word-by-word-farsi) (v1.0). Деление на слова, арабский текст и транслитерация взяты из него без изменений. **Арабский текст Корана нигде не изменён.**
2. **С персидского письма на таджикскую кириллицу.** Каждое персидское значение записано таджикской кириллицей слово за словом по персидско-таджикскому словнику, составленному для этого набора. Персидское письмо не обозначает краткие гласные, поэтому одинаково пишущиеся слова (например, مثل: «мисли» или «масал») проверены по контексту в каждом месте.
3. **Изофа.** В персидском письме изофа не пишется, а в таджикском пишется: «ба ном» → «ба номи», «рӯз» → «рӯзи», «роҳ касоне, ки» → «роҳи касоне, ки». Изофа добавлена там, где арабское слово стоит первым членом сочетания иḍāфа: существительное без артикля аль‑, без танвина и местоимения, за которым идёт второй член. Грамматика каждого слова взята из морфологии [Quranic Arabic Corpus](https://corpus.quran.com). Она использована только как справка, сами её данные сюда не скопированы. Список: [corrections/izofa.tsv](corrections/izofa.tsv).
4. **Сверка с арабским оригиналом.** Там, где в персидском источнике значения нет (`0`, `<null>`) или значения сдвинуты на одно слово, значение написано по арабскому тексту. Таких слов 216 ([corrections/from-arabic.tsv](corrections/from-arabic.tsv)). Другие ошибки источника исправлены на месте. Например, у قَوْمِ مُوسَىٰٓ («народ Мусы») стояло «қавми ман» («мой народ»), теперь «қавми» ([corrections/place-fixes.tsv](corrections/place-fixes.tsv)).
5. **Заглавные буквы в именах.** Имена и атрибуты Аллаха пишутся с заглавной буквы — «Бахшанда», «Меҳрубон», «Шикастнопазир», «Ҳаким», «Доно» — во всех 1 024 местах, где арабское слово относится к Аллаху. Каждое место проверено по арабскому контексту: те же арабские слова о людях и вещах остаются со строчной (ٱلْعَزِيزِ о правителе Египта, سَـٰحِرٍ عَلِيمٍ «знающий колдун», عَذَابٌ عَظِيمٌ «великое наказание»). Другие имена собственные, которые раньше были только описаны, теперь написаны полностью — «Лот», «Уззо», «эй Молик», «Масҷид-ул-ҳаром», «Рӯҳ-ул-қудс», «Қадр» (97:1). Список: [corrections/capital-letters.tsv](corrections/capital-letters.tsv).

Значения следуют персидскому пословному переводу и держатся близко к арабским словам. Это помощь в понимании, а не полный перевод Корана.

## Версии

| Версия | Изменения |
|---|---|
| v1.1 | Имена Аллаха и имена собственные с заглавной буквы ([corrections/capital-letters.tsv](corrections/capital-letters.tsv)) |
| v1.0 | Первый выпуск (заменён v1.1 и удалён) |

## Использование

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

## Указание источника

Набор подготовлен **SAKINA DevGroup** для SAKINA Quran Desktop. Если вы используете эти данные, укажите этот репозиторий (`SakinaDevGroup/quran-word-by-word-tajik`) и персидский исходный набор. Исправления приветствуются: откройте issue и укажите `location` и арабское слово.
