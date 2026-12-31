# Hamza Akel

Java full-stack developer working with Spring Boot, Angular, React and PostgreSQL. I'm based in Belgium and work in French and English.

I'm exploring AI and data engineering through reproducible experiments in Python and SQL.

## Selected work

### [BikeFlow SQL](https://github.com/HamzaAkel/bikeflow-sql)

Can daily totals match when hourly records are missing?

All **731 daily totals** matched the source, yet the hourly data had **165 gaps**. Replaying all 17,379 records added zero duplicate rides. The forecast below uses timestamps to find the same hour last week because counting back 168 rows can land on the wrong hour.

[Trace missing hours in SQL](https://github.com/HamzaAkel/bikeflow-sql/blob/main/trace.sql) · [Inspect the pipeline tests](https://github.com/HamzaAkel/bikeflow-sql/blob/main/test_pipeline.py)

### [Day-ahead demand](https://github.com/HamzaAkel/demand-backtest)

A ridge regression model reduced mean absolute error by **20.5%** across 2,168 held-out hours compared with using last week's demand. It also overpredicted more often. At 17:00 on October 30, the model predicted 809 rentals and the dataset recorded 124.

[![October 30 demand forecast compared with actual rentals and the previous week](https://raw.githubusercontent.com/HamzaAkel/demand-backtest/main/failure.svg)](https://github.com/HamzaAkel/demand-backtest)

[Compare forecast errors](https://github.com/HamzaAkel/demand-backtest#holdout-results) · [Inspect the model](https://github.com/HamzaAkel/demand-backtest/blob/main/forecast.py)

### [Retrieval Lab](https://github.com/HamzaAkel/retrieval-lab)

Can search rankings improve while more queries miss every relevant result?

On 300 SciFact queries, giving titles more weight improved mean reciprocal rank, but the number of searches with no relevant hit in the top ten rose from 46 to 48. This project uses SQLite FTS5 and Python.

[Explore the results](https://github.com/HamzaAkel/retrieval-lab#findings) · [Inspect the rankings](https://github.com/HamzaAkel/retrieval-lab/blob/main/results/queries.csv)

---

Code and tests for these three projects were developed with Codex.

[Connect on LinkedIn](https://www.linkedin.com/in/akelhamza/)
