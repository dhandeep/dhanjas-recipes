# dhanjas.com recipe site

Static GitHub Pages site. Recipes live as JSON in `data/recipes/`; `tools/recipes.py`
generates `index.html` and the `<slug>.html` recipe pages. Generated files are
git-ignored: the Recipes workflow builds, checks and deploys them to Pages. Read `docs/RECIPE-FORMAT.md` before
touching recipe data, `docs/INGEST.md` for the publishing flow and `docs/PHOTOS.md` for
recipe photos (every published recipe gets one).

## Rules

- Never hand-edit `index.html`, the root `<slug>.html` pages or `assets/recipes.json` — edit the
  JSON (or tools) and run `python3 tools/recipes.py build`.
- `assets/recipe.css` is the fixed v2 stylesheet from the recipe spec. Never change
  it. Site-only styling goes in `assets/site.css`.
- Household rules the validator enforces: strict Jain vegetarian (no onion, garlic,
  eggs, meat, fish; no root vegetables for adults — carrot/potato only in the
  toddler's portion; dairy and ginger are fine). Toddler boxes sit in the method at
  the moment her portion is pulled, before chili goes in.

## Adding a recipe

New recipes are **format 3** — follow `docs/RECIPE-SPEC.md` exactly: ingredient ids,
keyed `portions` when an ingredient is used in more than one place (toddler share
included), and every instruction references what it uses as `{@id}` / `{@id:key}`.
The prompt that writes recipes is `docs/RECIPE-PROMPT.md`.

1. Save the JSON as `inbox/<dish>.json` (older v2 `.html` still works).
2. Run the `dhanjas-recipe-validator` skill (`.claude/skills/`) on it, then
   `python3 tools/recipes.py ingest` — fix any ✗ errors it reports (content
   problems go back to the user; don't silently rewrite their recipe).
   Use `--replace` only when the user confirmed replacing an existing recipe.
3. `python3 -m unittest discover -s tools` and `npm run check:browser` (needs
   `npm install` once), then commit `data/` (the generated pages are git-ignored;
   the workflow rebuilds and deploys them on push to `main`).

Quantities (non-negotiable): every ingredient line has a readable quantity, and every
step line that uses an ingredient says how much. In format 3 that's a reference
(`{@rava:main}`); in older format-2 recipes it's `{¼ tsp}`, `{rest of the 1 cup}`,
`{from Step 1}` or "to taste". `validate` enforces both. `{=…}` marks an amount that
must never scale. When fixing a recipe that fails this, derive amounts from the
recipe's own numbers and tell the user what you changed.

## Photos

After a recipe is published, follow `docs/PHOTOS.md` without being asked.
