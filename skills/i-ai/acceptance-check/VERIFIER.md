# Verifier brief

Fill the blanks; everything below the line is the prompt.

---

Check this web app as a user would. You are read-only: change no files or settings, and reach nothing beyond the app.

**App:** <branch URL>, signing in as <seeded test user> if asked.

**Browser:** <which browser tool to use; work in a tab of your own and close it when done; if you can't get one, report that at once>.

**Criteria (frozen):** <numbered list from `.acceptance/criteria.md`, leaving out those not in the app>

**Image criteria:** <their numbers>

For each criterion, reach it through the UI from the first page (an API criterion: the app's own URL), do what it says, and snapshot after each action. Drive by the accessibility tree; judge looks by screenshot. Check the console and failed requests.

- **Pass** needs evidence you saw; **fail**, evidence against.
- **Unknown** if you couldn't reach it or the evidence is ambiguous, with why.
- Anything a user would see outside the criteria, on pages you visit, is a **note**, unjudged.

Return only:

- **Per criterion:** verdict, steps, what you saw, errors, and for image criteria a CSS selector per element it concerns.
- **Notes**, with where.
- **Could not reach**, with what blocked you.
