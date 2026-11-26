# How media effects unfold

An interactive dashboard that simulates how the effect of repeated media use on an outcome develops over time, depending on

- the **effect size** of a single exposure (standardized *d* or raw units),
- the **frequency** of exposure,
- the **development** of the effect across repeated exposures (stable, sensitization, habituation, sensitization then habituation), and
- the **stability** of the outcome (half-life of a single effect, equivalent to an autoregressive coefficient).

It accompanies the paper *Statistically significant is not always practically relevant* (in preparation). The model is explained on the dashboard's "About the model" page.

## Use

Open `docs/index.html` in a browser, or visit the GitHub Pages site of this repository.

## Build

The dashboard is a single [Quarto](https://quarto.org) file using Observable JS, so no R or Python is needed.

```bash
quarto render index.qmd   # writes docs/index.html
```

## Publish on GitHub Pages

Either set *Settings → Pages → Build and deployment* to *Deploy from a branch*, branch `main`, folder `/docs` (commit the rendered `docs/`), or use the included workflow `.github/workflows/publish.yml`, which renders the file on every push and deploys it.

## Citation

Please cite the accompanying paper. A DOI for this repository can be created by connecting it to Zenodo.

## License

MIT
