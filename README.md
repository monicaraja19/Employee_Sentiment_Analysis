# Employee_Sentiment_Analysis

## Project Overview

Employee Sentiment Analysis is a data analytics and machine learning project designed to analyze employee email communications, identify sentiment patterns, calculate monthly employee sentiment scores, and detect potential flight-risk indicators.

The project uses **Llama 3.2:3B through Ollama** for sentiment classification and Python-based data analysis and machine learning techniques to understand employee communication trends.

## Objectives

- Classify employee messages as Positive, Negative, or Neutral.
- Explore employee communication patterns through Exploratory Data Analysis (EDA).
- Calculate monthly sentiment scores for each employee.
- Identify the top 3 and bottom 3 employees based on monthly sentiment scores.
- Detect potential flight-risk indicators using negative email frequency.
- Develop a Linear Regression model to predict monthly employee sentiment scores.

## Technology Stack

| Category                | Tools / Technologies        |
| ----------------------- | --------------------------- |
| Programming Language    | Python                      |
| Data Processing         | Pandas, NumPy               |
| Data Visualization      | Matplotlib, Seaborn, Plotly |
| Machine Learning        | Scikit-learn                |
| LLM                     | Llama 3.2:3B                |
| LLM Runtime             | Ollama                      |
| Application             | Streamlit                   |
| Development Environment | Jupyter Notebook, VS Code   |

## Project Tasks

### Task 1: Sentiment Classification

**Objective:** Classify employee email messages into three sentiment categories:

- Positive
- Negative
- Neutral

**Approach:**

- Used Llama 3.2:3B through Ollama.
- Designed prompts to classify the contextual sentiment of each employee message.
- Generated sentiment labels and corresponding sentiment scores.
- Stored the classification results for further analysis.

**Sentiment Score Mapping:**

| Sentiment | Score |
| --------- | ----: |
| Positive  |    +1 |
| Neutral   |     0 |
| Negative  |    -1 |

### Task 2: Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand the dataset and employee communication patterns.

Key analysis areas:

- Dataset dimensions and data types.
- Missing values and data quality.
- Sentiment distribution.
- Monthly communication trends.
- Employee message frequency.
- Message length and word count analysis.
- Identification of unusual communication patterns.

### Task 3: Monthly Employee Sentiment Score

Calculated monthly sentiment scores for each employee.

**Calculation:**

`Monthly Sentiment Score = Positive Messages - Negative Messages`

Neutral messages contribute zero to the score.

The score is aggregated separately for each employee and calendar month.

### Task 4: Employee Sentiment Ranking

Identified the top 3 and bottom 3 employees for each month based on their monthly sentiment scores.

- Top 3: Employees with the highest monthly sentiment scores.
- Bottom 3: Employees with the lowest monthly sentiment scores.

### Task 5: Employee Flight-Risk Indicator

Developed a rule-based indicator to identify employees who may require further attention.

**Business Rule:**

An employee is flagged when they have received or sent at least 4 negative messages within a rolling 30-day period, based on the employee email records analyzed.

The rolling window is calculated separately for each employee.

**Note:** This is an early-warning indicator based on communication sentiment, not a confirmed prediction of employee resignation.

### Task 6: Predictive Modeling

Developed a Linear Regression model to analyze and predict monthly employee sentiment scores.

**Target Variable:**

- `monthly_sentiment_score`

**Input Features:**

- `message_frequency`
- `total_word_count`
- `average_message_length`
- `average_character_length`
- `maximum_message_length`

**Model Evaluation Metrics:**

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

The Linear Regression model serves as a baseline for understanding how employee communication characteristics relate to monthly sentiment scores.

Model performance is evaluated using regression metrics rather than classification accuracy.

## Results and Insights

The project produces the following outputs:

- Employee-level sentiment classification.
- Overall and monthly sentiment distribution.
- Employee communication trend analysis.
- Monthly employee sentiment scores.
- Monthly top and bottom employee rankings.
- Rolling 30-day negative message risk indicators.
- Linear Regression predictions and evaluation metrics.

## Author

**Monica Raja**

Data Science | Python | SQL | Machine Learning | NLP | Generative AI
