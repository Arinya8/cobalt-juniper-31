# Credit Card Risk Threshold Lab

> **Udbhav'26** (Coding Club, IIT Guwahati, hosted on Ovuge) - Finance track. Submissions close Dec 6, 2026, 11:59 PM IST (repo + brief + demo video).
> This repo starts as README + datasets; the build happens here. Framing and dataset links come from the private workspace [Arinya8/udbhav-2026](https://github.com/Arinya8/udbhav-2026) (`finance/ps6-credit-card-risk-threshold`), collected Dec 4.


**Track:** Finance  
**Official PDF:** [docs/Problem Statements for Udbhav-2026 hackathon.pdf](https://github.com/Arinya8/udbhav-2026/blob/main/docs/Problem%20Statements%20for%20Udbhav-2026%20hackathon.pdf)  

## Brief (official PDF)

dashboard with adjustable score threshold on historical accounts; backend trains interpretable classifier, reports reviewed/caught/missed defaults/false flags on holdout; compare two thresholds under a stated review capacity.  

## Problem framing (F = PDF fact, A = assumption)

CREDIT CARD RISK THRESHOLD LAB  
Actors: model validation analyst (F); review team with limited capacity (F).  
Trigger: choosing a score cut-off for the manual review queue (F).  
Current workflow: probably fixed cut-off or spreadsheets (A).  
Failure mechanism: a low cut-off floods the queue; a high one misses defaults (F).  
Frequency: each model review (A).  
Consequence: losses from missed defaults or wasted reviewer time (A).  
Constraints: simple interpretable classifier trained in the backend, scored on held-out accounts, no identifiers/outcome as inputs, compare 2+ thresholds under a stated capacity (F).  
Symptom: bad queue size or misses. Root cause: no visible trade-off between volume, caught defaults and false flags (A).  
Problem statement: "On held-out accounts, show reviewed count, defaults caught, defaults missed and false flags per threshold, and justify one threshold that keeps reviews within a stated capacity (e.g. 10% of accounts) while catching the most defaults."  
Evidence: confusion counts per threshold on holdout, leakage check on features, capacity rule written down.  
Out of scope: model tuning contests, deployment, fairness audit, cost modelling beyond the capacity rule.  

## Datasets (links verified Dec 4, ~12:40 AM IST)

Included in this repo: `default_of_credit_card_clients.xls` (30,000 accounts, UCI Default of Credit Card Clients, CC BY 4.0).


PS2 Credit card risk  
- UCI Default of Credit Card Clients: 30,000 accounts, 23 features, repayment and billing vars, 5.3 MB, CC BY 4.0 (recall). Matches the PS wording exactly. https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients
- Bigger: Home Credit Default Risk (300k+ applicants, many tables, Kaggle, competition rules): https://www.kaggle.com/c/home-credit-default-risk

## Alternative datasets (links verified Dec 4, ~12:44 AM IST)

Credit risk:  
- Give Me Some Credit (150k borrowers, delinquency label) https://www.kaggle.com/c/GiveMeSomeCredit
- German Credit (1k, tiny but classic) https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data
- CFPB HMDA mortgage data (millions of rows, public) https://www.consumerfinance.gov/data-research/hmda/
Note: Bank Marketing (UCI 222) is not default data, skip.  

## Phase-2 feature ideas (not in the PDF; keep core PDF requirements intact)

Credit risk  
- Cost-based threshold: set cost of a missed default vs a review, get the best cut-off
- ROC and precision-recall curves with a chosen-point marker
- Compare logistic regression vs a tree model on the same holdout
- Fairness check by age/gender group and explain top features per account

