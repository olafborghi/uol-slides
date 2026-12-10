# University of London slides for Quarto

A reveal.js slide template for Quarto. It has two themes:

- `uol-revealjs` uses white content slides, with dark title, section and closing slides.
- `uol-dark-revealjs` makes every slide dark.

The fonts (News Cycle, Lato and Fira Code), the University of London logo and the posterior footer mark are built in. Slides work offline and the HTML can be sent as one file.

## Start a new deck

Run this from a new, empty folder:

```bash
quarto use template path/to/uol-slides      # or, once on GitHub: quarto use template <you>/uol-slides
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
| Paper screenshot | `## Title {.paper}`, then columns with `![](paper.png){.paper-shot}`, bullets and `[Reference]{.citation}` |
| Full-bleed image | `## Title {.fullbleed background-image="images/photo.jpg"}`, then one caption line and `[Photo: …]{.credit}` |
| Image and text | `## Title {.image-left}`, then `![](images/photo.jpg){.side-image}` and bullets |
| Image grid | `::: {.image-grid}` with one `![**Caption**](img.jpg)` per line. Add `.cols-3` or `.cols-4` for more columns. Set the image height with `style="--img-h: 300px;"` |
| Single image | `![](images/photo.jpg){.fill}` fills the width under the title (cropped). Without `.fill`, the whole image is kept |
| Title, images and takeaway | Image grid in a 64% column, and `::: {.keybox .takeaway}` with `[Takeaway]{.label}` in a 36% column |
| Closing | `## Thank you {.closing}`, then a subtitle line and a contact line |

Other useful classes:

- `{.dark}` on any `##` slide makes it dark in the white theme.
- `{.no-footer}` hides the footer line, number and logo on that slide.
- `[text]{.source}` gives small grey text for sources and notes.
- `[text]{.muted}` gives grey text at normal size.

Avoid `###` headings inside `:::` boxes. Quarto turns them into nested sections, which confuses reveal.js. Use `[text]{.panel-title}` or bold text instead.

## R figures

The defaults are `fig-width: 9`, `fig-height: 3.7` and `fig-dpi: 200`. With these, a ggplot `base_size` of about 20 gives text close to 22 pt on the slide. For half-width figures in columns, use roughly `fig-width: 6` and `fig-height: 4`.

The template colours, if you want them in your own theme:

| Colour | Use |
|---|---|
| navy `#2D4684` | main accent |
| red `#B13C34` | second accent |
| light blue `#A3B8E8` | main accent on dark slides |
| terracotta `#E3967D` | second accent on dark slides |

For the dark theme, a transparent plot background helps. Use `theme(plot.background = element_rect(fill = "transparent", colour = NA))`, with light text in your theme.

## PDF

Either of these works. Both keep the backgrounds, footer and fonts.

1. **Chrome:** open the HTML, press `E` (print view), then Print → Save as PDF. Set Margins to None and tick Background graphics.
2. **decktape** (needs Node.js):

   ```bash
   npx decktape reveal --size 1920x1080 talk.html talk.pdf
   ```

There is no PowerPoint output. This design can't be reproduced in `.pptx`.

## Changing the design

- **Colours, fonts and sizes:** `_extensions/uol/_defaults.scss`
- **Layout rules:** `_extensions/uol/_rules.scss`
- **Footer and slide behaviour:** `_extensions/uol/uol.html`
- **Title slide:** `_extensions/uol/title-slide.html`

The dark theme (`_extensions/uol-dark/`) reuses all of these files, so each change applies to both themes.

`_extensions/uol/_assets.scss` holds the fonts and logos as embedded data and is generated. To replace the logo, convert the new PNG to base64 and paste it into the `$uol-logo-black` and `$uol-logo-white` variables.

Fonts are under the SIL Open Font License; see `_extensions/uol/fonts/`.
