# Episode 22 Cheat Sheet: Data Analytics in Financial Reporting

## The Four Types of Analytics — Know Cold

| # | Type | Question | Memory Cue |
|---|------|----------|------------|
| 1 | Descriptive | What happened? | **Look back** |
| 2 | Diagnostic | Why did it happen? | **Dig in** |
| 3 | Predictive | What's likely to happen? | **Look ahead** |
| 4 | Prescriptive | What should we do? | **Act on it** |

> **Memory trick:** "D-D-P-P" in order of sophistication — Describe, Diagnose, Predict, Prescribe. Each answers a harder question than the last.

## Regression Analysis Quick Reference

| Term | Meaning |
|------|---------|
| Dependent variable | The thing you're predicting (e.g., total cost) |
| Independent variable(s) | The driver(s) (e.g., units produced, machine hours) |
| Simple regression | ONE independent variable |
| Multiple regression | TWO OR MORE independent variables |
| R-squared | % of variation in the dependent variable explained by the model (0 to 1) |

### Worked Example
| Step | Value |
|------|-------|
| Fitted equation | Cost = $50,000 + $12/unit |
| Units | 8,000 |
| Predicted cost | $50,000 + ($12 × 8,000) = $146,000 |
| Actual cost | $155,000 |
| Variance | $9,000 unfavorable → investigate (diagnostic) |

### R-squared Interpretation
- **High R-squared (e.g., 0.90)** → Strong fit, most variation explained — does NOT mean the independent variable causes the outcome
- **Low R-squared (e.g., 0.35)** → Weaker fit, other factors likely matter — does NOT mean the model is "invalid"
- **No fixed pass/fail threshold** exists for R-squared on the exam

## Data Governance Dimensions Quick Match

| Dimension | Ask Yourself |
|-----------|-------------|
| **Accuracy** | Does the data reflect reality? |
| **Completeness** | Are records missing? |
| **Consistency** | Does data agree across systems? |
| **Timeliness** | Is the data current enough? |
| **Validity** | Does data match expected format/rules? |
| **Data Lineage** | Can you trace the number back to its source? |
| **Access Controls** | Who can view/edit/extract the data? |

## Exam Traps to Avoid

1. **"R-squared proves causation"** → WRONG. R-squared measures fit/explained variation only
2. **"Diagnostic = descriptive"** → WRONG. Descriptive = what happened; Diagnostic = why it happened
3. **"Predictive = prescriptive"** → WRONG. Predictive forecasts; prescriptive recommends action
4. **"Low R-squared means the regression is invalid"** → WRONG. No fixed threshold — just weaker explanatory power
5. **"More independent variables always improve the model"** → WRONG. Adding irrelevant variables doesn't necessarily improve real predictive value

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| R² | R-Squared (Coefficient of Determination) |
| BAR | Business Analysis and Reporting |
| FP&A | Financial Planning and Analysis |
| KPI | Key Performance Indicator |

## Homework: Gleim SU 6.2 MCQ Focus Areas

1. Classify scenarios into descriptive, diagnostic, predictive, or prescriptive analytics
2. Interpret regression equations and R-squared values (cost estimation and variance investigation)
3. Identify data governance/data quality dimensions violated in a scenario
