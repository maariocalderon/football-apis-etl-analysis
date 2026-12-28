# Football APIs & ETL Analysis

Football data extraction, transformation and analysis using Python and sports APIs.

## About the Project

This project was developed as part of Module 2, "Data Sources and ETL Techniques in Sport", of my Master's Degree in Artificial Intelligence Applied to Sport.

The objective is to explore how football APIs work, compare their technical characteristics and use real data to perform statistical analysis and create visualizations.

The project combines API documentation, Python programming, data extraction, transformation and football performance analysis.

## Project Objectives

- Understand the structure and operation of football data APIs.
- Compare authentication methods, endpoints, parameters and JSON responses.
- Evaluate data availability, coverage and access limitations.
- Extract and transform football data using Python.
- Analyze team performance across different competitions.
- Apply API-based analysis to a practical football case study.
- Communicate findings through statistical visualizations and technical documentation.

## APIs Used

### Sportmonks Football API 3.0

Sportmonks was studied as a football data provider offering structured information through authenticated API requests.

The project explores:

- API authentication and access requirements.
- Endpoint structure and request parameters.
- JSON response formats.
- Available football data and statistics.
- Data coverage and subscription limitations.
- Potential applications in football analytics.

### TheSportsDB API V1

TheSportsDB was analyzed as an alternative source of sports data.

The project examines:

- API endpoints and request structure.
- Competition and team information.
- League standings.
- Available statistics and data coverage.
- Practical extraction and transformation using Python.
- Limitations identified during data retrieval.

### API-Football V3

API-Football was used to complement the comparative study through a practical analysis of Juventud Torremolinos CF.

The case study focuses on historical team performance, league results and the club's progression across multiple seasons.

## Practical Analyses

### 1. English Premier League & Scottish Premiership

The first notebook explores football data extraction and analysis using Sportmonks and TheSportsDB.

The analysis includes:

- API requests and JSON processing.
- League standings and team statistics.
- Home and away performance.
- Data cleaning and transformation.
- Statistical comparisons.
- Football data visualizations.
- Evaluation of API coverage and limitations.

**[View notebook](notebooks/actividad_colaborativa_M2.ipynb)**

### 2. Juventud Torremolinos CF | Historical Performance Analysis

The second notebook applies API-Football V3 to analyze the historical performance of Juventud Torremolinos CF.

The study covers three seasons:

- 2022/23
- 2023/24
- 2024/25

Particular attention is given to the club's sporting progression and its consecutive promotions.

The analysis explores:

- Historical match results.
- League standings and points accumulation.
- Goals scored and conceded.
- Home and away performance.
- Comparisons with other teams.
- Performance trends across seasons.
- Available player and match information.
- Statistical visualizations.

The objective is to understand the club's development through quantitative evidence and identify relevant performance patterns.

**[View notebook](notebooks/caso_practico_torremolinos.ipynb)**

## Technical Report

The complete collaborative assignment includes:

- Technical documentation of Sportmonks and TheSportsDB.
- Comparison of API characteristics and limitations.
- Authentication and endpoint examples.
- JSON response structures.
- Python implementation examples.
- Practical football data analyses.
- Statistical visualizations.
- Discussion of potential applications in football organizations.

**[View technical report](docs/Actividad%20colaborativa%20M2%202.pdf)**

## Technologies & Tools

- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- Requests
- JSON
- python-dotenv
- REST APIs
- GitHub

The complete list of Python dependencies is available in `requirements.txt`.

## Repository Structure

```text
football-apis-etl-analysis/
|
|-- README.md
|-- requirements.txt
|-- .gitignore
|
|-- notebooks/
|   |-- actividad_colaborativa_M2.ipynb
|   |-- caso_practico_torremolinos.ipynb
|
|-- docs/
    |-- Actividad colaborativa M2 2.pdf
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/maariocalderon/football-apis-etl-analysis.git
cd football-apis-etl-analysis
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Configure API credentials

Some API requests require personal authentication credentials.

Create a `.env` file in the project directory and configure the corresponding environment variables:

```env
SPORTMONKS_API_TOKEN=your_sportmonks_token
API_FOOTBALL_KEY=your_api_football_key
```

Replace the example values with your own credentials.

The `.env` file is excluded from version control through `.gitignore`.

Never upload personal API tokens or authentication credentials to a public repository.

### 4. Open the notebooks

Open the notebooks using Jupyter Notebook or Visual Studio Code.

Run the cells in their original order.

Some analyses require an active internet connection and valid API credentials.

## Data Availability & Limitations

The project relies on external football data providers.

Data availability may vary depending on:

- API subscription plans.
- Competition and season coverage.
- Endpoint availability.
- Request s to API responses.

Some analyses may not be fully reproducible without access to the same API services and subscription conditions used during development.

The repository does not include private API credentials.

## Applications in Football

The techniques explored in this project can support different areas of football analysis:

- Performance analysis
- Opponent analysis
- Scouting and recruitment
- Historical performance evaluation
- Competition analysis
- Data engineering and automated reporting

The project demonstrates how external data sources can be integrated into analytical workflows using Python.

## Project Context

This repository contains an academic collaborative project developed for educational purposes.

The analyses and conclusions reflect the available data and the conditions under which the project was originally developed.

The project is not affiliated with the football clubs or API providers mentioned.

## Author

Mario Calderón

Industrial Engineer | Data Analytics | Artificial Intelligence Applied to Sport
