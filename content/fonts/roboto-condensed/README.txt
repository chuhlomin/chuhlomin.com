Roboto Condensed

Vendored from [googlefonts/roboto-3-classic v3.016](https://github.com/googlefonts/roboto-3-classic/releases/tag/v3.016),
commit `5166f3d07889bf7d3732fb72e09623d7e52f862b`.
Distributed under the SIL Open Font License 1.1. See [OFL.txt](OFL.txt).

The two variable fonts cover weights 100 through 900, upright and italic,
including the release's Latin, Greek, and Cyrillic characters. No glyphs were
removed. The site serves these files locally and does not use Google Fonts.

To reproduce the WOFF2 files, download and extract `Roboto_v3.016.zip` from
the release, then install `fonttools[woff]==4.62.1` in a temporary Python
environment and run this from the extracted directory:

```python
from fontTools.ttLib import TTFont

for source, target in [
    ('RobotoCondensed[wght].ttf', 'RobotoCondensed.woff2'),
    ('RobotoCondensed-Italic[wght].ttf', 'RobotoCondensed-Italic.woff2'),
]:
    font = TTFont('web/condensed/' + source)
    font.flavor = 'woff2'
    font.save(target)
```

Copy the results into this directory. The license was copied from `OFL.txt`
at the commit above. WOFF2 compression used Brotli 1.2.1.
