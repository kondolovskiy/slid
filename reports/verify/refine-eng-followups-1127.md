# Верифікація: refine-eng-followups-1127 (eng 4–11 кл., точкові правки)

Верифікатор: verifier-refine-eng-followups-1127, 2026-11-30. Скіли content-verify (+ «Англійська»), math-pool-diag §2в (пули). Обсяг — лише `git diff -- content/eng/` (14 розділів, 9 пулів).

**Вердикт: прийнято.** Відкритих ❌ немає. Дві дрібні правки внесено самостійно (нижче). Статуси уроків і пулів лишаються `verified`.

## 1. Факти й норма (джерела відкрито в цій сесії)

| Твердження | Джерела | Вердикт |
|---|---|---|
| banana — наголос на 2-му складі в BrE і AmE (`ba\|+na\|na`) | CD https://dictionary.cambridge.org/dictionary/english/banana — UK /bəˈnɑː.nə/, US /bəˈnæn.ə/; OALD https://www.oxfordlearnersdictionaries.com/definition/english/banana — /bəˈnɑːnə/, /bəˈnænə/ | ✅ |
| perform — 2-й склад (`per\|+form`) | CD https://dictionary.cambridge.org/dictionary/english/perform — UK /pəˈfɔːm/, US /pɚˈfɔːrm/; OALD https://www.oxfordlearnersdictionaries.com/definition/english/perform — /pəˈfɔːm/, /pərˈfɔːrm/ | ✅ |
| advice — 2-й склад (`ad\|+vice`) | CD https://dictionary.cambridge.org/dictionary/english/advice — UK, US /ədˈvaɪs/; OALD https://www.oxfordlearnersdictionaries.com/definition/english/advice — /ədˈvaɪs/ (обидві) | ✅ |
| photographer — 2-й склад (`pho\|+tog\|ra\|pher`) | CD https://dictionary.cambridge.org/dictionary/english/photographer — /fəˈtɒɡ.rə.fər/, US /fəˈtɑː.ɡrə.fɚ/; OALD https://www.oxfordlearnersdictionaries.com/definition/english/photographer — /fəˈtɒɡrəfə(r)/, /fəˈtɑːɡrəfər/ | ✅ |
| admire — 2-й склад (`ad\|+mire`) | CD https://dictionary.cambridge.org/dictionary/english/admire — /ədˈmaɪər/, US /ədˈmaɪr/; OALD https://www.oxfordlearnersdictionaries.com/definition/english/admire — /ədˈmaɪə(r)/, /ədˈmaɪər/ | ✅ |
| Площа України «more than 600,000 km²» (e8s8 ×3, як e8s7 і facts/eng-3 №221) | en.wiki https://en.wikipedia.org/wiki/Ukraine — 603,628 km²; uk.wiki https://uk.wikipedia.org/wiki/Україна — 603 700; CIA Factbook (через WebSearch, https://www.cia.gov/the-world-factbook/about/archives/2022/countries/ukraine/ ; https://www.indexmundi.com/ukraine/area.html) — 603,550 sq km. Усі > 600 000 | ✅ |
| `title` джерела П1407 у pe10s1–s6, pe11s1–s2 — дослівно за facts/eng.md «Джерела» | PDF https://osvita.ua/doc/files/news/589/58921/inozemni-movi-10-11-19_09_2017.pdf — с. 22 «10-ий клас … Тематика ситуативного … Мовленнєві функції», с. 23 граматика 10 кл. і «11-ий клас»; сторінка https://osvita.ua/school/program/program-10-11/58921/ — «ІНОЗЕМНІ МОВИ (рівень стандарту, профільний рівень). Програма для 10-11-х класів» | ✅ (див. ⚠️ для куратора нижче) |
| Шапки-коментарі g7-e7s5 (с. 32), g8-e8s6 (с. 33), МП-ІМ | повторно не відкривав: коментар у коді, на зміст і дітей не впливає; автор звірив за PDF (SHA-1 43925b25…) | — (не оцінювалось) |

**⚠️ для куратора (не блокує):** титульна сторінка PDF П1407 має назву «Навчальні програми з іноземних мов для загальноосвітніх навчальних закладів і спеціалізованих шкіл із поглибленим вивченням іноземних мов, 10–11 класи» — саме таку, що була в pe10s1/s2, pe11s1/s2 до правки. Назва в facts/eng.md («Навчальна програма «Іноземні мови. 10–11 класи (рівень стандарту, профільний рівень)»») — з назви сторінки osvita.ua. Обидві описують той самий документ; уніфікація за реєстром (AGENTS.md §4 п. 3) коректна. Чи уточнювати реєстр — вирішує куратор.

Авторське право: новий фрагмент ≥ 12 слів — e6s4l1 «I played basketball and football when I was younger, but now I don’t do much sport» — WebSearch з лапками: збігів з підручниками чи словниками немає (лише форумні дописи довільними словами). Решта нових речень коротші за 12 слів або побудовані зі старих.

## 2. Завдання: розв'язано самостійно, опора (D-019)

| Завдання | Моя відповідь / друга правильна | Опора | Вердикт |
|---|---|---|---|
| e4s3 gaps «Emma writes about her friends and her brother Tom» | plays, goes, does, go — збігається; друга правильна немає | правило he/she -s у цьому уроці | ✅ |
| e4s8 gaps-записка (концерт) | Sorry / See you — збігається | правило «Sorry, I can’t come…» | ✅ (ім'я змінено мною, §3) |
| e5s1 build «Have you got any cousins?» | єдиний порядок; «two cousins, Jack and Leah» узгоджене з any cousins | правило уроку | ✅ |
| e5s6l2 choice (Ostap, football) | I love playing football — збігається | шкала ●●● на екрані | ✅ |
| e5s6l5 hyp (Daryna) | Good idea! — `hyp: true`, he → she виправлено автором | — | ✅ |
| e6s2l1 stress | chem, news, na, green — збігається; не всі на 1-му складі | info: усі чотири підкреслені, ba<u>na</u>nas — у списку магазинів перед вправою; fbBad «the list of shops» — точний | ✅ |
| e6s4l1 фінал gaps | do, plays, athletics, take — ключі ті самі; «now» не створює другої відповіді | урок | ✅ |
| e6s5l7 Task 6 choice | ключ не змінено; сюжет узгоджено з Task 3 (тато має квитки на суботу, у неділю — квитки назад у Chernihiv) | — | ✅ |
| e7s4l2 stress | au, form, in, cur — збігається; fbText виправлено з «all three» | per<u>form</u> підкреслено в info перед вправою | ✅ |
| e7s5l3 gaps `didn’t {*use\|using\|uses}` | use; using/uses однозначно хибні; спірне «didn’t used to» прибрано — коректно | info «didn’t use to (no -d!)» | ✅ |
| e8s2l1 stress | life, vice, ex, en — збігається; fbBad перелічує всі чотири | ad<u>vice</u> підкреслено в info про should (екран перед вправою), решта — у правилах l1 | ✅ |
| e8s2l6 word «the most … activity» | popular; common, liked — у ключі; інших природних для 8 кл. немає | «more than any other activity» на екрані | ✅ |
| e8s3l1 stress | news, tog, jour, por — збігається | pho<u>tog</u>rapher підкреслено в info перед вправою | ✅ |
| e8s8 (3 екрани з площею) | ключі не змінено; «more than 600,000» не впливає на порівняння | дані на екрані | ✅ |
| e10s2l1 stress | dis, mire, ath, ti — збігається | ad<u>mire</u> у рядку наголосів info; слово — у визначенні role model | ✅ |
| pe6s3 a62 choice | a piece of chocolate cake — збігається; steps не залежать від зміненого речення | текст на екрані | ✅ |
| pe10s1–s6, pe11s1–s2 | змінено лише `title` (`program: true`) | — | ✅ |

## 3. Канон героїв (glossary/eng-heroes.md, grep по content/eng/)

- Tom катається (e4s3) — канон «skater», e5s6 «Tom can skate very well» ✅. Daryna (e5s6l5) — однокласниця Andrii з e5s2, раніше за e5s6 ✅. Ostap (e5s6l2) — football-хобі (pool-g4-e4s3, e6s4) ✅; дрібне: pool-g4-e4s3 «I play it on Mondays and Thursdays» vs e5s6 «every day» — різні роки, не суперечність.
- Leah — кузина Emma (19, e10s8, north of England); Jack — син Aunt Lucy (e4s1). «Two cousins, Jack and Leah» не суперечить нічому ✅.
- Grandad Emma (cook, живе в її місті) готує roast у себе (pe6s3 a62 = фінал e6s3l6 «at Grandad’s house») ✅.
- Taras: 4–5 кл. basketball і football (e4s3, pool-g4-e4s3, pool-g4-e4s5, e5s4), 6 кл. «played … when I was younger», 7 кл. athletics club ✅.
- **❌→ виправлено:** e4s8 записка «Bohdan … can’t come to the school concert. I’m ill» суперечила пулу того ж уроку pool-g4-e4s8 a15 (той самий концерт у п'ятницю: «Zoriana … I’m ill», «Bohdan: Yes, I can. See you on Friday!»). Замінено Bohdan → **Zoriana** (однокласниця Andrii, Kyiv, канон), hint «What does she say?». Ключі не змінено.

## 4. used to

- 6 кл.: used to не вживається (grep g4–g6, diag-g6, pool-g6 — 0) ✅; e6s4l1 — past simple.
- **⚠️→ виправлено:** e7s5l2 lead «Taras used to play football and basketball…» стояв на урок раніше, ніж used to вводиться (e7s5l3). Замінено на «Taras played football and basketball when he was younger, but now he doesn’t do much sport.» — так само, як e6s4l1; оцінюваних завдань не зачіпає.

## 5. Правки верифікатора
1. content/eng/g4-e4s8.js — Bohdan → Zoriana (body, text, hint; he → she).
2. content/eng/g7-e7s5.js — e7s5l2 lead без used to.

validate --section (e4s3, e4s8, e5s1, e5s6, e6s2, e6s4, e6s5, e7s4, e7s5, e8s2, e8s3, e8s6, e8s8, e10s2) і --pool (pe6s3, pe10s1–s6, pe11s1–s2) — 0 помилок, 0 попереджень. Плейтест не запускав (Python-модуля playwright у контейнері може не бути; зміни лише текстові й у ключах `stress`/`word`).

## 6. Потребує людини
Нічого блокувального. П. 5–7 задачі (past participle, примітка КМУ55, sun.svg) і далі чекають рішень людини — поза цією верифікацією. Для TQ-158 оновити текст (дистрактор used прибрано з e7s5l3).
