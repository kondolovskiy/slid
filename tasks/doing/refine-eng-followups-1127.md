---
claimed_from: todo
claimed_at: 2026-11-30T06:27:27.513Z
id: refine-eng-followups-1127
type: refine
subject: eng
depends_on: []
status: todo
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
