# Term Deposit Marketing Prediction.

## Problem Statement
1] Predict whether a customer will subscribe to a term deposit following a direct marketing phone campaign.<br>
    -> Achieve an average accuracy of 81% or higher.<br>
2] Identify the customer segments with the highest probability of purchasing the product and determine the key factors influencing subscription decisions.

## Dataset
Y (has_subscribed_term_deposit) = target attribute (Y) with values indicating yes (subscribed) and no (did not subscribe).<br>
1] age (age) = age of customer<br>
2] job (type_of_job) = type of job of customer<br>
3] marital(marital_status) = marital status of customer<br>
4] education (education_level) = level of education of customer<br>
5] default (has_credit) = if customer has credit in default<br>
6] balance (balance) = average yearly balance, in euros<br>
7] housing (has_housing_loan) = if customer has a housing loan<br>
8] loan (has_personal_loan) = if customer has personal loan<br>
9] contact (contact_communication_type) = contact communication type with 10]day (last_contact_day_of_month) = last contact day of the month with the customer<br>
11] month (last_contact_month_of_year) = last contact month of year with the customer<br>
12] duration (last_contact_duration) = last contact duration, in seconds with the customer<br>
13] campaign (number_of_contacts_performed) = number of contacts performed during this campaign and for this client with the customer<br>

The data comes from direct marketing efforts of a European banking institution.<br>
1] age (age) : is numeric data, between 19 to 95 years.<br>
2] type_of_job (job): is categorical data, 
    - admin (4483 records), 
    - blue-collar (9383 records), 
    - entrepreneur (1405 records), 
    - housemaid (1087 records), 
    - management (8166 records), 
    - retired (1437 records), 
    - self-employed (1414 records), 
    - services (3910 records), 
    - student (524 records), 
    - technician (6852 records), 
    - unemployed (1104 records),
    - unknown (235 records)<br>
marital_status (marital): is categorical data, 
    - divorced (4725 records), 
    - married (24386 records), 
    - single (10889 records)<br>
education_level (education): is categorical data, 
    - primary (6270 records), 
    - secondary (20993 records), 
    - tertiary (11206 records), 
    - unknown (1531 records)<br>
has_credit (default): is binary data, 
    - no - has no credit (39191 records), 
    - yes - has credit (809 records)<br>
balance (balance): is numerical data, minimum balance (-8019 euros), maximum balance (102127 euros)<br>
has_housing_loan (housing): is binary data, 
    - no - does not have a housing loan (15969 records), 
    - yes - has a housing loan (24031 records)<br>
has_personal_loan (loan): is binary data, 
    - no - has no personal loan (33070 records), 
    - yes - has a personal loan (6930 records)<br>
contact_communication_type (contact): is categorical data, 
    - cellular (24914 records), 
    - telephone (2321 records), 
    - unknown (12765 records)<br>
last_contact_day_of_month (day): is numerical data, values range from 1 to 31<br>
last_contact_month_of_year (month): is categorical data, 
    - apr (2718 records), 
    - aug (5215 records), 
    - dec (13 records), 
    - feb (2296 records), 
    - jan (1176 records), 
    - jul (6380 records), 
    - jun (4734 records), 
    - mar (258 records), 
    - may (13532 records), 
    - nov (3598 records), 
    - oct (80 records)<br>
last_contact_duration (duration): is numerical data, 
    - minimum last contact duration (0 seconds), 
    - maximum last contact duration (4918 seconds)<br>
number_of_contacts_performed (campaign): is numerical data, 
    - minimum number of contacts performed (1 contact), 
    - maximum number of contacts performed (63 contacts)<br>

> Supervised Learning - as we already know the correct answer (subscribed \ did not subscribe).
We have attributes to help predict target (subscribed \ did not subscribe).
> It is Binary Classification as there are exactly two possible outcomes - subscribed or did not subscribe.

## Exploratory Data Analysis
- Dataset contains 40000 records.
- List 13 attributes about customers.
- Check for missing values in the dataset - no null values found.
- Check for duplicates in the dataset -  no duplicate records found.
- Traget is very imbalanced.
- Customers are mostly of the age group of 30 - 70 years.
- More than 60% customers were married.
- More than 50% customers had secondary education.
- More than 95% customers had no credit.
- Most customers had 0 - 5000 balance.
- More than 60% customers had housing loan.
- More than 80% customers had personal loan.
- For more than 60% customers contact was made by cellular.
- Most customers were contact around the middle of the year.

## Models Evaluated