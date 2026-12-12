# Video Game Sales Analysis (Python Fundamentals)

TripleTen Sprint 3 project: core Python (variables, strings, lists, loops, dictionaries and functions) applied to sales data for the 20 best-selling video games of all time.

## Goal
Use plain Python, with no libraries, to answer basic business questions about the best-selling games: how sales split by region, genre and publisher, and which titles lead.

## Dataset
A list of 20 games with rank, name, platform, release year, genre, publisher, and North America / Europe / Japan / global sales (millions of units). Source: adapted from VGChartz (public domain estimates). The data is embedded at the top of each script.

## Method
| Script | Skill | What it computes |
|---|---|---|
| `task1_variables.py` | Variables and arithmetic | Game count, average global sales, Wii Sports' share of total sales |
| `task2_strings.py` | String methods | Name cleanup, formatted best-seller label |
| `task3_lists.py` | Lists | Title list, adding a record, list length |
| `task4_loops.py` | `for` loops and conditionals | Top 10 by global sales, NA vs. JP totals, filtering |
| `task5_dictionaries.py` | Dictionaries | Sales by genre, game count by publisher, record lookup |
| `task6_functions.py` | Functions | `calculate_total_sales` (NA + EU + JP: 74.28M for Wii Sports), `filter_by_genre` (Platform, Sports), `get_summary` one-line report per game |

## Findings (printed by the scripts)
- **20** games, averaging **29.33 million** global sales each.
- **Wii Sports** is #1 with **82.74M** global sales, **14.10%** of the group's total.
- **North America** outsold Japan: **295.75M** vs. **78.72M** units.
- **Sports** is the top genre (**138.46M**), followed by **Platform** (**119.48M**).
- **Nintendo** published **17** of the 20 games (Take-Two 2, Microsoft 1).

## Sample output
```
$ python3 task1_variables.py
20
Average global sales: 29.33 million
Wii Sports share of total global sales: 14.10%
```

## How to run
Requires Python 3 only (no packages):
```bash
python3 task1_variables.py
python3 task4_loops.py
python3 task6_functions.py
```
