# World Cup Prediction with Python

This project is a beginner-friendly probability and statistics case study.

The objective is to predict the 2026 FIFA World Cup winner starting from the Round of 32. The notebook uses:

- Kaggle dataset Historical FIFA World Cup match results from 1930 to 2022
- Kaggle dataset FIFA ranking data
- Manually entered 2026 group-stage performance
- Simple probability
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

This is a simple application of probability but helps to viualize how these models work.

## How to run locally

1. Clone or download this repository.
2. Create a virtual environment if you need.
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
