# Currency-Exchange-Rate-Project
Automated Currency Exchange Rate Data Analysis

My project is called Automated Currency Exchange Rate Data Acquisition, Preprocessing and Storage Using Python and SQLite.

The main purpose of this project is to collect updated currency exchange rates from an online API, process the data using Python and Pandas, and store it in an SQLite database.

I used Google Colab to develop the project and GitHub Actions to schedule automatic updates.
**Project Objectives:**
My project has five main objectives.

First, to collect currency exchange rates through a JSON API.

Second, to clean and transform the collected data.

Third, to store the processed data in an SQLite database.

Fourth, to test the system to make sure it works correctly.

Finally, to visualise currency exchange rates using Python.

I selected the euro as the base currency and focused on five currencies: USD, GBP, INR, CAD and AUD.


**System Architecture:**
ExchangeRate-API (JSON)

Python and Pandas

SQLite Database

Charts and Currency Converter
My system starts by connecting to ExchangeRate-API using an API key.

The API returns data in JSON format. Python extracts the exchange rates, and Pandas converts them into a structured DataFrame.

The processed records are stored in SQLite, where they can be retrieved using SQL queries.

Finally, the results are displayed through charts and a currency converter.

**Data Acquisition:**
For data acquisition, I used a REST API called ExchangeRate-API.

My Python code uses the Requests library to connect to the API and retrieve currency exchange rates.

The API returned 166 currency entries, and I selected five currencies for further processing.

Whenever I rerun my collection code, it requests the latest available exchange rates.
**SQLite Database:**
I selected SQLite because it is lightweight, easy to integrate with Python and does not require a separate database server.

I created a table called exchange_rates.

The table contains five columns: Date, Base Currency, Target Currency, Exchange Rate and Collected At.

I inserted five currency records using Python and SQL.

After storing the records, I used a SELECT query to retrieve the data and verify that the database was working correctly.

Unit Testing and Integration Testing:
Testing is an important part of my project because it helps verify that the system is working correctly.

I created four unit tests to check duplicate removal, missing-value handling, inverse-rate calculation and invalid exchange rates.

All four unit tests passed successfully.

I also performed a database integration test to check whether my Python retrieval function could access a stored exchange rate from SQLite.

This test passed and returned a EUR-to-USD exchange rate of 1.0959.
