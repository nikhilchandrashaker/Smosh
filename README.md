# Smosh Social Media Analytics

A data-science portfolio project on the Smosh YouTube network (2005 to 2026): how the main channel grew, how its growth changed across four ownership eras, and how the sister channels and other platforms fit around it.

**Headline findings**

- The main channel gained about 15.5M of its 27.2M subscribers between April 2012 and early 2015 (roughly 400-520K per month). Since mid-2024 it adds about 17K per month.
- Single growth curves (logistic, Gompertz) fit the full history poorly at the tail because the data look like two regimes. A saturating model fit after 2015 is used for outlook, alongside a simple recent-pace projection.
- Era comparisons after 2015 (late Defy, Mythical, independent again) have overlapping uncertainty ranges, so the data do not show that any ownership change moved growth by itself.
- Smosh Pit pulls about 20x the monthly views per subscriber of the main channel in October 2026, driven in part by a few viral Shorts.

## Contents

| Path | What it is |
|---|---|
| `paper/Smosh_Social_Media_Analytics.pdf` | Research paper (8 pages) with Smosh-colored figures and tables |
| `dashboard/index.html` | Interactive dashboard (Chart.js; open in a browser) |
| `data/` | Datasets (see below) |
| `figures/` | Seven PNG figures used in the paper |
| `models/` | Python scripts and `results.json` |

## Datasets (`data/`)

| File | Rows | Description |
|---|---|---|
| `subscriber_milestones.csv` | 14 | Main-channel subscriber anchors with `date_precision` and `confidence` |
| `channel_snapshots.csv` | 13 | Subs, views, video counts for Smosh, Pit, Games, SmoshAlike; `kind` is observed or derived |
| `monthly_subs_estimate.csv` | 234 | **Modeled** monthly series (median, p10, p90), not observed data |
| `timeline_events.csv` | 40 | Ownership, cast, format, channel and recognition events |
| `channels.csv` | 7 | Channel registry |
| `platform_reach.csv` | 4 | YouTube, Instagram, TikTok, X follower counts |
| `recent_videos_sample.csv`, `recent_monthly.csv` | 5, 2 | Small recent samples from Smosh Pit and October 2026 changes |

## Methods

1. Monotone cubic (PCHIP) interpolation of log subscribers between anchors.
2. Monte Carlo uncertainty (2,000 draws) that perturbs values and dates by confidence and date precision.
3. Logistic, Gompertz and exponential fits compared by AICc; a saturating exponential for the post-2015 regime.
4. Era comparison of net monthly gains, network concentration and per-subscriber view metrics.

## Reproduce

```bash
pip install pandas numpy scipy matplotlib reportlab pillow
python models/build_data.py
python models/analysis.py
python paper/make_paper.py
cd dashboard && python build_dashboard.py
```

## Limitations

- Only 14 subscriber anchors; five are medium or low confidence, and there is a seven-year gap between 2015 and 2021.
- Counts come from third-party trackers and press, rounded by the sources. Dates for some events have only year or month precision.
- Noise levels in the Monte Carlo are judgment calls (top of `analysis.py`).
- No per-video catalog, demographics or revenue; no data for Shut Up! Cartoons, ElSmosh or SmoshCast.
- Era comparisons are descriptive, not causal.

## Sources

Tubefilter, TheWrap, Wikipedia, vidIQ, Social Blade, SpeakRJ, CreatorDB, IQFluence, InfluencerFee, Television Academy. Full list in the paper. All data retrieved December 2026.

Author: Nikhil Chandrashaker. GitHub: github.com/nikhilchandrashaker
