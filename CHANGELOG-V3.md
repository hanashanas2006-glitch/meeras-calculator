# Version 3 changelog (2026-12-29)

Built from the Pass 2 source only.

## Phase 1: four schools

- Hanafi and Maliki added beside Shafi'i and Hanbali: blocking, killing, grandmothers, grandfather with siblings, debts to Allah, al-Mushtaraka, al-Malikiyya, bequests without heirs.
- Compare shows the four schools side by side. If a school cannot calculate a case, the reason stands in its place and the others are still shown. The steps of any school and a PDF are in the same page.
- The built-in rule checks cover all four schools.

## Phase 2: deeper heirs and assets

- Great-grandchildren, great-grandparents, higher grandmothers, and further nephews, uncles and cousins.
- The steps name the relation between numbers (tamathul, tadakhul, tawafuq, tabayun).
- Cash, gold, land, vehicles and other assets are divided one by one, with the exact fraction.

## Phase 3: scenarios

- Unborn child, missing person, person of unclear sex, alone or together: what can be paid now, what is held, and every outcome.

## Phase 4: more than one death

- Munasakhat with any number of later deaths, and relatives who died together.

## Phase 5: distant relatives (dhawul arham)

- Hanafi by classes and nearness; Maliki, Shafi'i and Hanbali by tanzil.

## Phase 6: screens

- Pages: Estate, Heirs, Shares, Compare, More. Examples are a small list at the top of Estate. Rule explanations are closed until opened.
- Compare on a phone shows two schools per line, so no amount breaks. Space is kept for the phone's bottom edge.
- "2:1 male to female" appears only when men and women share a remainder.
- PDFs for one school, four schools, scenarios and several deaths. A title is never left alone at the end of a page.

## Phase 7: languages

- Every text is in English, Tamil, Sinhala and Arabic, engine sentences included. No `[review]` marks in the app.
- `src/ui/i18n.test.ts` stops the build on a missing, empty or English text.

## Changes against Pass 2 (Shafi'i and Hanbali, 100,000 random cases)

- No share, status, amount or warning changed in any case that Pass 2 calculated.
- 2,550 cases that Pass 2 refused are now calculated.
- 75 cases: a bequest to someone who died first is now marked "void". It receives 0 both ways.
- 1,683 cases use the old answer "other relative" without saying which. The engine still asks for the exact relation. The new screens always name it, so the app cannot produce this.

## Tests

- Engine 565, screens and translations 104. All pass.
- An independent calculation in a separate program matched about 11 million results over the four schools.
- 640,000 random cases over the four schools: no fault, no refusal, every total exact.
