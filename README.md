# World Cup Prediction with Python

This project is a beginner-friendly probability and statistics case study.

The objective is to predict the 2026 FIFA World Cup winner starting from the Round of 32. The notebook uses:

- Historical FIFA World Cup match results from 1930 to 2022
- FIFA ranking data
- Manually entered 2026 group-stage performance
- A simple probability formula
- Monte Carlo simulation

This is not intended to be a professional betting model. It is an educational project designed to explain how probability and simulation can be applied to a real-world sports problem.

## Project structure

```text
world-cup-prediction/
│
├── world_cup_probability_lecture.ipynb
├── README.md
├── requirements.txt
│
└── data/
    ├── matches_1930_2022.csv
    ├── fifa_ranking_2026-06-08.csv
    ├── fifa_ranking_2022-10-06.csv
    ├── schedule_2026.csv
    └── world_cup.csv
```

## How the model works

The model creates a simple score for each team.

```text
Final team score = historical score + ranking bonus + group-stage bonus
```

Then, for any match between Team A and Team B:

```text
Probability Team A wins = Team A score / (Team A score + Team B score)
```

This simple formula is easy to explain and works well for a probability lecture.

## Main concepts covered

- Loading CSV files with pandas
- Cleaning and transforming data
- Creating team-level statistics
- Calculating win rates
- Turning scores into probabilities
- Predicting a knockout bracket
- Running a Monte Carlo simulation
- Visualizing champion probabilities

## How to run locally

1. Clone or download this repository.
2. Create a virtual environment if you want.
3. Install the required packages:

```bash
pip install -r requirements.txt
```

4. Open the notebook in VS Code or Jupyter:

```bash
jupyter notebook world_cup_probability_lecture.ipynb
```

Or open the `.ipynb` file directly in VS Code.

## Notes

The 2026 group-stage data is manually entered in the notebook because the uploaded `schedule_2026.csv` file contains the schedule, but not match results.

The model is intentionally simple. The goal is to teach probability, not to build the most advanced football prediction model.
