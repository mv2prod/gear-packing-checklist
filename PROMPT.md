# The Brain: build or remix this tool with any AI

This is the prompt behind the Gear Packing Checklist. Paste it into Claude, ChatGPT, Gemini, or any capable AI to generate your own single-file version, rebranded and tweaked however you like. No coding needed.

## Prompt A — Generate your own tool (customizable)

Copy everything in this block:

> Build me a single self-contained `index.html` file: a gear packing checklist web tool. No external dependencies, works fully offline, saves state to localStorage.
>
> Core behavior:
> - A text box where I type my gear in plain language. Parse it into bags and items:
>   - A line like `Camera bag: Komodo, 24-70, 3 batteries` means bag = "Camera bag", items = those, split on commas.
>   - A line ending in `... in the ___ bag / case / cart / backpack / pouch / kit` means those items go in that bag.
>   - Detect quantities: `3 batteries`, `C-stand x2`, `(x4)`.
> - A "Build" button turns the text into a checklist.
> - Each item has TWO circular checkboxes: "Out" (packed for the trip) and "Back" (re-packed to come home). When both are checked, the item greys out and strikes through.
> - Per-bag counters ("x/y out, x/y back"), a grand total, and a progress bar for percent packed out.
> - Buttons: Edit list (back to the text box), Print / Save PDF, Reset checks (require a second tap to confirm, no popup dialogs).
> - Persist both the parsed list and the checkbox state in localStorage so a refresh keeps everything.
>
> Design: [describe your brand here: fonts, one accent colour used only on buttons and links, flat with no drop shadows, one huge headline and everything else small]. Mobile friendly. Clean print styles.
>
> Output the complete `index.html` in one block.

## Prompt B — Just make my checklist now (no building)

If you only want a list, not the tool, paste this plus your gear:

> Turn the gear below into a packing checklist grouped by bag, with a checkbox for packing out and one for the return trip, and flag anything obviously missing for a video shoot (chargers, media, adapters, batteries for every powered device). Then give it to me as a clean printable page.
>
> [paste your gear here]

## Customizing the generated tool

- Change the accent colour and fonts in the CSS `:root` block.
- Add bag keywords to the parser's word list (for example `flight case`, `camera cube`, `lens pouch`).
- Swap the example gear for your own kit.

---

Built with Claude by [MV2 Productions](https://mv2prod.co). Use it, remix it, make it yours.
