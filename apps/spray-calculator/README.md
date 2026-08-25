# Spray Calculator

Standalone, self-contained web app (`index.html`, no build step, no dependencies)
that replicates a sprayer calibration calculator with three modes:

- **Flow Rate** — solve for GPM given Speed, Spray Tip Spacing, and Application Rate.
- **Application Rate** — solve for Application Rate given Speed, Spacing, and Flow Rate.
- **Speed** — solve for Speed given Flow Rate, Spacing, and Application Rate.

## Formula

Standard agricultural sprayer calibration relation:

```
GPM = (GPA × MPH × W) / 5940
```

where `GPA` is gallons per acre, `MPH` is ground speed, and `W` is nozzle/spray
tip spacing in inches. Application Rate can be entered in **Gal/1000 sq-ft**
or **Gal/Acre** (1 acre = 43.56 × 1000 sq-ft); the app converts internally
before applying the formula, then converts the result back to the selected
unit.

## Usage

Open `index.html` directly in any browser — it has no external dependencies
or network calls. It's optimized for a mobile-width viewport but works on
desktop as well.
