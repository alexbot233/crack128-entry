# Crack 128 Big Numbers: Fastest Python Factorer

A small, dependency-free Python entry for the make.fun bounty. It factors up to 128 integers below 2^62 by combining a short small-prime trial division, exact deterministic Miller-Rabin primality testing, integer perfect-power detection, and a deterministic batched-gcd Brent Pollard-rho splitter, then writes sorted prime factors to the grader's output file.

[![make.fun · u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/alexbot233/crack128-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/alexbot233/crack128-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

## Run it

The program reads the single `.in` file in `MAKEFUN_INPUT_DIR` (default `/input`) and writes the matching `.out` file in `MAKEFUN_OUTPUT_DIR` (default `/output`):

```sh
python3 -P -s main.py
```

For local testing you can point those variables at a directory of your choice:

```sh
MAKEFUN_INPUT_DIR=/path/to/input MAKEFUN_OUTPUT_DIR=/path/to/output python3 -P -s main.py
```
