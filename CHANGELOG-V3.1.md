# Version 3.1 changelog (2026-12-30): navigation

No calculation, formula or school rule changed. All changes are in the screens (`src/ui`).

- Every page and sub-page has an address (`#estate`, `#heirs`, `#shares`, `#compare`, `#more`,
  `#more/scenarios`, `#more/multi-estate`, `#more/history`, `#more/rule-checks`). The browser's Back and
  Forward, and a phone's swipe-back, move between them. What was entered stays.
- The app's name leads to Estate.
- Pages under More have a Back button and path that stay at the top, and "Back to More" at the end.
- Back and Next buttons on Estate, Heirs, Shares and Compare. "See the shares" is now "Next: Shares".
- "Return to Heirs" (or Shares, Compare) after "Open in Scenarios", to the same place on that page.
- Scenarios and Multi-Estate have an overview with jumps, parts that close, and a way to the previous death.
- Undo for 10 seconds after "Clear all". The time waits while the pointer or keyboard is on the message.
- After an example replaces your numbers: "Back to my previous numbers", until used or closed.
- Loading an example now removes later deaths added in Multi-Estate, which belonged to the old family.
  "Back to my previous numbers" brings them back.

A page refresh still clears the form: nothing is stored.

Tests: `src/ui/nav.test.tsx` (new) runs the whole app in a simulated page. `jsdom` was added for it.
