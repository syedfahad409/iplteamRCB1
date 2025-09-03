# iplteamRCB1
# IPL Team Analysis – Royal Challengers Bengaluru (RCB)

## Project Overview
This project analyzes the performance of RCB players using IPL data to develop data-driven strategies for team selection, match preparation, and overall performance improvement.

## Objectives
- Identify top-performing players based on key metrics.
- Evaluate home vs. away performance, focusing on venues like M. Chinnaswamy Stadium.
- Analyze performance under pressure—especially in death overs.
- Offer recommendations for team composition and tactical decisions.

## Dataset
Data comes from IPL match records including:
- **player** — Player profiles (name, batting/bowling style)
- **matches** — Match metadata (venue, toss, winner, date)
- **ball_by_ball** — Ball-level event data
- **batsman_scored** — Runs per ball per batsman
- **wicket_taken** — Wicket details per ball

## Methodology
1. **Data cleaning** — Handle missing values and ensure data consistency.
2. **Exploratory Data Analysis (EDA)** — Trends by season, player, venue.
3. **Statistical Analysis (via SQL)**:
   - Compute strike rates, batting/bowling averages.
   - Venue-based performance breakdown.
   - Metrics under different match situations (e.g. powerplay, death overs).
4. **Insights & Recommendations** — Data-backed guidance for strategy and team selection.

## Setup Instructions
```bash
# Clone the repository
git clone https://github.com/yourusername/iplteam.git
cd iplteam

# Install dependencies
# (e.g., pip install -r requirements.txt or npm install if web stack)
pip install -r requirements.txt

# Run notebooks or scripts
python analyze.py  # or `jupyter notebook`
