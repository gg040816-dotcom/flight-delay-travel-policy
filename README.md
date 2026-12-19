# When You Fly Matters More Than Who You Fly With

Team A10 project for the Questrom Chart Champ Datathon at Boston University (Fall 2026).

## Question
A company wants to cut the cost of delayed and cancelled business trips. We were asked to suggest 2 to 4 changes to its travel policy that the data can actually support.

## Data
2025 on-time performance data from the U.S. Bureau of Transportation Statistics (BTS): all 6.4 million domestic flights.

The raw files are too large for GitHub. To run the notebook, download the 2025 monthly files from [BTS TranStats](https://www.transtats.bts.gov/) and save them in a `data/` folder as `2025_01.csv.gz` ... `2025_12.csv.gz`.

## Approach
For each proposed rule, we wrote down a "kill test" before running it. If a rule failed its test, we dropped it.

| Rule | Kill test | Result |
|---|---|---|
| Fly early | Does the morning advantage hold on the same route and airline? | Yes: the gap stays about 19–20 points |
| Fly in the night before (peak months) | Is the chance of losing the day at least 1.5x the yearly average? | Yes: 11.2% vs 5.0% |
| Size the time buffer | Does a buffer set on days 1–15 cover about 90% of delays on days 16–31? | Yes: 90.4% coverage |
| Prefer the reliable airline | Does a route's best airline in Jan–Jun stay best in Jul–Dec? | Yes: on 77% of routes |

We also checked other factors (day of week, month, region, airport, weather) to see if any of them changed these rules.

## Key Findings
- Delays build up through the day. Late-aircraft delay grows from 1.8 minutes per flight in the morning to 11.1 in the evening, consistent with delays carrying over to the same plane's later flights.
- Morning flights are much less likely to be late, even on the same route with the same airline.
- These are patterns from one year of data, not proof of cause. The data has no fares or trip purpose, so cost trade-offs are estimates.

## My Contributions
- Cleaned and prepared the October–December 2025 BTS monthly flight files for the team analysis
- Built and refined several of the key charts, including late rate by departure hour, missed connections by layover length and hub, model risk deciles, and airport-by-month disruption heatmaps
- Wrote the slide-by-slide storyline and helped connect each recommendation to its supporting analysis and the judging criteria
- Integrated the team's work into the final presentation and speaker script, revised both across several versions, and presented the "how you'll know it works" and "the ask" sections
- Found the BLS wage data used to estimate the cost of travelers' lost time and created an interactive trip-planner prototype in Claude to show how the booking rules could work in practice

## Tools
Python (pandas, NumPy, Matplotlib), Jupyter Notebook

## Running the Notebook
Python 3 with pandas, NumPy and Matplotlib is required. Place the 12 monthly BTS files in `data/`, then run the notebook from top to bottom.

## Team
Team A10: Shihan (Sienna) Huang, Jingyu Zhang, Chenxi Wu, Tobey Fung
