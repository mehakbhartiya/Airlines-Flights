# PredictedAnalysis

This project is an exploratory data analysis of the **Airlines Flights Data** dataset using **Python** in **Jupyter Notebook**.

## Project Overview

The notebook analyzes airline flight data to understand patterns in:

* airline frequencies
* departure and arrival times
* source and destination cities
* ticket price variation across airlines
* ticket price changes based on time, class, and booking days left
* average ticket price for a specific route and airline

## Dataset

Dataset used: **Airlines Flights Data**
Source: Kaggle

The dataset contains details such as:

* airline
* source city
* destination city
* departure time
* arrival time
* class
* days left before departure
* price

## Questions Answered

1. What are the airlines in the dataset, accompanied by their frequencies?
2. Show graphs representing the Departure Time and Arrival Time.
3. Show graphs representing the Source City and Destination City.
4. Does price vary with airlines?
5. Does ticket price change based on the departure time and arrival time?
6. How does the price change with change in Source and Destination?
7. How is the price affected when tickets are bought just 1 or 2 days before departure?
8. How does the ticket price vary between Economy and Business class?
9. What is the average price of Vistara airline for a flight from Delhi to Hyderabad in Business Class?

## Tools and Libraries Used

* Python
* Jupyter Notebook
* Pandas
* Matplotlib
* Seaborn
* KaggleHub

## Key Insights

* Airline frequencies were identified using value counts.
* Departure and arrival time patterns were visualized using graphs.
* Source and destination city distributions were analyzed.
* Ticket prices were compared across airlines, classes, and routes.
* Last-minute booking trends were explored using `days_left`.
* Business class fares were found to be significantly higher than Economy class fares.

## Conclusion

This project provides a clear exploratory analysis of airline ticket pricing and flight patterns. It helps understand how factors like airline, class, route, timing, and booking period affect ticket prices.
