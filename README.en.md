# Advanced AI-Driven Data Science & Decision Intelligence · Notebooks

[ภาษาไทย](README.md)

Notebooks for the training course **Advanced AI-Driven Data Science & Decision Intelligence**,
an 18-hour (3-day) hands-on course supported by the Big Data Institute (Public Organization), Thailand,
prepared by faculty of the Department of Computer Science, Faculty of Science, Srinakharinwirot University.

📖 **Course website** (each module's pages and cell-by-cell solutions with outputs): https://vru-ai-swu.github.io/bdi-students/en/

## Getting started

**You need** a Google account (a free one works) and a browser. Nothing to install.

1. **Open a lab:** click ![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg) in the tables below; the notebook opens in Google Colab.
2. **Save your own copy:** **File → Save a copy in Drive** before you start, or your work is lost when you close the tab.
3. **Run from top to bottom:** `Shift + Enter` cell by cell (the first cell installs the package versions the course uses), or **Runtime → Run all**.
4. **Do the hands-on parts**, then run the 🔎 cells to check your answers.

## Symbols in the notebooks

| Symbol | Meaning |
|---|---|
| ✏️ **TODO** | write code in place of `___` or `...` |
| 🤖 **Gemini** | a task where Gemini writes code or a report for you; the prompt is given, with a list of mistakes Gemini often makes |
| 🔎 **Check** | a cell that checks your result or Gemini's and says what is wrong if it fails |
| 🤔 **Think first** | a question to think about and answer briefly before you look at the solution |

## Try first, then look at the solution

Every lab comes in two versions: **✏️ Starter** and **✅ Solution**. Always open the starter first. If you are really stuck,
open the lab's page on the course website, where each answer is folded so you can open only the one you need.

## Using Gemini in Colab

- **Gemini panel:** click ✦ at the bottom of Colab and type the prompt the lab gives. Gemini writes code into a cell; click **Accept and run**, or edit it first.
- **Gemini in code** (`from google.colab import ai`): uses the Google account you are signed in with; no API key needed.
- **Gemini's answers change every time.** Yours may differ from the solution; what must pass is the 🔎 cell, not the exact text.
- **Do not trust Gemini straight away:** check its numbers and conclusions every time. That is the core skill of this course.
- **Never put real organisational or personal data into Gemini.** Use only the course data.

## Labs

### Module 1: Advanced Data Science with Generative AI

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1: Frame the question, then explore the data with Gemini | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab1-framing-eda.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab1-framing-eda.en.ipynb) |
| Lab 2: Four "unusual" groups: how many are real? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab2-validation.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab2-validation.en.ipynb) |
| Lab 3: A PM2.5 forecast that is too good to be true (data leakage) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab3-features-leakage.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab3-features-leakage.en.ipynb) |
| Lab 4: Check a report Gemini wrote (Exercise) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab4-verify-ai.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab4-verify-ai.en.ipynb) |

### Module 2: Advanced AI Predictive Modeling

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1: Ensembles against a baseline, and tuning without touching the test set | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab1-ensembles-tuning.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab1-ensembles-tuning.en.ipynb) |
| Lab 2: A 79% accuracy that means nothing (imbalanced data) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab2-evaluation-imbalance.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab2-evaluation-imbalance.en.ipynb) |
| Lab 3: Probabilities you can trust, and a threshold from costs (Exercise) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab3-calibration-cost.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab3-calibration-cost.en.ipynb) |
| Lab 4: Explaining the model, not the world (explainable AI) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab4-explain.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab4-explain.en.ipynb) |

### Workshop: Human + AI Predictive Modeling Challenge

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Workshop 1 · 1: The AI round (Gemini builds a model alone in a bare notebook) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w1-human-ai-modeling/w1-lab1-ai-round.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w1-human-ai-modeling/w1-lab1-ai-round.en.ipynb) |
| Workshop 1 · 2: The shared scorer and the data scientist round (reference answers use dataset B) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w1-human-ai-modeling/w1-lab2-challenge.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w1-human-ai-modeling/w1-lab2-challenge.en.ipynb) |

### Module 3: AI-Enhanced Forecasting

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1: Forecasting workload against baselines, with time-ordered CV | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab1-baselines-cv.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab1-baselines-cv.en.ipynb) |
| Lab 2: One ML model for 20 stores, and features you can really know in advance | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab2-ml-exogenous.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab2-ml-exogenous.en.ipynb) |
| Lab 3: Prediction intervals you can trust, with coverage checked by CV | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab3-uncertainty.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab3-uncertainty.en.ipynb) |
| Lab 4: Let Gemini forecast and explain, then check it against the data | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab4-ai-interpretation.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab4-ai-interpretation.en.ipynb) |

### Module 4: Causal Thinking & What-if Analysis

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1: Do SMS reminders really make patients miss more? (Confounding) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab1-confounding.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab1-confounding.en.ipynb) |
| Lab 2: Draw a causal diagram, then choose what to adjust for | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab2-causal-diagrams.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab2-causal-diagrams.en.ipynb) |
| Lab 3: How much do promotions add, and next quarter's plan (Scenario analysis) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab3-promo-scenario.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab3-promo-scenario.en.ipynb) |
| Lab 4: Simulating an SMS policy before deciding (Exercise) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab4-simulation.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab4-simulation.en.ipynb) |

### Workshop: AI Forecasting & Scenario Challenge

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Workshop 2 · 1: The AI round (Gemini forecasts and compares the plans alone, in a bare notebook) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab1-ai-round.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab1-ai-round.en.ipynb) |
| Workshop 2 · 2: Forecast the hidden quarter with an 80% range (reference answers use dataset D) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab2-forecast.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab2-forecast.en.ipynb) |
| Workshop 2 · 3: Compare two plans with scenarios, assumptions and ranges (reference answers use dataset D) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab3-scenario.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab3-scenario.en.ipynb) |

### Module 5: AI-Powered Prescriptive Analytics

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1: How many extra appointments to book? (From prediction to decision) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab1-overbooking.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab1-overbooking.en.ipynb) |
| Lab 2: Assigning officers to desks (Optimization: objective and constraints) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab2-staff-allocation.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab2-staff-allocation.en.ipynb) |
| Lab 3: If we had more stock, how much more profit? (Sensitivity analysis) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab3-sensitivity.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab3-sensitivity.en.ipynb) |
| Lab 4: Next month's officer plan (Exercise) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab4-decision-exercise.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab4-decision-exercise.en.ipynb) |

### Module 6: Explainable & Responsible AI Decisions

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1: Why is this request at risk of being late? (SHAP for one case) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab1-shap.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab1-shap.en.ipynb) |
| Lab 2: Who gets a reminder call? (Fairness and decision risk) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab2-fairness.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab2-fairness.en.ipynb) |
| Lab 3: Which cases go to a person? (Human-in-the-loop) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab3-human-review.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab3-human-review.en.ipynb) |
| Lab 4: Telling the story from the evidence (recommendations that stay within it) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab4-evidence-story.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab4-evidence-story.en.ipynb) |

### Capstone: AI Decision Intelligence Challenge

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Capstone worked example: which firms get a reminder letter, and which to audit (all 5 steps) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/capstone/cap-lab1-worked-example.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/capstone/cap-lab1-worked-example.en.ipynb) |
| Your group's Capstone: the 5-step template (reference answers use dataset A) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/capstone/cap-lab2-team-template.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/capstone/cap-lab2-team-template.en.ipynb) |

## Data

The notebooks load their data from the [`data/`](data/) folder by URL; there is nothing to download.
Datasets A–D are **simulated** for teaching and do not come from any real organisation. Dataset E (PM2.5, Chiang Mai) comes from Open-Meteo; see [`data/README.md`](data/README.md) for details and credits.

## Troubleshooting

| Problem | Try |
|---|---|
| `NameError` for a variable | an earlier cell has not run: **Runtime → Run before** |
| strange results after many edits | **Runtime → Restart session and run all** |
| Colab disconnected | click **Connect** and run again from the top (your Drive copy is safe) |
| Gemini is slow or unavailable for a while | wait and try again; labs that call Gemini in code include a recorded report so you can carry on |
| a 🔎 cell fails | read its message, fix your cell or Gemini's, and run it again |

## License

Notebook text: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) · code: MIT · dataset E: Open-Meteo, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
