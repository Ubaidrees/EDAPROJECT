# EDA Project: Penguins

**Course:** Python for AI, Ashri Tech (NASTP)
**Question:** How are the 3 penguin species different?

## About the project
This is an Exploratory Data Analysis (EDA) project on the penguins dataset.
The data has 344 penguins of 3 species (Adelie, Chinstrap and Gentoo) with
bill measurements, flipper length, body mass, sex and island.

## What I did
1. **Load** the data with pandas and look at the first rows.
2. **Inspect** the shape, column types, summary statistics and missing values.
3. **Clean** the data: dropped the 2 rows with no measurements, and marked
   the missing sex values as "Unknown" instead of guessing them.
4. **Explore** with groupby tables, a correlation, and 4 charts:
   penguins per species, average body mass by species, body mass by
   species and sex, and flipper length vs body mass.
5. **Conclude** the findings below.

## Key findings
- Gentoo are the heaviest species (about 5,076 g). Adelie and Chinstrap
  are about 3,700 g.
- Males are heavier than females in every species.
- Longer flippers go with heavier penguins (correlation 0.87).

## Files
- `project-1-penguins.ipynb` - the full analysis notebook with outputs
- `penguins.csv` - the dataset

## How to run
Open the notebook in Jupyter or Google Colab, keep `penguins.csv` in the
same folder, and run all cells from top to bottom.
