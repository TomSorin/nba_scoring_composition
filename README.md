NBA Winning Formula: 2024-25 Season Dashboard
Team
Tom Sorin, Amir Abraham, Marc Mullally

An interactive Dash web app that helps NBA team analysts see what separates winning teams from losing ones. Upload a season of team game logs and explore four linked charts: shooting efficiency, scoring-margin trends, home vs. away win rates, and each team's scoring composition.

How to run the project

Clone the repo and open a terminal in the project folder:
git clone https://github.com/TomSorin/nba_scoring_composition.git
cd nba_scoring_composition

Install the requirements:
py install -r requirements.txt

Start the app:
py app.py

Open http://127.0.0.1:8050 in your browser.
Upload data/nba_games_2025.csv (or any file in the same format) using the upload box.

Project Features
File upload: every chart is built from the CSV you upload, not hard-coded data.
Four charts:
Turnovers vs. Field Goal %: scatter plot of every team-game, colored by win/loss.
Average Scoring Margin: 10-game rolling plus/minus over the season.
Home vs. Away Win %: highlight table showing how many teams won more at home.
Scoring Composition (custom chart): share of points from 2-pointers, 3-pointers and free throws, built as a custom Dash/React component.
Linked interaction: pick a team in the dropdown, or click a team in the home/away or scoring chart, and the other charts update to that team.

Data
data/nba_games_2025.csv contains team game logs for the 2024-25 NBA regular season: 2,460 rows (30 teams × 82 games) and 29 columns. Each row is one team's box score for one game.


To use your own file, it must be a CSV with at least these columns:
team_name, game_date, matchup, wl, fg_pct, tov, plus_minus, fgm, fg3m, ftm, pts

In matchup, home games read like BOS vs. NYK and away games like BOS @ NYK.

Project structure
nba_scoring_composition/
├── app.py                  # Dash app: layout, upload, and callbacks
├── home_away_chart.py      # Home vs. away win % chart
├── scoring_chart.py        # Data prep for the scoring composition chart
├── nba_custom/             # Custom Dash component (React, no build step)
│   ├── __init__.py
│   └── scoring_component.js
├── data/
│   └── nba_games_2025.csv
└── requirements.txt