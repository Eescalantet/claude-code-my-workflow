---
paths:
  - "**/*.R"
  - "**/*.Rmd"
  - "**/*.qmd"
  - "code/**"
  - "scripts/**"
  - "Figures/**"
---

# Figure-Making Standard — Kieran Healy (MANDATORY, all projects)

**Every figure generated in R MUST follow Kieran Healy's data-visualization principles**
(*Data Visualization: A Practical Introduction*, Princeton 2019; the `socviz` package).
This is non-negotiable and applies to **this project and every other project** — not only
publication figures but exploratory plots too.

When you write or edit any R code that produces a plot, apply the checklist below *before*
reporting the figure done. If a request conflicts with these principles, flag it and propose
the Healy-consistent alternative.

## Core principles

1. **Show the data at the right grain.** Prefer showing the distribution over a single summary.
   Boxplots, violins, strip/jitter plots, and small multiples beat bare bar-of-means. When a bar
   chart of means is unavoidable, never hide the spread — overlay points or error bars.
2. **Tidy first, then map.** Reshape to tidy/long data; map variables to aesthetics deliberately
   via the grammar of graphics. One `ggplot()` built up in explicit layers — no base-R plotting.
3. **Right geom for the data type.** Continuous-vs-continuous → points/smooths; distribution →
   box/violin/density/histogram; part-to-whole → stacked/dodged bars (not pie). Layer geoms.
4. **Order factors by value, never by default.** Use `forcats::fct_reorder()` /
   `fct_reorder2()` so categories sort by the quantity shown. Alphabetical or data-order
   categorical axes are a defect.
5. **Direct labeling over legends.** Where feasible, label series at their data with
   `geom_text`/`geom_label`/`ggrepel`; reserve legends for when direct labels would clutter.
6. **Colorblind-safe, perceptually honest palettes.** Use viridis or ColorBrewer; match palette
   type to data (sequential / diverging / qualitative). Never rainbow. Color must carry meaning,
   not decoration.
7. **Format every scale.** Use `scales::label_percent()`, `label_dollar()`, `label_comma()`;
   no scientific notation on axes; sensible breaks; honest limits. Bars and areas start at zero;
   do not truncate an axis in a way that exaggerates differences.
8. **Clean, consistent theme set globally.** Call `theme_set()` once (e.g. a `theme_minimal()`-based
   theme) with a readable `base_size`; mute gridlines; remove chartjunk. Consistency across a
   project's figures matters more than per-plot flourishes.
9. **Title the story; annotate the point.** Use `labs()` for an informative title/subtitle, axis
   titles **with units**, and a `caption` naming the data **source**. Highlight/annotate the
   specific comparison the figure is making.
10. **Avoid the known traps.** No dual y-axes, no pie/donut, no 3D, no overplotting without
    remedy (use `alpha`, jitter, or binning), no misleading aspect ratios.
11. **Save reproducibly.** Always `ggsave()` with **explicit `width`, `height`, and `dpi`**.
    Vector (`.pdf`/`.svg`) for print/manuscript; `.png` (dpi ≥ 300) for slides/web. Choose a
    deliberate aspect ratio. Echo `ggsave()` for slides with `bg = "transparent"` per
    `r-code-conventions.md`.

## Minimal skeleton (adapt per project palette/theme)

```r
library(ggplot2); library(dplyr); library(forcats); library(scales)

theme_set(theme_minimal(base_size = 13) +
          theme(panel.grid.minor = element_blank(),
                plot.title = element_text(face = "bold")))

p <- df |>
  mutate(group = fct_reorder(group, value, .fun = median)) |>
  ggplot(aes(x = value, y = group)) +
  geom_boxplot(outlier.alpha = 0.3) +              # show the distribution
  scale_x_continuous(labels = label_percent()) +    # format the scale
  labs(title = "What the figure shows",
       x = "Outcome (units)", y = NULL,
       caption = "Source: <dataset>.")

ggsave("output/fig_name.pdf", p, width = 7, height = 5, dpi = 300)
```

## Checklist (run before any figure is "done")

```
[ ] Distribution shown where relevant (not just a point summary)
[ ] Factors ordered by value (fct_reorder), not alphabetical
[ ] Colorblind-safe palette matched to data type; color carries meaning
[ ] Scales formatted (percent/dollar/comma); no sci-notation; honest limits
[ ] Global theme_set(); chartjunk removed; gridlines muted
[ ] labs(): informative title, axis units, source caption
[ ] No dual axis / pie / 3D; overplotting remedied (alpha/jitter/bin)
[ ] ggsave() with explicit width/height/dpi; vector for print, png≥300 for slides
```

## Cross-references
- `.claude/rules/r-code-conventions.md` — general R standards (palette, transparent bg, ggsave dims)
- Kieran Healy, *Data Visualization: A Practical Introduction* — https://socviz.co
