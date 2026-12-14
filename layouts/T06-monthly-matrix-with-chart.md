# T06 - Monthly matrix with chart

- Slide job: table
- Use it when: Monthly sales and target result, which campaigns ran, and the top item
- Size: 1920 x 1080 (16:9)
- Idea from: ref-049 (structure only)
- Preview: `examples/preview-table.html`

Placeholder text in the preview is in [square brackets]. Follow `RULES.md`.

## Boxes (position = left, top in px)
| Box | Type | Position | Size | Text size | Limit |
|---|---|---|---|---|---|
| Label | kicker | 96, 72 | 1728 x 32 | 22 px | max 1 line |
| Title | title | 96, 112 | 1728 x 136 | 52 px | max 2 lines |
| Legend | muted | 592, 252 | 1232 x 30 | 22 px | max 1 line |
| Block title | mint | 96, 290 | 480 x 212 | 30 px | max 5 lines |
| Monthly bars | 6 columns with value labels and a target line with percent labels (22 px) | 592, 290 | 1232 x 178 | - | - |
| Month 1 | centered | 592, 472 | 192 x 30 | 22 px | max 1 line |
| Month 2 | centered | 800, 472 | 192 x 30 | 22 px | max 1 line |
| Month 3 | centered | 1008, 472 | 192 x 30 | 22 px | max 1 line |
| Month 4 | centered | 1216, 472 | 192 x 30 | 22 px | max 1 line |
| Month 5 | centered | 1424, 472 | 192 x 30 | 22 px | max 1 line |
| Month 6 | centered | 1632, 472 | 192 x 30 | 22 px | max 1 line |
| Group label | vert | 96, 516 | 52 x 374 | 22 px | max 12 lines |
| Campaign 1 | card | 156, 516 | 244 x 86 | 22 px | max 2 lines |
| Measure 10 | frame | 408, 516 | 168 x 42 | 22 px | max 1 line |
| Measure 11 | frame | 408, 560 | 168 x 42 | 22 px | max 1 line |
| Value 100 | frame | 592, 516 | 192 x 42 | 22 px | max 1 line |
| Value 101 | frame | 592, 560 | 192 x 42 | 22 px | max 1 line |
| Value 110 | frame | 800, 516 | 192 x 42 | 22 px | max 1 line |
| Value 111 | frame | 800, 560 | 192 x 42 | 22 px | max 1 line |
| Value 120 | frame | 1008, 516 | 192 x 42 | 22 px | max 1 line |
| Value 121 | frame | 1008, 560 | 192 x 42 | 22 px | max 1 line |
| Value 130 | frame | 1216, 516 | 192 x 42 | 22 px | max 1 line |
| Value 131 | frame | 1216, 560 | 192 x 42 | 22 px | max 1 line |
| Value 140 | frame | 1424, 516 | 192 x 42 | 22 px | max 1 line |
| Value 141 | frame | 1424, 560 | 192 x 42 | 22 px | max 1 line |
| Value 150 | frame | 1632, 516 | 192 x 42 | 22 px | max 1 line |
| Value 151 | frame | 1632, 560 | 192 x 42 | 22 px | max 1 line |
| Campaign 2 | card | 156, 612 | 244 x 86 | 22 px | max 2 lines |
| Measure 20 | frame | 408, 612 | 168 x 42 | 22 px | max 1 line |
| Measure 21 | frame | 408, 656 | 168 x 42 | 22 px | max 1 line |
| Value 200 | frame | 592, 612 | 192 x 42 | 22 px | max 1 line |
| Value 201 | frame | 592, 656 | 192 x 42 | 22 px | max 1 line |
| Value 240 | frame | 1424, 612 | 192 x 42 | 22 px | max 1 line |
| Value 241 | frame | 1424, 656 | 192 x 42 | 22 px | max 1 line |
| Value 250 | frame | 1632, 612 | 192 x 42 | 22 px | max 1 line |
| Value 251 | frame | 1632, 656 | 192 x 42 | 22 px | max 1 line |
| Campaign 3 | card | 156, 708 | 244 x 86 | 22 px | max 2 lines |
| Measure 30 | frame | 408, 708 | 168 x 42 | 22 px | max 1 line |
| Measure 31 | frame | 408, 752 | 168 x 42 | 22 px | max 1 line |
| Value 320 | frame | 1008, 708 | 192 x 42 | 22 px | max 1 line |
| Value 321 | frame | 1008, 752 | 192 x 42 | 22 px | max 1 line |
| Value 330 | frame | 1216, 708 | 192 x 42 | 22 px | max 1 line |
| Value 331 | frame | 1216, 752 | 192 x 42 | 22 px | max 1 line |
| Campaign 4 | card | 156, 804 | 244 x 86 | 22 px | max 2 lines |
| Measure 40 | frame | 408, 804 | 168 x 42 | 22 px | max 1 line |
| Measure 41 | frame | 408, 848 | 168 x 42 | 22 px | max 1 line |
| Value 410 | frame | 800, 804 | 192 x 42 | 22 px | max 1 line |
| Value 411 | frame | 800, 848 | 192 x 42 | 22 px | max 1 line |
| Top label | mint | 96, 904 | 480 x 64 | 22 px | max 1 line |
| Top item 1 | frame | 592, 904 | 192 x 64 | 22 px | max 1 line |
| Top item 2 | frame | 800, 904 | 192 x 64 | 22 px | max 1 line |
| Top item 3 | frame | 1008, 904 | 192 x 64 | 22 px | max 1 line |
| Top item 4 | frame | 1216, 904 | 192 x 64 | 22 px | max 1 line |
| Top item 5 | frame | 1424, 904 | 192 x 64 | 22 px | max 1 line |
| Top item 6 | frame | 1632, 904 | 192 x 64 | 22 px | max 1 line |
| Source | muted | 96, 978 | 1728 x 30 | 22 px | max 1 line |

## If the text is too long
Show 3 campaigns, or drop the top item row.
