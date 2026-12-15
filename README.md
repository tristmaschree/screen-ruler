# screen-ruler

A true-to-size ruler for your screen. It fills a browser window with centimetres along the top and left edges and inches along the bottom and right. Resizing the window changes how much it can measure, never the scale: 1 cm stays 1 cm.

![Screen ruler](screenshot.png)

## Use

```bash
git clone https://github.com/tristmaschree/screen-ruler.git ~/Developer/screen-ruler
echo "alias ruler='~/Developer/screen-ruler/ruler'" >> ~/.zshrc && source ~/.zshrc
ruler
```

- `ruler` opens the page with whatever opens `.html` files on your Mac.
- `ruler -b "Google Chrome"` (or `-b Safari`) picks a browser. Set `RULER_BROWSER` to make that the default.

No install needed beyond that: it's a single HTML file, and opening `index.html` directly works too.

## Calibrate once

A web page can't know your screen's physical size, so the first launch asks you to calibrate:

- **Credit card (most exact):** hold any standard bank or ID card (85.6 × 54 mm) against the screen and drag the outline until it matches.
- **Pick your screen:** choose your Mac model, or enter an external display's diagonal.

Calibration is saved in the browser per screen, so stick to one browser. It adjusts for browser zoom and display-scaling changes in Chromium-based browsers; in Safari, keep zoom at 100%.

## Measure

Drag anywhere to measure a distance. Shrink the window to a thin strip for a classic two-sided ruler.

| Key | Does |
| --- | --- |
| `G` | Toggle a faint grid (5 mm / 1 cm, or ¼ in / 1 in) |
| `H` | Hide or show the info box |
| `U` | Cycle units: cm + in, cm, in |
| `C` | Open calibration |
| `Shift` (while dragging) | Keep the line straight |
| `Esc` | Clear the measurement |
