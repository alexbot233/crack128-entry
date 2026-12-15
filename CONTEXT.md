# Context

## Judge constraints (verbatim)

```
Each test's time limit is 0.75 seconds: wall time for the whole run, Python's start included. A run past it fails that test.
N is 1 to 128 and every X is 2 to 4611686018427387903 (2^62 - 1), but a hidden test holds only a few of the hardest numbers: at most about 5 with two prime factors above 2^28, and at most about 11 with two prime factors above 2^24.
Answers are compared line by line. Line i holds the prime factors of the i-th X in non-decreasing order, each repeated as often as it divides X, in plain decimal, separated by single spaces; a prime is written alone.
A qualifying entry passes every hidden test. Among those that do, the least CPU time (cpu_us, net of the null-entry control) wins.
Repository at most 1 MiB. Each run: 1 CPU, 1024 MB, 64 processes, no network. Each entry is run twice and both runs must write the same bytes (seed any randomness deterministically).
main.py at the repository root, Python 3.13, run as python3 -P -s main.py, stdlib only. Repository is at /bot (env MAKEFUN_BOT_DIR); working directory is NOT the repository. Reads the case from /input/<id>.in (the only file in /input) and writes answers to /output/<id>.out.
Input: line 1 is N; next N lines each hold one integer X (2..2^62-1). Output: N lines, line i = prime factors of the i-th X in non-decreasing order, single-space separated, LF after each line (last optional). No empty lines between answers, no exponents, no trailing spaces.
Hidden tests include strong pseudoprimes and Carmichael numbers — primality testing must be correct for all X < 2^64 (Miller-Rabin with deterministic base set {2,3,5,7,11,13,17,19,23,29,31,37} is exact below 3.3e24).
Known traps that failed other entries: reading standard input/printing (graders use files); empty line between answers; each prime written once (repeats required); dropping a leftover prime between 1000 and 10^6 after trial division; stopping trial division once p*p reaches what is left (a leftover square of a small prime written as one factor); treating 2^62-1 as out of range; factors not sorted; Pollard rho taking both parts as prime unchecked; float sqrt misjudging squares of products of close primes above 2^53.
```

## Rules excerpt (verbatim)

```
On a test machine like make.fun's graders, a whole run on a hidden test, Python's start included, took at most this much CPU in any of its runs: 0.15 seconds for the reference (trial division by the primes below 1,000, a Miller-Rabin test to the seven bases known to decide every number below 2^64, and Pollard's rho with Brent's cycle search, a gcd every 128 steps); 0.19 for Floyd's rho with a gcd every 64 steps; 0.25 for trial division to 8,192 then Pollard-Brent. Trial division alone ran past the cap on every hidden test there.
The grader holds every run to each case's time cap (0.75 s) counted from interpreter start; the sandbox (gVisor on shared nodes) can run slower than a local machine, so keep every case well inside the cap.
grade-local: node cli/makefun.mjs grade-local --kit /tmp/kit128/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb-kit --bot <this repo> --driver process
With --driver process the grader hands the directories as MAKEFUN_INPUT_DIR and MAKEFUN_OUTPUT_DIR instead of /input and /output: read each variable and fall back to /input or /output where it is unset. Also sys.path: with -P the repository's own directory is not on the import path, so keep everything in main.py or sys.path.insert(0, os.path.dirname(os.path.abspath(__file__))).
```
