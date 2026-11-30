---
claimed_from: todo
claimed_at: 2026-11-30T06:27:27.513Z
id: refine-eng-followups-1127
type: refine
subject: eng
depends_on: []
status: done
claimed_by: orchestrator-refine
created: 2026-11-27
source: memory-curate (inbox 19.11–27.11, сесія eng-g7-11)
priority: P3
---
# Англійська 4–11 кл.: хвости після style-sync (герої, терміни, примітки D-057)

Скіл `content-author` (розділ «Англійська»); після правок — `content-verify` іншим агентом. id уроків, вправ і екранів не змінювати (AGENTS.md §4 п. 11). Канон героїв — memory/long/glossary/eng-heroes.md.

1. **Taras і спорт** (style-eng-g7, -g10, -g11): 4–5 кл. — basketball Tue/Fri (e4s3l7), football every day (e5s6l2); 6–7 кл. — «doesn’t do much sport» (e6s4l1, e7s5l2), з 7 кл. — athletics club. Узгодити одним refine (пропозиція: у e6s4l1 / e7s5l2 «doesn’t do much sport *now*» → «used to play…, now…» або прибрати), ключі не змінювати.
2. **Кузени Emma:** e5s1 «I’ve got one cousin, Jack» vs e5s8 «My cousins were there too» і Leah (19, e10s*). Пропозиція — e5s1 «two cousins, Jack and Leah» (перевірити вправи e5s1 на число).
3. **Oksana — професія:** перевірити, що e11s4l2 «I’m thinking of studying art history» читається як хобі / вагання, а e11s8 — остаточно veterinary medicine (style-eng-g11).
4. **Дрібні 4–5 кл.:** Mariia і катання (e4s3 «goes skating» vs e5s6l4 «skate – no»); Bohdan і football (e5s6l5 hyp); Maksym у Kyiv на концерті (e4s8) при Ottawa (e4s7) — «приїжджав у гості» або інше ім'я.
5. **Термін «past participle» в e9s2** (15 разів після містка) — решта 6–10 кл. пишуть «the third form» (verifier-style-eng-g10; TQ-128). Вирівняти або лишити як місток — записати рішення в glossary/eng.md.
6. **Примітка КМУ55 (D-057) — дві форми:** повна «In Ukrainian official documents, … is written …» і скорочена «Official Ukrainian spelling: …» (e11s5l6, e11s7l6). Уніфікувати після відповіді людини (handoff «Відкриті питання»); там само — Bubka / Kharlan, Khmelnytskyi у назві пам'ятника (e7s7).
7. **e5s5 boss T2 match — 4-та пара** (sunny ↔ новий sun.svg) — після рішення про ліцензію власних SVG (decisions.md «Чекає рішення людини»); тоді ж уніфікувати `credits` власних SVG (e5s4, e5s5, e5s7, e6s1).
8. **e6s5l7** — Task 3 «Andrii’s dad has got the tickets» і Task 6 «Andrii is at the ticket office» сюжетно розвести (verifier-style-eng-g6).
9. **e10s1l3** «Yesterday was Ostap’s birthday party» — лист без дати при дні народження 22 July (verifier-e10s1; style-eng-g10 поставив «In July» — перевірити, чи закрито).

Готово: validate --section для змінених розділів 0 помилок; рядок в inbox; верифікатор — інший агент.

## Додано 2026-11-27 (verifier-pe6s1-pe6s2)
- e6s2l1 екран 6 (`stress`, magazine, ключ `mag|a|+zine`): BrE-ключ правильний, але OALD дає AmE-наголос на першому складі — дитина з AmE-вимовою отримає «неправильно» (як weekend, pitfalls-content п. 19). Замінити слово на однозначне за обома нормами (з уроку l1) або дати обидва ключі; точкова верифікація.
- e8s2l1 екран 8 (`stress`): усі слова з наголосом на 1-му складі — відповідь вгадується правилом (pitfalls-content п. 19); e8s2l6 екран 7: «liked» — друга правильна відповідь, додати в ключ (verifier-pe8s2).
- e7s4l2: екран наголосів — та сама вада (verifier-pe7s3-pe7s4).
- e8s3l1: вправа stress з magazine з одним BrE-ключем — та сама вада, що e6s2l1 (verifier-pe8s3-pe8s4).
- Площа України: e8s7 «more than 600,000 km²» vs e8s8l4 «about 600,000 km²» — звести до одного (writer-pe8s7-pe8s8).
- e10s2l1 екран #7 stress: spectator має BrE/AmE розбіжність (OALD US /ˈspekteɪtər/) — замінити слово (верифікатор pe10s2).

## Додано 2026-11-27, сесія 2 (куратор, inbox пулів pe6s1…pe11s8)
- **Уже виправлено оркестратором (лише перевірити при refine, не повторювати):** e11s4l3 фінал `{*inspiring|inspired}` → fascinating|fascinated (inspired — друга правильна, verifier-pe11s4); e8s7l3 info con<u>ti</u>nental → conti<u>nen</u>tal (verifier-pe8s7-pe8s8; після цього continental можна повернути в stress pe8s8 a06); e9s2l7 Task 4 «flying to Kyiv» → «flying to Kraków. Then they’ll take the train to Kyiv.» (verifier-pe9s1-pe9s2 ✅).
- **e7s5l3 #6:** дистрактор «used» після did / didn’t (Did you used to…?) — залежить від TQ-158; замінити на uses / using / was (writer-pe7s5).
- **Шапки-коментарі src (на зміст не впливають):** g7-e7s5.js — функції «надавати оцінку» МП-ІМ с. 32, не 33; g8-e8s6.js — «Шкільне життя» с. 33, не 32 (writer-pe7s5, writer-pe8s6; pdftotext, SHA-1 43925b25…).
- **Emma і Sunday roast (6 кл.):** пул pe6s3 a61/a62 — тато готує вдома; фінал e6s3l6 — «at Grandad’s house»; тато Emma в каноні не описаний (glossary/eng-heroes.md «Не зведено» п. 1). Звести одним формулюванням (verifier-pe6s3-pe6s4).
- **Пули 10 кл.:** `title` джерела `p1407` різний у pe10s2, pe10s4, pe10s5, pe10s6 — уніфікувати дослівно за facts/eng.md «Джерела» (writer-pe10s5; `program: true`, у тренуванні не видно).

## Виконання (4–6 кл.)
- п. 1 ✅ writer-refine-eng-a: e6s4l1 — інтро Taras: «I played basketball and football when I was younger, but now I don’t do much sport. I take photos!»; фінал gaps — «I don’t do much sport now, but I take photos» (ключі ті самі). e5s6l2 екран «love/like» — «Taras likes football a lot. He plays it every day» → **Ostap** (його хобі football — pool pe4s3, e6s4), тож у 4–5 кл. у Тараса лишається basketball Tue/Fri (e4s3l7). Формулювання e7s5l2 (інший агент) — «Taras used to play football and basketball, but now he doesn’t do much sport» — з e6s4l1 узгоджене (used to в 6 кл. ще не вивчено — тому past simple). diag-g6 «I was playing football in the park» (разова гра) не чіпав.
- п. 2 ✅ writer-refine-eng-a: e5s1l2 build — «I’ve got one cousin, Jack» → «I’ve got two cousins, Jack and Leah» (питання «Have you got any cousins?» з числом узгоджене; інших вправ e5s1/pe5s1 про кузенів Emma немає; Jack — син Aunt Lucy, e4s1).
- п. 4 ✅ writer-refine-eng-a: e4s3 (gaps «Emma writes about her friends») Mariia goes skating → **Tom** goes skating, body «…her friends and her brother Tom», fbText; e5s6l5 hyp «Bohdan wants to play [football]» → **Daryna** (she); e4s8 gaps-записка про концерт — Maksym (Ottawa) → **Bohdan from Andrii’s class** (Kyiv; «See you next week» тепер природне). e4s8 Task 2 «Maksym asks: What time is the party?» лишив — питання можна поставити онлайн.
- п. 8 ✅ writer-refine-eng-a: e6s5l7 Task 6 — «On Sunday, Andrii and Dad are at the ticket office in Chernihiv. They need tickets back to Kyiv. The woman speaks very fast…» (Task 3 — квитки тата на суботу — без змін; варіанти й ключ ті самі).
- Додано / e6s2l1 magazine ✅ writer-refine-eng-a: у `stress` magazine → **ba|+na|na** (CD: UK /bəˈnɑː.nə/, US /bəˈnæn.ə/ — наголос на 2-му складі в обох нормах; https://dictionary.cambridge.org/dictionary/english/banana); в info greengrocer’s → «fruit (apples, ba<u>na</u>nas), vegetables», підкреслення з maga<u>zines</u> прибрано; fbText оновлено. Слова ключа: chem|ist, news|a|gent, green|gro|cer — 1-й склад, banana — 2-й (не всі на першому).
- Додано / Emma і Sunday roast ✅ writer-refine-eng-a: pe6s3 a62 «Last Sunday, Grandma and Grandad visited us. Dad cooked a Sunday roast» → «Last Sunday, we visited Grandad. He cooked a Sunday roast at his house» (= фінал e6s3l6 «at Grandad’s house»). a61 лишив: зазвичай roast удома готує тато. Тато Emma вже є в змісті (e4s4 шопінг, e5s8 Christmas pudding, e11s6 зустрічає Andrii) — NOTE в inbox.
- п. 3, 5, 6, 7, 9 — не мої (7–11 кл. / чекають рішення людини: 5, 6, 7 ⏸).
- validate: --section e4s3, e4s8, e5s1, e5s6, e6s2, e6s4, e6s5 і --pool pe6s3 — 0 помилок, 0 попереджень. Потрібна точкова верифікація (content-verify) цих екранів.

## Виконання (7–11 кл.)
writer-refine-eng-b, 2026-11-30. id, ключі прогресу не змінено.
- **П. 1:** e7s5l2 intro — «Taras used to play football and basketball, but now he doesn’t do much sport. This year he wants to try a new sport!» (узгоджено з e6s4l1). У 8–11 кл. інших суперечностей немає (athletics club, «was going to be a footballer» e9s1 — сумісне).
- **П. 3:** перевірено, без змін — e11s4l2 «I’m thinking of studying art history» (вагання), e11s8l4 «apply for veterinary medicine… Art can stay my hobby».
- **П. 9:** закрито («In July, Ostap had a birthday party», e10s1l3).
- **Stress:** e7s4l2 + `per|+form` (у info підкреслено per<u>form</u>); e8s2l1 healthy → `ad|+vice` (підкреслено в info should); e8s3l1 magazine → `pho|+tog|ra|pher` (підкреслено в info); e10s2l1 spectator → `ad|+mire` (і в рядку наголосів info). Наголос однаковий у BrE і NAmE (OALD).
- **e8s2l6** word: + «liked». **e7s5l3** gaps: `didn’t {*use|using|uses}` (used прибрано; TQ-158 текст треба оновити).
- **Площа України:** e8s8l4 і 2 екрани далі — «more than 600,000 km²», як e8s7 (facts/eng-3 №221).
- **Шапки src:** g7-e7s5 «надавати оцінку (с. 32)», g8-e8s6 «Шкільне життя (с. 33)» — звірено з PDF МП-ІМ (SHA-1 43925b25…).
- **p1407 title:** назва дослівно за facts/eng.md у pe10s1–pe10s6 (один title, «тематика й функції (с. 22), граматика (с. 23)») і pe11s1–s2 (лише назва документа).
- **Не зроблено:** pe8s8 a06 continental (необов'язкове; слово з іншого розділу). П. 5–7 — чекають людини.
- **Уже виправлено оркестратором:** e11s4l3, e8s7l3, e9s2l7 — ок.
- validate: e7s4, e7s5, e8s2, e8s3, e8s6, e8s8, e10s2; pe10s1–s6, pe11s1–s2 — 0 помилок.
