> Model answer, written by Claude for the instructor's practice repo.

# NOTES — S12 · Data island

The work is in [`sparks/astro-practice/`](../astro-practice/): the island is "Would it fit?" at the bottom of `/party/`.

## Intent
My party page is for a friend who browses with JavaScript blocked, so the party itself has to stay plain HTML. The part that should be interactive is planning a fifth member: type a Pokémon's name and see whether it brings a type the party doesn't have yet. That depends on what the visitor types, so it can't be built ahead of time. Everything else (the four cards, the nav, the explanation) is better as plain HTML.

Prediction: `client:visible`, because the lookup sits under the party grid. A dead component → the directive. JavaScript for the whole page → only the island ships a script. JavaScript off → the cards are already HTML. Fetched twice → pass the party in as a prop. The flash → `<ClientRouter />`, which I expected to handle Reduce motion on its own.

What it used: the directive, the prop, and `<ClientRouter />` matched. Placed with no directive, `FitCheck` built fine and the built page had its form but no `<astro-island>`: a picture of a form. `client:visible` fixed it, and the build now ships one component script (`FitCheck`) plus Astro's router. The page passes `partyTypes` (names and types, plain strings and arrays) from the frontmatter, so the Network tab shows only the lookup's request, never the party's four. Where I was wrong: Reduce motion. On a page with no `transition:` directives, the build had no reduced-motion rule at all, so the fade was the browser's default. I added a `prefers-reduced-motion` rule to the layout myself.

## AI use
Claude Code in the desktop app, Explanatory output style, plan mode first. I gave it my intent and the "done" list (not my prediction) and pointed it at P4's `AddByName.svelte` as the pattern for the label, the error message, and the status region. I asked for the integration first, then the component placed with no directive ("stop there"), then the directive, then `<ClientRouter />`.

## Accepted / changed / rejected
- Accepted: `npx astro add svelte`, which also added `svelte.config.js` and `typescript`. Nothing in my code is TypeScript; Svelte's tooling uses it.
- Accepted: the comparison as two `$derived` values (members that share a type, and types nobody has), so the template only reads them.
- Changed: the island's own heading and explanation went outside the component, in `party.astro`, so they're plain HTML and still say what the lookup is for with JavaScript off.
- Changed: `h2 { text-transform: capitalize }` in `party.astro` became `.party h2`, because it was turning my new heading into "Would It Fit?".
- Accepted: `client:visible` over the other two. Not `client:load`: the lookup is the last thing on the page and nobody reaches for it first, so its script shouldn't compete with the page loading. Not `client:idle`: it would load the script for every visitor, including the ones who never scroll down to plan a fifth member.
- Moved to build time: the party's names and types. The island could fetch them itself, but they're the same for every visitor, so the page fetches them once and passes them in.
- Rejected: an `onresult` callback from the page to show the result in the page's own markup. A function prop from an `.astro` page arrives as `null`, so the result lives inside the island.

★ Insight I agreed with: `client:visible` waits for an IntersectionObserver, so on a short page (or a tall screen) it loads at once anyway; it only saves something when the island starts below the fold.

## Verify
- `npm run build`: 18 pages, no warnings. With no directive, `dist/party/index.html` had no `<astro-island>`; with `client:visible` it has one, `client="visible"`.
- On `/party/` (`npm run preview`): `gyarados` → "It adds something new: water and flying"; `raichu` → "Nothing new", covered by Pikachu; `notapokemon` → "No Pokémon is called “notapokemon”", with the field marked invalid and focus back in it. The only console line is the browser reporting that 404, which is the lookup working.
- Network: two PokéAPI requests in the browser, both lookups; the party's four were fetched at build time.
- Clicked Home → My party → Notes: the pages fade, and the URL changes without a full reload.

## Dig deeper
Hydration: Astro renders `FitCheck` to HTML at build time, then the browser loads its script and Svelte attaches to that same HTML instead of drawing it again. That's why the form is there before the script arrives, and why pressing the button in that gap does nothing (https://docs.astro.build/en/concepts/islands/).

## Open questions
With JavaScript off, the form is still on the page, and pressing the button just reloads it. Should the form be hidden until the island wakes up, or is the sentence above it enough?
