# Personality Test

A C++ command-line quiz that uses the OCEAN five-factor model: openness, conscientiousness, extraversion, agreeableness, and neuroticism.

The quiz selects questions from a data file, records the answers, calculates a score profile, and compares that profile with character profiles using cosine similarity.

## Files

- `main.cpp` — command-line flow and file loading
- `driver.h` — question, scoring, normalization, and similarity functions
- `myrandom.h` — random number helper
- `questions.txt` — question bank
- `*.people` — character profile data used for comparisons

## Build

With a C++11 compiler:

```bash
g++ -std=c++11 -Wall -Wextra -pedantic main.cpp -o personality-test
```

## Run

Run the program from the repository directory so it can find the question and character data files:

```bash
./personality-test
```

Choose how many questions to answer, respond using the 1–5 scale, and then choose a profile collection to compare against. Enter `0` at the comparison menu to exit.