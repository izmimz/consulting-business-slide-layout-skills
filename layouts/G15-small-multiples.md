# G15 - Small multiples

- Slide job: chart
- Use it when: Same chart for 4 segments
- Size: 1920 x 1080 (16:9)
- Idea from: ref-037 (structure only)
- Preview: `examples/preview-chart.html`

Placeholder text in the preview is in [square brackets]. Follow `RULES.md`.

## Boxes (position = left, top in px)
| Box | Type | Position | Size | Text size | Limit |
|---|---|---|---|---|---|
| Label | kicker | 96, 72 | 1728 x 32 | 22 px | max 1 line |
| Title | title | 96, 112 | 1728 x 136 | 52 px | max 2 lines |
| Segment 1 | head | 96, 300 | 414 x 50 | 22 px | max 1 line |
| Segment 2 | head | 534, 300 | 414 x 50 | 22 px | max 1 line |
| Segment 3 | head | 972, 300 | 414 x 50 | 22 px | max 1 line |
| Segment 4 | head | 1410, 300 | 414 x 50 | 22 px | max 1 line |
| Bars 1 | chart, bar | 96, 380 | 414 x 500 | - | - |
| Bars 2 | chart, bar | 534, 380 | 414 x 500 | - | - |
| Bars 3 | chart, bar | 972, 380 | 414 x 500 | - | - |
| Bars 4 | chart, bar | 1410, 380 | 414 x 500 | - | - |
| Years 1 | muted | 96, 896 | 414 x 50 | 22 px | max 1 line |
| Years 2 | muted | 534, 896 | 414 x 50 | 22 px | max 1 line |
| Years 3 | muted | 972, 896 | 414 x 50 | 22 px | max 1 line |
| Years 4 | muted | 1410, 896 | 414 x 50 | 22 px | max 1 line |
| Source | muted | 96, 978 | 1728 x 30 | 22 px | max 1 line |

## If the text is too long
Shorten the text or split the slide.

## Do not
Use a different scale per panel.
