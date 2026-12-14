# Consulting Business Slide Layout Skills

110 slide layouts (16:9) that an AI assistant can use as inspiration when it designs presentations.
The assistant adapts a layout to your content and uses your own deck's colors and fonts.

## Examples
These are layout sketches. Text in [brackets] is a placeholder, and the colors are only samples.

| | |
|---|---|
| ![Split cover with picture](images/C03.png)<br>**C03** Split cover with picture | ![Four principles](images/L04.png)<br>**L04** Four principles |
| ![Four headline numbers](images/N03.png)<br>**N03** Four headline numbers | ![SWOT boxes](images/M04.png)<br>**M04** SWOT boxes |
| ![Multi-channel scorecard](images/T05.png)<br>**T05** Multi-channel scorecard | ![Waterfall bridge](images/G14.png)<br>**G14** Waterfall bridge |
| ![Core and three pillars](images/D02.png)<br>**D02** Core and three pillars | ![Gantt roadmap](images/P10.png)<br>**P10** Gantt roadmap |
| ![Closing with three actions](images/E02.png)<br>**E02** Closing with three actions |  |

**[See pictures of all 110 layouts](GALLERY.md)**

## What kinds of layouts are included
110 layouts in 9 groups.

| Group | IDs | How many | For | Examples |
|---|---|---|---|---|
| Cover | C01 to C03 | 3 | Opening and chapter slides | Cover with side band, split cover with picture, chapter divider |
| List | L01 to L16 | 16 | Agendas and short lists | Table of contents, four principles, questions and answers, numbered actions |
| Numbers | N01 to N06 | 6 | Slides where the number is the message | One hero number, four headline results, funnel scorecard |
| Comparison | M01 to M16 | 16 | Choosing or contrasting | Two options, SWOT, personas, price tiers, competitor columns |
| Table | T01 to T19 | 19 | Detail in rows and columns | Budget, action owners, KPI framework, checklist, monthly money plan |
| Chart | G01 to G23 | 23 | Showing data | Bars with rate line, waterfall, scatter, forecast, dot grids, dashboard |
| Diagram | D01 to D13 | 13 | How things connect | Core and pillars, swimlane, decision gates, filter funnel, case study |
| Process | P01 to P11 | 11 | Order and time | Timeline, four-step plan, Gantt roadmap, four-week sprint |
| Ending | E01 to E03 | 3 | Closing slides | Decision and next steps, closing actions, end marker |

See every layout with its use in [layouts/INDEX.md](layouts/INDEX.md).

## Two writing skills
| Skill | For | Titles |
|---|---|---|
| [consulting-slides](skills/consulting-slides/SKILL.md) | Decks read by management | Full-sentence action titles |
| [client-pitch-slides](skills/client-pitch-slides/SKILL.md) | Sales pitches and proposals | Short titles with a detail line |

Both build their slides with these layouts and [Fill the slide](guides/fill-slide.md).

They are written in our own words, drawing on public advice from Firm Learning, Slide Science, Proposify, HubSpot and Patrick Dang.

## How it works
1. You ask for slides, for example: "Make a 6-slide proposal for my new service."
2. The assistant picks a job for each slide, then a layout.
3. It adapts the layout to your content. A layout is inspiration, not a fixed template.
4. It uses your deck's own colors and fonts.
5. It checks readability: body text 22 px or larger, no overlapping boxes, numbers with a source.

You can also ask by ID: "Use G14 to explain how revenue changed."

Each layout file lists every box with its position, size, text size and line limit.

## Install (Claude Code)
```bash
git clone https://github.com/izmimz/consulting-business-slide-layout-skills ~/.claude/skills/slide-layouts
```
To add the two writing skills:
```bash
ln -s ~/.claude/skills/slide-layouts/skills/consulting-slides ~/.claude/skills/
ln -s ~/.claude/skills/slide-layouts/skills/client-pitch-slides ~/.claude/skills/
```
Then ask: "Use slide-layouts to make 3 slides about my project."

On claude.ai: download this repository as a ZIP and upload it as a skill.

## What is inside
| File or folder | What it is |
|---|---|
| `SKILL.md` | How the assistant uses the library |
| `RULES.md` | Readability rules for every slide |
| `CHECKLIST.md` | Quality check before showing slides |
| `guides/` | How to fill a slide |
| `skills/` | The consulting and client pitch writing skills |
| `layouts/INDEX.md` | All layouts and their IDs |
| `layouts/` | One file per layout: boxes, positions, limits |
| `examples/` | Preview pages. Download and open them in a browser |
| `images/` | Example pictures for this page |
| `references/` | Where you keep your own inspirations. They are not uploaded |

Borrow structure, and do not republish other people's work.

## Add your own layouts
Collaborators can follow [CONTRIBUTING.md](CONTRIBUTING.md).

## License
Free for personal and other noncommercial use, under the [PolyForm Noncommercial License 1.0.0](LICENSE.md).

**Business or commercial use needs written permission first.** Email izmi.business95@gmail.com.

The license also counts charities, schools, public research bodies and government institutions as noncommercial.
