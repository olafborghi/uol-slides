# Quarto Slide Template with UoL Branding

A reveal.js slide template for Quarto. It has two themes:

- `uol-revealjs` uses white content slides, with dark title, section and closing slides.
- `uol-dark-revealjs` makes every slide dark.

The fonts (News Cycle, Lato and Fira Code), the University of London logo and the posterior footer mark are built in. Slides work offline and the HTML can be sent as one file.

## Start a new deck

Run this from a new, empty folder:

```bash
quarto use template olafborghi/uol-slides      
```

This copies `_extensions/` and `images/`, and saves `template.qmd` under the folder's name. Delete the slides you don't need and replace the placeholder images in `images/`.

Switch theme in the YAML header:

```yaml
format: uol-revealjs          # white content slides
format: uol-dark-revealjs     # fully dark
```

To get both versions in one go, render the dark one to a separate file:

```bash
quarto render talk.qmd                                                     # white version
quarto render talk.qmd --to uol-dark-revealjs --output talk-dark.html      # dark version
```

## Writing a deck

A good starting header, which builds both versions:

```yaml
---
title: "Main title with [blue words]{.accent} and [red words]{.accent2}"
author: "Olaf Borghi"
institute: "Centre for the Politics of Feelings · School of Advanced Study"
format:
  uol-revealjs: default                       # first format = the one Preview shows
  uol-dark-revealjs:
    output-file: talk-dark.html                # keeps the dark file separate
execute:
  echo: false
  warning: false
  message: false
---
```

- **Preview in Positron:** the Preview button (Cmd/Ctrl+Shift+K) shows the first format. For the other format, run *Quarto: Preview Format* from the Command Palette. Alternatively, `quarto preview talk.qmd` in the terminal re-renders every time you save.
- **Both files:** `quarto render talk.qmd` builds both. While writing, comment out the format you don't need with `#` to halve the render time.
- **Images:** keep pictures in `images/`. An image on its own under a slide title scales to fill the remaining space without cropping. `{.fill}` fills the full width and crops.
- **Busy figures** (many panels, long legends): give them their own slide with the takeaway as the title, and put the bullets on the next slide. If figure and text must share a slide, cut the text to about three lines and add `.small` to the text column: `::: {.column width="32%" .small}`.
- **Speaker notes:** `::: {.notes}` … `:::` on any slide. Press `S` while presenting.
- **Slow R chunks:** add `freeze: auto` (or `cache: true`) under `execute:`.

## Updating the design

1. Change the template in this repository (by hand, or by asking Claude Code; see `CLAUDE.md`). Push it to GitHub.
2. New decks get the change automatically through `quarto use template`.
3. To update an existing deck, run this in the deck's folder and confirm the overwrite:

   ```bash
   quarto add <you>/uol-slides
   ```

   This replaces the deck's `_extensions/` folder and leaves your slides untouched.

## Layouts

| Slide | How to write it |
|---|---|
| Title | `title`, `author` and `institute` in the YAML. Colour words with `[Facts]{.accent}` and `[Lies?]{.accent2}` |
| Section divider | `# Section title`. It is labelled "Part 1", "Part 2" and so on. Use `# Title {label="Story 1"}` to change the label |
| Bulleted text | `## Title`, then `-` bullets. Indent for second-level bullets |
| Numbered text | `## Title`, then `1.` items. These show as black circles |
| Key message | Put the text in `::: {.keybox}` … `:::` |
| Big number | `## {.no-title}`, then `::: {.bignumber}` with `[47%]{.number}`, a statement line, then smaller lines |
| Quote | `## {.quote}`, then a `>` blockquote. End it with `[— Author, Source]{.attribution}` |
| Bullets and figure | `:::: {.columns}` with two `::: {.column width="36%"}` blocks |
| Text panel and figure | Same columns, with the text in `::: {.panel}`. Start it with `[Panel title]{.panel-title}` |
| R figure | An R chunk on its own under `##`. The figure scales to fill the space |
| R code and figure | Chunk options `#| echo: true` and `#| output-location: column` |
| Paper screenshot | `## Title {.paper}`, then columns with `![](paper.png){.paper-shot}`, bullets and `[Reference]{.paper-ref}` |
| Full-bleed image | `## Title {.fullbleed background-image="images/photo.jpg"}`, then one caption line and `[Photo: …]{.credit}` |
| Image and text | `## Title {.image-left}`, then `![](images/photo.jpg){.side-image}` and bullets |
| Image grid | `::: {.image-grid}` with one `![**Caption**](img.jpg)` per line. Add `.cols-3` or `.cols-4` for more columns. Set the image height with `style="--img-h: 300px;"` |
| Single image | `![](images/photo.jpg){.fill}` fills the width under the title (cropped). Without `.fill`, the whole image is kept |
| Title, images and takeaway | Image grid in a 64% column, and `::: {.keybox .takeaway}` with `[Takeaway]{.label}` in a 36% column |
| Closing | `## Thank you {.closing}`, then a subtitle line and a contact line |
| Statement | `## {.statement}` (or `## Title {.statement}`), then one or two sentences. They appear large and centred |
| Boxes | `[Hiring]{.box}` for a filled box, `[text]{.box .light}` for a tinted one. Add `.red` or `.green` for the other accents and `.large` for size. Several boxes on one line sit side by side |
| Callouts | Quarto's `::: {.callout-note}`, `.callout-tip` (green), `.callout-warning` / `.callout-important` (red). Start with `## Title` inside for a label |
| Footnotes and asides | `text^[The footnote.]` or `::: aside` … `:::`. Both sit in small text just above the footer line |
| References | Add `bibliography: refs.bib` to the header, cite with `[@key]`, and end with `## References` and `::: {#refs}` `:::` |
| Backup slides | `## Title {visibility="uncounted"}` after the closing slide. These slides get no number, so the count matches the talk |

Other useful classes:

- `[text]{.accent}`, `[text]{.accent2}` and `[text]{.accent3}` give bold text in navy, red or green. On dark slides they switch to light blue, terracotta and light green.

- `{.dark}` on any `##` slide makes it dark in the white theme.
- `{.no-footer}` hides the footer line, number and logo on that slide.
- `[text]{.source}` gives small grey text for sources and notes.
- `[text]{.muted}` gives grey text at normal size.
- `.medium`, `.large`, `.huge`, `.small` and `.tiny` change text size, for example `[Key point]{.large}`.
- `.sp-before` and `.sp-after` add space above or below a block or box.
- `{.centered}` on a slide centres everything except the title. On a `:::` block it centres only that block.
- `{.small-code}` on a slide or block makes long code chunks smaller.
- `footer: "POL101 · Week 3"` in the header puts small text under the footer line on every slide, which is handy for lectures. A slide can change it with its own `::: footer` block.

Avoid `###` headings inside `:::` boxes (callouts are the exception, where `##` gives the label). Quarto turns them into nested sections, which confuses reveal.js. Use `[text]{.panel-title}` or bold text instead.

## Lectures and longer talks

- **Timers for exercises:** the `countdown` R package works on these slides. Put `countdown::countdown(minutes = 5)` in a chunk.
- **Drawing on slides:** add `chalkboard: true` under the format. Press `B` to draw. This doesn't work with `embed-resources: true`.
- **Backup slides:** put them after the closing slide with `{visibility="uncounted"}`.
- **Speaker notes:** use `::: {.notes}` on any slide and press `S` while presenting.

## R figures

The defaults are `fig-width: 9`, `fig-height: 3.7` and `fig-dpi: 200`. With these, a ggplot `base_size` of about 20 gives text close to 22 pt on the slide. For half-width figures in columns, use roughly `fig-width: 6` and `fig-height: 4`.

The template colours, if you want them in your own theme:

| Colour | Use |
|---|---|
| navy `#2D4684` | main accent |
| red `#B13C34` | second accent |
| light blue `#A3B8E8` | main accent on dark slides |
| terracotta `#E3967D` | second accent on dark slides |
| green `#3E7D5A` / light green `#8FCBA5` | third accent (white / dark slides) |

For the dark theme, a transparent plot background helps. Use `theme(plot.background = element_rect(fill = "transparent", colour = NA))`, with light text in your theme.

## PDF

Either of these works. Both keep the backgrounds, footer and fonts.

1. **Chrome:** open the HTML, press `E` (print view), then Print → Save as PDF. Set Margins to None and tick Background graphics.
2. **decktape** (needs Node.js):

   ```bash
   npx decktape reveal --size 1920x1080 talk.html talk.pdf
   ```

## Changing the design

- **Colours, fonts and sizes:** `_extensions/uol/_defaults.scss`
- **Layout rules:** `_extensions/uol/_rules.scss`
- **Footer and slide behaviour:** `_extensions/uol/uol.html`
- **Title slide:** `_extensions/uol/title-slide.html`

The dark theme (`_extensions/uol-dark/`) reuses all of these files, so each change applies to both themes.

`_extensions/uol/_assets.scss` holds the fonts and logos as embedded data and is generated. To replace the logo, convert the new PNG to base64 and paste it into the `$uol-logo-black` and `$uol-logo-white` variables.

Fonts are under the SIL Open Font License; see `_extensions/uol/fonts/`.
