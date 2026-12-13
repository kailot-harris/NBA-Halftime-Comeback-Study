# NBA Halftime Comebacks - Team Trait or Chance?

Which NBA teams are more likely to come back in the second half when trailing at halftime, and is that a team trait beyond overall strength?

## Files

| File | Contents |
|---|---|
| [`halftime_comeback_study.qmd`](halftime_comeback_study.qmd) | Source: code and write-up |
| [`halftime_comeback_study.html`](halftime_comeback_study.html) | Rendered report, self-contained. Download it and open it in a browser |

## Approach

1. Import schedules and play-by-play from GitHub raw files.
2. Reduce each game to its halftime and final score.
3. Rate team strength before every game with an Elo rating.
4. Model the expected second half from the halftime margin, team strength and home court.
5. Compare actual comebacks with expected comebacks.
6. Test whether the difference repeats (split-half reliability, season to season agreement and a simulation of chance).

## Findings

The 2016-17 to 2025-26 seasons (without 2019-20) build the expectation, and 2026-27 is measured through December 8, 2026.

- **The expectation holds up.** Across past seasons, trailing teams won 26.3% of games against an expected 26.3%.
- **Comeback performance does not repeat.** The highest split-half correlation was 0.36, below the 0.5 bar for an early read.
- **The current gap between teams is ordinary.** It is 4.8 wins over expected, against a median of 5.2 in seasons simulated from chance alone.

No team can be shown to be more likely to come back beyond what its strength, the size of the deficit and home court already explain.

## Reproducing the Report

Requirements: R (run with 4.5.2), [Quarto](https://quarto.org), and the `tidyverse`, `arrow` and `knitr` packages.

```r
install.packages(c("tidyverse", "arrow", "knitr"))
```

```sh
quarto render halftime_comeback_study.qmd --embed-resources
```

The first run downloads about 250 MB of parquet files into `data/raw/`, which is not tracked by git. Later runs reuse them.

## Data

Gilani, S. (n.d.). *hoopR-nba-data* [Data set]. SportsDataverse. https://github.com/sportsdataverse/hoopR-nba-data

## License

The code and write-up are released under the [MIT License](LICENSE). The data belongs to its own sources.
