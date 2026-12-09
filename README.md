# ENGETO course projects

This repository collects the projects I worked on in two ENGETO courses between 2024 and
2025. The first three come from the Online Python Academy, where the course builds up
from basic syntax to working with files and web data. The other three come from the Data
Academy, which focuses on SQL, data analysis and reporting.

Each project has its own folder with a README that explains what it does and how to run it.

## Python

- [01_python-basics](01_python-basics/): a few lines from the first lessons, trying out
  how lists are created and how items are added to them.
- [02_text-analyzer](02_text-analyzer/): a console app. After logging in, the user picks
  one of three sample texts and gets statistics about the words in it, including a small
  histogram of word lengths.
- [03_bulls-and-cows](03_bulls-and-cows/): the Bulls and Cows number guessing game. The
  program checks every guess, gives hints and measures how long the game took.
- [04_election-scraper](04_election-scraper/): a web scraper for the 2017 Czech
  parliamentary election results. You give it the address of one district on volby.cz
  and it saves the results of every municipality in the district to a CSV file. Built
  with requests and BeautifulSoup.

## Data analysis

- [05_sql-project](05_sql-project/): an analysis of wages, food prices and GDP in the
  Czech Republic between 2006 and 2018 in PostgreSQL. Two helper tables are built from
  the course database and five research questions are then answered with SQL queries.
- [06_power-bi-project](06_power-bi-project/): a Power BI report on space mission budgets
  of different countries between 2000 and 2023 compared with their GDP per capita.

## Running the projects

The Python projects need Python 3. Only the election scraper needs extra libraries,
listed in its `requirements.txt`. The SQL scripts were written for PostgreSQL and the
report needs Power BI Desktop.
