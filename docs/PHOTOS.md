# Recipe photos

Every recipe gets a photo of the dish as served. Do this as part of publishing,
without being asked, and never ask the user to copy and paste a prompt per recipe.

The site shows a photo when both files exist:

- `assets/photos/<slug>.webp`: recipe page, at most 1200px wide, 4:3
- `assets/photos/<slug>-thumb.webp`: front page, 480px wide

Drive folder for images: <https://drive.google.com/drive/folders/1dqjmvg-b3yvof3wZRTwL74nW5lQPTCIf>
(folder id `1dqjmvg-b3yvof3wZRTwL74nW5lQPTCIf`). The user generates images with
Gemini Pro (Nano Banana) and they are uploaded there.

## 1. After publishing a recipe

Create a plain-text file `<slug>.prompt.txt` in the Drive folder with the Drive
connector. It holds the style block below, then a dish description, then
`Save as: <slug>.jpg`.

Write the description from the recipe's ingredients and method, not from its title:
colour (turmeric, red chilli), what is visibly in it, the garnish, the vessel, and
anything likely to be drawn that must not be there.

Style block:

> Realistic food photograph, landscape 4:3, soft window light from the left,
> 45-degree angle, shallow depth of field, handmade ceramic or clear glass
> tableware, at most one spoon or linen napkin. Vary the table surface slightly.
> No text, logos, people or hands. No onion, garlic, mushrooms, egg, meat, carrot
> or potato.

## 2. The user runs the generator

Their saved instruction: "For every <name>.prompt.txt in the folder with no
matching <name>.jpg, generate the image described and save it there as <name>.jpg."

## 3. When images are there

At the start of any recipe session, or when the user says they are uploaded, find
recipes with no photo and look for `<slug>.jpg` in the folder. For each:

1. Download it and look at it. Check it against the ingredient list. If it shows
   the wrong food, rewrite the prompt file and say why.
2. Write both WebP sizes (quality 82) with Pillow.
3. `python3 tools/recipes.py build` and `npm run check:browser`.
4. Commit `assets/photos/` and push to `main`.

Don't run `gh run watch` in the foreground; it can hang the session. Check once
with `gh run list -L 1`.
