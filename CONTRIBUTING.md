# How to add a layout

For collaborators. You can do this yourself or ask your AI assistant: "Add this layout, follow CONTRIBUTING.md."

## Before you start
```bash
git clone https://github.com/izmimz/consulting-business-slide-layout-skills
```
Already have it? Run `git pull` first, so two people do not pick the same ID.

## Steps
1. Keep your inspiration pictures in `references/`. They stay on your computer and are not uploaded.
2. Copy `layouts/_template.md` to `layouts/<ID>-short-name.md`. Fill in the boxes.
3. Pick the ID: the letter of the slide job, then the next free number. See `layouts/INDEX.md`. Never reuse an ID.
4. Add one row to `layouts/INDEX.md`, and update the count in that group's heading.
5. Optional: add a picture as `images/<ID>.png` (960 x 540) and add it to `GALLERY.md`.
6. Upload:
```bash
git add layouts images GALLERY.md
git commit -m "Add layout <ID>"
git push
```

## Check before uploading (this repository is public)
- [ ] Only placeholders in [brackets]. No real numbers, names, logos or brand colors.
- [ ] It is your own design. You may borrow a structure, not copy someone's slide.
- [ ] No client or company material, not even in notes.
- [ ] It follows `RULES.md`: body text 22 px or larger, no overlapping boxes.

## License
Layouts added here are shared under the same [license](LICENSE.md): free for noncommercial use,
business use needs permission from the repository owner.
