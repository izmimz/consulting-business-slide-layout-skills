# Consulting Business Slide Layout Skills

![Consulting Business Slide Layout Skills: consulting, client pitch and layout skills for slides](images/cover.png)

Skills that help an AI assistant plan and design presentation slides (16:9):
**the story first, then the titles, then the slide.**

| Skill | Use it for | Titles |
|---|---|---|
| [consulting-slides](skills/consulting-slides/SKILL.md) | Decks people read on their own: reviews, business cases, strategy | Full-sentence action titles |
| [client-pitch-slides](skills/client-pitch-slides/SKILL.md) | Sales pitches and proposals to a client | Short titles with a detail line |
| [slide-layouts](SKILL.md) | The slide itself: structure, charts and 100+ layouts | Follows the deck type |

## Examples
Text in [brackets] is a placeholder, and the colors are only samples.

| | |
|---|---|
| ![Waterfall bridge](images/G14.png)<br>**G14** Waterfall bridge | ![Multi-channel scorecard](images/T05.png)<br>**T05** Multi-channel scorecard |
| ![Core and three pillars](images/D02.png)<br>**D02** Core and three pillars | ![Gantt roadmap](images/P10.png)<br>**P10** Gantt roadmap |
| ![Team roles with client outputs](images/L16.png)<br>**L16** Team roles with what the client gets | ![Portfolio of three cases](images/L15.png)<br>**L15** Portfolio of three cases |

**[See pictures of all 100+ layouts](GALLERY.md)**

## Try it
- "Use consulting-slides to plan a sales review for my management."
- "Use client-pitch-slides to plan a proposal for a new client."
- "Use G14 to explain how revenue changed."

## How it works
1. You say who the deck is for and what they should decide.
2. The assistant drafts the storyline and titles, and asks you to approve them.
3. It picks a layout for each slide and adapts it to your content.
4. It uses your deck's own colors and fonts.
5. It checks the result: body text 22 px or larger, no overlapping boxes, numbers with a source.

Storylines and layouts are **inspiration, not fixed templates**. The assistant can change them to fit.
One thing stays fixed: it does not invent numbers, clients or results.

## The two storylines
| | Consulting | Client pitch |
|---|---|---|
| Starts with | The answer, or situation, problem, solution | The client's situation and goal |
| Then | Proof, causes or options | Gaps, our plan, step by step |
| Ends with | Recommendation and next steps | Price, team, past work, next steps |

Team and portfolio go at the back of a pitch. With no portfolio yet, leave it out.

## Layouts
100+ layouts in 9 groups.

| Group | IDs | How many | For | Examples |
|---|---|---|---|---|
| Cover | C01 to C06 | 6 | Opening and chapter slides | Cover with side band, split cover with picture, chapter divider |
| List | L01 to L16 | 16 | Agendas and short lists | Table of contents, four principles, questions and answers, numbered actions |
| Numbers | N01 to N06 | 6 | Slides where the number is the message | One hero number, four headline results, funnel scorecard |
| Comparison | M01 to M16 | 16 | Choosing or contrasting | Two options, SWOT, personas, price tiers, competitor columns |
| Table | T01 to T19 | 19 | Detail in rows and columns | Budget, action owners, KPI framework, checklist, monthly money plan |
| Chart | G01 to G23 | 23 | Showing data | Bars with rate line, waterfall, scatter, forecast, dot grids, dashboard |
| Diagram | D01 to D16 | 16 | How things connect | Core and pillars, swimlane, decision gates, filter funnel, case study |
| Process | P01 to P14 | 14 | Order and time | Timeline, four-step plan, Gantt roadmap, four-week sprint |
| Ending | E01 to E03 | 3 | Closing slides | Decision and next steps, closing actions, end marker |

See every layout with its use in [layouts/INDEX.md](layouts/INDEX.md). Each layout file lists every box with its position, size, text size and line limit.

## Install (Claude Code)
```bash
git clone https://github.com/izmimz/consulting-business-slide-layout-skills ~/.claude/skills/slide-layouts
```
```bash
ln -s ~/.claude/skills/slide-layouts/skills/consulting-slides ~/.claude/skills/
```
```bash
ln -s ~/.claude/skills/slide-layouts/skills/client-pitch-slides ~/.claude/skills/
```
To update later:
```bash
git -C ~/.claude/skills/slide-layouts pull
```
**On claude.ai:** download this repository as a ZIP and upload it as a skill. Zip each folder in `skills/` and upload those as well.

## What is inside
| File or folder | What it is |
|---|---|
| `skills/` | The consulting and client pitch skills: storyline and titles |
| `SKILL.md` | How the assistant uses the layouts |
| `guides/fill-slide.md` | Choosing the proof, chart and structure |
| `RULES.md` | Readability rules for every slide |
| `CHECKLIST.md` | Quality check before showing slides |
| `layouts/` | One file per layout, plus `INDEX.md` |
| `examples/` | Preview pages. Download and open them in a browser |
| `images/` | Pictures of the layouts |
| `references/` | Where you keep your own inspirations. They are not uploaded |

## Credits
Cover photos are from Unsplash and have their own license: see [images/stock/CREDITS.md](images/stock/CREDITS.md).
The writing guides are in our own words, drawing on public advice from Firm Learning, Slide Science, Proposify, HubSpot and Patrick Dang.
Borrow structure, and do not republish other people's work.

## Add your own layouts
Collaborators can follow [CONTRIBUTING.md](CONTRIBUTING.md).

## License
Free for personal and other noncommercial use, under the [PolyForm Noncommercial License 1.0.0](LICENSE.md).

**Business or commercial use needs written permission first.** Email izmi.business95@gmail.com.

The license also counts charities, schools, public research bodies and government institutions as noncommercial.
