# PS6: Credit Card Risk Threshold Lab (enhanced prompt)

> 24-hour hackathon build prompt, bulletified. Source: Minakshi's PS prompt set. Paste into an AI assistant for planning only; the team must lead design, build and validation (Udbhav AI rule).

- Act as a credit risk analyst, interpretable machine learning engineer, model validation specialist, and pragmatic hackathon technical lead.
- Analyze the problem statement: "Credit Card Risk Threshold Lab".
- The objective is to build an interactive dashboard that allows a model validation analyst to adjust a credit risk score threshold and observe how many historical accounts would enter a manual review queue, how many observed defaults would be correctly flagged or missed, and how many accounts would be flagged without an observed default.
- The backend must train a simple classifier, score held-out accounts, and calculate dashboard metrics using those predictions.
- At least two thresholds must be compared under a stated review capacity.

- Design a technically sound, demonstrable MVP that can be developed within 24 hours.

## 1. Problem Definition

- Identify the analyst, credit risk team, and manual review decision-makers.
- Define the current credit risk review workflow and the operational tradeoff between detecting more defaults and overloading the manual review queue.
- Explain why selecting a classification threshold based only on accuracy is inadequate.
- Separate model discrimination from operational threshold selection.
- Identify assumptions about historical account data, observed defaults, feature availability, class imbalance, and review capacity.
- Formulate a precise, testable problem statement.

## 2. MVP And Scope

- Define the minimum workflow: historical dataset → data validation → train/test separation → baseline classifier → held-out account scoring → threshold selection → confusion matrix calculation → dashboard visualization.
- Specify the analyst's interactions, inputs, outputs, and expected behavior.
- Define a manageable dataset and identify essential features.
- Ensure identifiers and outcome variables are excluded from model inputs.
- Identify which components can be precomputed and which must update dynamically when the threshold changes.

## 3. Features And Technical Architecture

- Recommend an interpretable baseline classifier, such as logistic regression or a decision tree, and justify the selection.
- Identify a suitable public credit-risk dataset and explain its target variable, feature structure, limitations, and preprocessing requirements.
- Define leakage prevention, categorical encoding, missing-value handling, class imbalance considerations, and reproducible train/test splitting.
- Define the scoring API, threshold-adjustment interface, and dashboard.
- Specify the confusion matrix calculations: - True positives: observed defaults flagged for review. - False positives: non-default accounts flagged for review. - False negatives: observed defaults not flagged. - True negatives: non-default accounts not flagged.
- Include review volume, recall, precision, false-positive count, missed defaults, and capacity utilization.
- Ensure threshold changes recalculate results from the same held-out predictions rather than retraining the model.

## 4. Measurable Success Criteria

- Define minimum data-validation checks, model training success, holdout integrity, metric correctness, threshold responsiveness, and dashboard performance.
- Establish at least two meaningful threshold scenarios.
- Define a fixed manual review capacity and determine how to assess whether each threshold fits it.
- Explain tradeoffs between recall, precision, false positives, and missed defaults.
- Set acceptance criteria before testing.
- Include a hand-verified confusion matrix example.
- Do not fabricate model accuracy or claim that a demonstration model is production-ready for lending decisions.

## 5. Three-Phase Execution Roadmap

- Create exactly three sequential phases:

### Phase 1: Dataset selection, feature audit, leakage prevention, preprocessing, and baseline model training.

### Phase 2: Held-out scoring, threshold calculation engine, frontend dashboard, and dynamic metric updates.

### Phase 3: Threshold comparison, capacity-based analysis, metric verification, and final demonstration.

- For each phase specify tasks, deliverables, owner roles, effort ranges, dependencies, acceptance criteria, and contingencies.
- Fit the work into 24 hours.

## 6. Final Demonstration

- Create a realistic analyst scenario using the same held-out accounts across at least two thresholds.
- Demonstrate how review volume, defaults caught, false positives, and missed defaults change.
- Show which threshold satisfies the stated capacity and justify the tradeoff.
- Include a clear confusion matrix and explain the model's limitations.

- OUTPUT: Deliver an implementation-ready credit risk MVP blueprint with defensible dataset selection, leakage controls, interpretable modeling, threshold mathematics, measurable metrics, and a realistic three-phase 24-hour roadmap.
- Optimize for a correct and explainable model validation workflow rather than an elaborate banking application.

