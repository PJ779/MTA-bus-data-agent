# NYC MTA Transit Operations & Delay Analyst Agent

An AI-powered transit analytics assistant built with Python and Google Gemini to analyze NYC bus delays and investigate operational patterns through natural-language queries.

**Status:** In Development

## Overview

This project combines traditional data analytics with generative AI to make NYC MTA bus data easier to explore.

Users can ask questions about bus delays, route performance, travel directions, bus stops, and individual vehicles. Google Gemini interprets the questions and invokes specialized Python functions to retrieve calculated results directly from the dataset.

## Dataset

The project uses the [NYC Transportation Statistics dataset](https://www.kaggle.com/datasets/stoney71/new-york-city-transport-statistics), sourced from MTA SIRI Real-Time and GTFS Schedule data.

Records contain information about bus routes, vehicle locations, stops, expected arrival times, and scheduled arrival times.

### Delay Calculation

\[
\text{Delay Minutes} =
\text{Expected Arrival Time} -
\text{Scheduled Arrival Time}
\]

- Positive: Bus is late.
- Negative: Bus is ahead of schedule.
- Zero: Bus is on schedule.

## Data Preprocessing

The dataset undergoes the following preprocessing steps:

- Remove records with missing arrival timestamps or stop names.
- Convert timestamps into Pandas datetime objects.
- Calculate arrival delays, accounting for midnight transitions.
- Filter extreme delay observations outside -30 to 120 minutes.
- Categorize records into AM Rush, PM Rush, Midday, Night, and Weekend.
- Standardize travel direction values and handle missing directions.

The cleaned dataset, `df_delays`, is used by the analytical tools.

## Analytical Tools

The Gemini agent has access to five specialized Python functions:

| Function | Purpose |
|---|---|
| `get_dataset_summary()` | Summarizes dataset characteristics and delay statistics. |
| `get_most_delayed_routes()` | Identifies routes with the highest average delays. |
| `compare_delays_by_time_and_direction()` | Compares delays across time periods and directions. |
| `check_route_or_stop_history()` | Examines historical route and stop performance. |
| `check_vehicle_delays()` | Investigates individual vehicles and currently delayed buses. |

## AI Agent Architecture

The application uses Google's Gemini API through the `google-genai` SDK.

1. User submits a natural-language question.
2. Gemini determines which analytical tools are needed.
3. Python functions calculate results directly from `df_delays`.
4. Gemini interprets the results and generates a response.

### Model Fallback

The application supports multiple configured Gemini models.

If a model encounters an HTTP 503 server error, the agent retries using exponential backoff and switches to a backup model when necessary.

## Verification & Testing

The notebook includes an initial verification suite to evaluate:

- Agreement between agent responses and direct Pandas calculations.
- Route delay comparisons across rush-hour periods and directions.
- Multi-step analytical tool execution.
- Handling of nonexistent routes to detect unsupported claims.

## Technology Stack

- **Python** – Application logic
- **Pandas** – Data preprocessing and analysis
- **Google Gemini API** – AI reasoning and function calling
- **Google Gen AI SDK** – Gemini integration
- **KaggleHub** – Dataset retrieval
- **Jupyter Notebook** – Development environment

## Setup

Install dependencies:

```bash
pip install pandas kagglehub kagglehub[pandas-datasets] google-genai
```

Configure your Gemini API key:

```bash
export GEMINI_API_KEY="your_api_key"
```

Open `mta.ipynb` in Jupyter Notebook or JupyterLab and execute the cells in order.

## Example Queries

```python
ask_agent("What are the five most delayed routes?")

ask_agent("Compare AM Rush and PM Rush delays.")

ask_agent("Check the delay history and worst stops for route M7.")

ask_agent("Which vehicles have delays of at least 10 minutes?")
```

## Roadmap

- [x] Dataset retrieval and preprocessing
- [x] Arrival delay calculations
- [x] Five analytical Python tools
- [x] Gemini function calling integration
- [x] Model fallback handling
- [x] Initial agent verification tests
- [ ] Expanded analytical validation
- [ ] Route and stop performance visualizations
- [ ] Time-series analysis
- [ ] Interactive user interface
- [ ] Modular Python application structure

## Acknowledgements

Data provided through the [NYC MTA Developer Resources](https://new.mta.info/developers), using MTA SIRI Real-Time and GTFS Schedule data.

Dataset: [NYC Transportation Statistics – Kaggle](https://www.kaggle.com/datasets/stoney71/new-york-city-transport-statistics)
