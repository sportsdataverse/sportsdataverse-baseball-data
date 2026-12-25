# **sportsdataverse-baseball-data** <a href='https://py.sportsdataverse.org'><img alt="sportsdataverse-py logo" src='https://raw.githubusercontent.com/sportsdataverse/sportsdataverse-py/main/docs/static/img/sdv-py-logo.png' align="right" width="20%" min-width="100px"/></a>

**MLB pitch-by-pitch files from Baseball Savant, and season batting and pitching lines from FanGraphs.**

<!-- badges: start -->

[![Statcast](https://img.shields.io/github/actions/workflow/status/sportsdataverse/sportsdataverse-baseball-data/pybaseball-pbp.yml?branch=main&label=Statcast&logo=github&style=for-the-badge)](https://github.com/sportsdataverse/sportsdataverse-baseball-data/actions/workflows/pybaseball-pbp.yml?query=branch%3Amain)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg?style=for-the-badge)](https://github.com/sportsdataverse/sportsdataverse-baseball-data/blob/main/LICENSE)
[![Contributors](https://img.shields.io/github/contributors/sportsdataverse/sportsdataverse-baseball-data?style=for-the-badge)](https://github.com/sportsdataverse/sportsdataverse-baseball-data/graphs/contributors)
[![GitHub stars](https://img.shields.io/github/stars/sportsdataverse/sportsdataverse-baseball-data?logo=github&style=for-the-badge)](https://github.com/sportsdataverse/sportsdataverse-baseball-data)
[![X Follow](https://img.shields.io/twitter/follow/SportsDataverse?color=blue&label=%40SportsDataverse&logo=x&style=for-the-badge)](https://x.com/SportsDataverse)

<!-- badges: end -->

This repository holds Major League Baseball data as plain CSV files: pitch-by-pitch records from Baseball Savant, two
files a month, and one season line per player from FanGraphs. The scripts download both with
[pybaseball](https://github.com/jldbc/pybaseball).

**The 2025 pitch files are missing.** Pitch-by-pitch covers 1974 to 2024 and 2026.

## **Pipeline diagram**

```mermaid
flowchart LR
    S[Baseball Savant] --> P[py_baseball_pbp.py]
    F[FanGraphs] --> B[py_baseball_batting.py and<br/>py_baseball_pitching.py]
    P --> G[gamelogs/]
    B --> H[batting/season_box/ and<br/>pitching/season_box/]
```

## **What it produces**

| Dataset | Path | Seasons |
|---|---|---|
| Pitch by pitch | `gamelogs/{year}_{month}_{01 or 02}_statcast.csv` | 1974-2024, 2026 |
| Batting season lines | `batting/season_box/{year}_batting_season_box.csv` | 1880-2022 |
| Pitching season lines | `pitching/season_box/{year}_pitching_season_box.csv` | 1880-2022 |

- Each month is split into two files with about the same number of rows. `01` and `02` are halves, not dates.
- Column names are Baseball Savant's own, plus `month` and `day`.
- Older seasons have one row for each plate appearance, and the pitch columns are blank.
- Season lines include every player, with no minimum of plate appearances or innings.

## **Usage**

### **Read a file**

```python
import pandas as pd

base = "https://raw.githubusercontent.com/sportsdataverse/sportsdataverse-baseball-data/main"

pitches = pd.read_csv(f"{base}/gamelogs/2026_09_01_statcast.csv", low_memory=False)
pitches.shape
# (54341, 121)
(pitches["events"] == "home_run").sum()
# 415

batting = pd.read_csv(f"{base}/batting/season_box/2022_batting_season_box.csv")
batting.loc[0, ["Name", "HR", "WAR"]].tolist()
# ['Aaron Judge', 62, 11.4]
```

### **Refresh the pitch files**

```sh
pip install pybaseball pandas requests
python py_baseball_pbp.py
```

It takes no options. It downloads March 1 to December 1 of the current year and rewrites that year's files.

## **Repository layout**

<!-- BEGIN GENERATED: layout -->

```
sportsdataverse-baseball-data/
├── batting/
│   └── season_box/
├── gamelogs/
└── pitching/
    └── season_box/
```

<!-- END GENERATED: layout -->

## **Reports & explainers**

There are no reports for this repository.

<!-- BEGIN GENERATED: reports -->

| Report | What it is | Last updated |
|---|---|---|
| _none yet_ | — | — |

<!-- END GENERATED: reports -->

## **Automation & status**

The Statcast workflow runs every day at 07:00 UTC from March to November and commits the current season's pitch files
to `main`. It also runs on a push or pull request to `main`, so put `[skip ci]` in the commit message of a change that
should not start a download. A second workflow, `blank.yml`, only clones Retrosheet and saves nothing. No workflow
updates the season lines.

<!-- BEGIN GENERATED: status -->

| workflow | schedule | last run |
|---|---|---|
| [![blank.yml](https://github.com/sportsdataverse/sportsdataverse-baseball-data/actions/workflows/blank.yml/badge.svg)](https://github.com/sportsdataverse/sportsdataverse-baseball-data/actions/workflows/blank.yml) | daily 01:00 UTC | no recent run |
| [![pybaseball-pbp.yml](https://github.com/sportsdataverse/sportsdataverse-baseball-data/actions/workflows/pybaseball-pbp.yml/badge.svg)](https://github.com/sportsdataverse/sportsdataverse-baseball-data/actions/workflows/pybaseball-pbp.yml) | daily 07:00 UTC in Mar-Nov | 2026-12-11 |

<!-- END GENERATED: status -->

## **Consumers**

No SportsDataverse package loads these files. Read them directly, as above. For MLB data with loaders, use
[baseballr](https://github.com/BillPetti/baseballr) in R or
[sportsdataverse-py](https://github.com/sportsdataverse/sportsdataverse-py) in Python.

Related repositories: [baseballr-data](https://github.com/sportsdataverse/baseballr-data).

## **Stage inventory**

| Script | What it does |
|---|---|
| `py_baseball_pbp.py` | Downloads this year's pitches into `gamelogs/` |
| `py_baseball_batting.py` | Holds `get_season_batting(first, last)`, which downloads FanGraphs season batting lines. Running the file does a different test and writes `test.csv`, so call the function: `python -c "import py_baseball_batting as b; b.get_season_batting(2022)"` |
| `py_baseball_pitching.py` | Downloads FanGraphs season pitching lines, 1880-2022. Its path is written for Windows: on other systems the files land in the top folder |
| `generate_batting_stats.py` | Computes batting stats from `gamelogs/`; its paths are written for Windows |
| `PySimpleGUI.py` | A saved copy of an outside library, not part of the pipeline |

## **Maintainer setup**

The scripts need Python 3 and the packages above, and the batting script also needs `sportsdataverse` and `tqdm`. They
need no keys.

To fill the missing 2025 files, change the year loop in `py_baseball_pbp.py` to `for i in [2025]:`, run it from the
repository root, and commit the new `gamelogs/2025_*` files. Don't change only the dates: the file names come from the
loop's year, so this year's files would be overwritten.

## **The SportsDataverse**

`sportsdataverse-baseball-data` is part of the [SportsDataverse](https://sportsdataverse.org/), a set of
open-source packages for sports data. It holds MLB pitch and season files as CSV.

| Package | Sport / Scope |
|---|---|
| [**cfbfastR**](https://cfbfastR.sportsdataverse.org/) | College football |
| [**hoopR**](https://hoopR.sportsdataverse.org/) | Men's basketball (NBA and NCAA) |
| [**wehoop**](https://wehoop.sportsdataverse.org/) | Women's basketball (WNBA and NCAA) |
| [**fastRhockey**](https://fastRhockey.sportsdataverse.org/) | Hockey (NHL and PWHL) |
| [**baseballr**](https://billpetti.github.io/baseballr/) | Baseball (MLB, MiLB, NCAA) |
| [**softballR**](https://github.com/sportsdataverse/softballR) | College softball |
| [**oddsapiR**](https://oddsapiR.sportsdataverse.org/) | Sports betting odds |
| [**recruitR**](https://recruitR.sportsdataverse.org/) | College football recruiting |
| [**usfootballR**](https://usfootballR.sportsdataverse.org/) | US soccer |
| [**cfbseedR**](https://cfbseedR.sportsdataverse.org/) · [**cfb4th**](https://cfb4th.sportsdataverse.org/) | CFB playoff simulation · fourth-down decisions |
| [**cfbplotR**](https://cfbplotR.sportsdataverse.org/) · [**sdvplotR**](https://sdvplotR.sportsdataverse.org/) · [**sportyR**](https://sportyR.sportsdataverse.org/) | Logos, colors, tables · playing surfaces |
| [**sportsdataverse-R**](https://r.sportsdataverse.org/) | Umbrella R metapackage |
| [**sportsdataverse-py**](https://py.sportsdataverse.org/) · [**sportsdataverse.js**](https://js.sportsdataverse.org/) | Python and Node.js |

See the full ecosystem at [sportsdataverse.org](https://sportsdataverse.org/).

## **Follow the [SportsDataverse](https://x.com/SportsDataverse) on X and star this repo**

[![X Follow](https://img.shields.io/twitter/follow/SportsDataverse?color=blue&label=%40SportsDataverse&logo=x&style=for-the-badge)](https://x.com/SportsDataverse)

[![GitHub stars](https://img.shields.io/github/stars/sportsdataverse/sportsdataverse-baseball-data.svg?color=eee&logo=github&style=for-the-badge&label=Star%20sportsdataverse--baseball--data&maxAge=2592000)](https://github.com/sportsdataverse/sportsdataverse-baseball-data)

## **Our Authors**

- [Saiem Gilani](https://x.com/saiemgilani)
  <a href="https://x.com/saiemgilani" target="blank"><img src="https://img.shields.io/twitter/follow/saiemgilani?color=blue&label=%40saiemgilani&logo=x&style=for-the-badge" alt="@saiemgilani" /></a>
  <a href="https://github.com/saiemgilani" target="blank"><img src="https://img.shields.io/github/followers/saiemgilani?color=eee&logo=Github&style=for-the-badge" alt="@saiemgilani" /></a>

## **Citations**

To cite this data in publications, please use:

```bibtex
@misc{sportsdataverse_baseball_data,
  author = {Gilani, Saiem},
  title = {sportsdataverse-baseball-data: MLB pitch-by-pitch and season files for the SportsDataverse},
  url = {https://github.com/sportsdataverse/sportsdataverse-baseball-data},
  year = {2026}
}
```

## **License**

The data in this repository and its releases is licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see [LICENSE](LICENSE). You may share and adapt SportsDataverse's part of it for any purpose, including commercially, as long as you give credit. Suggested credit: "Data: SportsDataverse (sportsdataverse.org), CC BY 4.0."

The license covers SportsDataverse's rights in the data: how it was collected, cleaned, joined and modeled. It doesn't grant rights a source holds itself, such as league or team names and logos or a provider's own terms, and it doesn't cover betting lines or odds that appear in the data.

How this applies to private research, commercial use and upstream providers' terms: see [DATA-USE.md](https://github.com/sportsdataverse/sportsdataverse-data/blob/main/DATA-USE.md).
