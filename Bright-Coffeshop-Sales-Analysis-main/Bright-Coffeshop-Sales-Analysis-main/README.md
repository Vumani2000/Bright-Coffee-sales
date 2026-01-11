# Coffe shop analysis

## Table of Contents
- [Project overview](#project-overview)
- [Data sources](#data-sources)
- [Tools](#tools)
- [Data Cleaning and Preparation](#data-cleaning-and-preparation)
- [Exploratory data analysis](#exploratory-data-analysis )
- [Data Analysis](#data-analysis)
- [Result or findings](#result-or-findings)
- [Recommendations](#recommendations)
- [Limitations](#limitations)
- [References](#references)
  

### Project overview


This data analysis project provide insights about a Bright coffeshop to grow company's revenue and improve product perfomance, we seek to identify the trends and make data driven recommendations.


<img width="951" height="490" alt="Screenshot 2025-11-10 152245" src="https://github.com/user-attachments/assets/94f01fbc-6684-49c8-a0d9-6d22ff67d9bb" />



### Data sources

Coffeshop Data: The primary dataset used for this analysis is "bright coffe shop sales2.csv" file containing detailed information about sales made by the company.

### Tools

- Excel - Data Cleaning - Creating a Report
- SQL Snowflake - Data analysis

 ### Data Cleaning and Preparation

  In the  initial data preparation phase, we perfomed the following tasks:

  1. Data loading and inspection
  2. Handling missing values
  3. Data cleaning and formatting


### Exploratory data analysis 

- Which day in the seven days of the week perfoms best
- Which month between the data months perfoms well 
- Which products generate the most revenue
- What is the monthly trend on sales
- What is the day to day percentage growth
- On what hours of the day are sales at peak
- Which store perfoms the best in which location

  ### Data Analysis
```SELECT * FROM COFFE;


---CHECKING DIFFERENT STORE LOCATIONS
SELECT DISTINCT STORE_LOCATION FROM COFFE;

--CHCKING DUPLICATES
SELECT COUNT (DISTINCT(*)) AS ROWS_WITHOUT_DUPLICATES FROM COFFE;

--NUMBER OF TRANSACTIONS MADE 
SELECT COUNT(DISTINCT TRANSACTION_ID) FROM COFFE;

--NUMBER OF PRODUCT CATEGORIES
SELECT DISTINCT PRODUCT_CATEGORY FROM COFFE;

---NUMBER O DAYS FOR THE DATA RECORDING
SELECT COUNT(DISTINCT TRANSACTION_DATE) FROM COFFE;

--FINAL DATE OF DATA RECORDING
SELECT MAX(TRANSACTION_DATE) FROM COFFE;

----FIRST DATE OF DATA RECORDING
SELECT MIN(TRANSACTION_DATE) FROM COFFE;

---SHOP OPENING TIME 
SELECT MIN(TRANSACTION_TIME) FROM  COFFE;

--SHOP CLOSING TIME 
SELECT MAX(TRANSACTION_TIME) FROM COFFE;


--SALES BY PRODUCT CATEGORY
SELECT PRODUCT_CATEGORY, COUNT(total_amount) AS NUMBER_OF_TRANSACTIONS
FROM COFFE
GROUP BY PRODUCT_CATEGORY
ORDER BY COUNT(*) DESC
LIMIT 5;

--SALES BY STORE LOCATION
SELECT STORE_LOCATION,SUM(STORE_ID),COUNT(*) AS TRANSACTIONS_MADE_IN_DIFFERENT_STORE_LOCATION 
FROM COFFE
GROUP BY 1
ORDER BY COUNT(*) DESC 
LIMIT 5;

--TEMP TABLE FOR MONTH GROUPING
CREATE OR REPLACE TEMPORARY TABLE MONTHS AS(
SELECT TRANSACTION_ID,TRANSACTION_TIME,TRANSACTION_DATE,TOTAL_AMOUNT,
CASE
WHEN TRANSACTION_DATE BETWEEN '2023/01/01' AND '2023/01/31' THEN 'January'
WHEN TRANSACTION_DATE BETWEEN '2023/02/01' AND '2023/02/31' THEN 'February'
WHEN TRANSACTION_DATE BETWEEN '2023/03/01' AND '2023/03/31' THEN 'March'
WHEN TRANSACTION_DATE BETWEEN '2023/04/01' AND '2023/04/31' THEN 'April'
WHEN TRANSACTION_DATE BETWEEN '2023/05/01' AND '2023/05/31' THEN 'May'
WHEN TRANSACTION_DATE BETWEEN '2023/06/01' AND '2023/06/31' THEN 'June'
ELSE 'After June'
END AS MONTH_GROUPS
FROM COFFE
);

--=SALES BY MONTHS
SELECT * FROM MONTHS;
SELECT MONTH_GROUPS, COUNT(*) AS TRANSACTIONS_BY_MONTHS FROM MONTHS
GROUP BY 1
ORDER BY COUNT(*) DESC
LIMIT 7;

----TEMP TABLE FOR DIFFERENT TIME INTERVALS
CREATE OR REPLACE TEMPORARY TABLE TIMES AS (
SELECT TRANSACTION_TIME,TRANSACTION_DATE,TOTAL_AMOUNT,TRANSACTION_ID,
CASE
WHEN TRANSACTION_TIME BETWEEN '09:01:00' AND '12:00:00' THEN 'KICK WORK SLUMP'
WHEN TRANSACTION_TIME BETWEEN '12:01:00' AND '15:00:00' THEN 'MIDDAY RUSH'
WHEN TRANSACTION_TIME BETWEEN '15:00:00' AND '18:00:00' THEN 'EARLY TIMES'
WHEN TRANSACTION_TIME BETWEEN '06:00:00' AND '09:00:00' THEN 'AFTER WORK BUZZ'
WHEN TRANSACTION_TIME BETWEEN '18:01:00' AND '21:00:00' THEN ' 6 TO 9 BREW '
ELSE 'CASUAL HOURS' 
END AS TIME_GROUP
FROM COFFE
);


----SALES BY DIFFRENT TIME INTERVALS
SELECT TIME_GROUP,COUNT(*) AS REVENUE_BY_TIME_INTERVALS FROM TIMES
GROUP BY 1
ORDER BY COUNT(*) DESC
LIMIT 7;




-----DAY TO DAY PERCENTAGE
  WITH daily_sales AS (
  SELECT 
    Transaction_date,
    SUM(Total_amount) AS daily_total_amount,
    LAG(SUM(Total_amount)) OVER (ORDER BY Transaction_date) AS previous_day_amount
  FROM 
    COFFE
  GROUP BY 
    Transaction_date
)
SELECT 
  Transaction_date,
  daily_total_amount,
  previous_day_amount,
  CASE 
    WHEN previous_day_amount IS NULL THEN NULL
    ELSE ((daily_total_amount - previous_day_amount) / previous_day_amount) * 100
  END AS day_to_day_growth_percentage
FROM 
  daily_sales
ORDER BY 
  PREVIOUS_DAY_AMOUNT ASC
  ;
```
  

### Results or findings
The results are summarised as follows :
- Monday was the day of the week that perfomed well in terms of sales  scoring 14.46% although the was no huge difference between Monday and other 6 days
- June the final month of the data recording perfomed higher than other months with 23.71% having February the lowest month in sales with 10.97%
- Coffe was the product category that generated the most revenue followed by the tea category
- Although the sales started very low in January but the was a consinstent increase of sales from January to June
- The day to day percentage growth was no consistent but March had the highest da over day growth percentage
- KICK work slump a time interval from 09:01 to 12 : 00 has the highest sales during the day
- Hell's kitchen located stores generated the most revenue than Astoria and Lower Manhattan

### Recommendations
Based on the analysis,we recommend the following actions :
- Ensure variety to the shop Menu
- Have a good marketing strategy that will also help the products that contribute less revenue to the company
- Focus on expanding  and promoting the category Coffe and tea as they are the Top 2 categories in terms of revenue

### Limitations
I had to use sql sytntax```SELECT COUNT (DISTINCT(*)) AS ROWS_WITHOUT_DUPLICATES FROM COFFE;```TO CHECK FOR DULICATES I know that if the mentioned syntax gives the same results as the total number of rows then there are no duplicates

### References
- google for formulas



  


 
  

    

  





