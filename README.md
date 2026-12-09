# IT Support Ticket SLA Analysis

Analysis of IT support tickets to find what causes SLA breaches, plus a model that predicts which tickets will be late.

## Key findings
- Server tickets breach SLA 66% of the time; Email and Login under 5%.
- Category is by far the strongest predictor. Team and priority matter very little.
- Baseline model: 81% accuracy, 55% precision, 59% recall.

## What I did
1. Created a practice dataset of 1,000 tickets
2. Checked data quality and explored breach rates by category
3. Trained logistic regression and random forest models
4. Compared results and identified the most important features

## Recommendations
- Prioritise improving Server ticket handling
- Add features like time raised, reassignments and queue size to improve prediction

## Note
Data is synthetic, built for practice. The approach is designed to be rerun on real ticket data.

## Tools
Python, pandas, scikit-learn, matplotlib
