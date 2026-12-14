# MMQuestions: Question Ladder

A small web app the team uses to rank reader questions for the **Mystic's Musings (Tome Edition)** landing page.

**Open the app:** https://swamitrika.github.io/MMQuestions/

## How it works
1. **Who & what:** read the audience and the concept (both editable with the pencil).
2. **Question buckets:** drag to reorder questions in each bucket, add your own, leave notes.
3. **Ranking area:** drag your favourite questions in and rank them; the top 7 are what the page should answer.
4. Switch to **Concept 2** with the tabs in the header and do the same.
5. Type your name and press **Export**, then send the `.json` file to the design team.

## Consolidated tab (design team)
Switch to **Consolidated** in the header and import everyone's files (several at once). Pick **Everyone combined** or a person, drag cards (or use **Move all**) into the **Final list**, then **Copy as text** or **Export**.

Work saves automatically in your browser, so you can close the page and come back on the same computer.

The whole app is the single file `index.html` (no build step). Drag and drop uses [SortableJS](https://github.com/SortableJS/Sortable) (MIT), included inline.

## Final Structure (design team)
In Consolidated, press **Send to structure** under the Final Ranking. Each top-7 card becomes a landing-page section with a header title, its questions (lead question first, the rest collapsible) and notes. Drag sections to reorder; the rest wait in the tray. **Import** accepts a Final Ranking or structure file.
