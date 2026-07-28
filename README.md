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

> last_contact_duration cannot be used as a predicate to decide if the customer will suscribe as the value is obtained only after the call to the customer has been made.

## Models Evaluated
For each model first a basic model is trained, then SHAP is performed to derive the 15 most important features. Sequential Feature Selection is performed to find the best sub-set of features. Hyperparameter tuning is performed to find the best parameter set. Threshold tuning is performed on the best model.<br>
<br>
Since the target is extemely imbalanced scale_pos_weight is used while training the model and the focus was on finding the weighted accuracy.<br>
 weighted_accuracy = (tp * pos_weight + tn * neg_weight) / (tp + fp + tn + fn)

- XGBoost
    - XGBoost importance was performed but the first 15 features from SHAP was selected for SFS, was executed for every possible subset.<br>
    - Best possible sub set: 8 features : <br>['contact_communication_type_unknown', 'last_contact_day_of_month', 'last_contact_month_of_year_aug', 'last_contact_month_of_year_jul', 'last_contact_month_of_year_may', 'last_contact_month_of_year_jan', 'last_contact_month_of_year_nov', 'contact_communication_type_telephone'] <br>
    - Best parameters : <br>
    {'subsample': 1.0, 'scale_pos_weight': np.float64(12.813517513566847), 'n_estimators': 100, 'min_child_weight': 3, 'max_depth': 5, 'learning_rate': 0.05, 'gamma': 0.3, 'colsample_bytree': 1.0} <br>
    - Threshold tuning : 0.9 <br>
- LightGBM
    - First 15 features from SHAP was selected for SFS, was executed for every possible subset.<br>
    - Best possible sub set: 12 feature : <br>['contact_communication_type_unknown', 'last_contact_day_of_month', 'marital_status_married', 'number_of_contacts_performed', 'last_contact_month_of_year_aug', 'last_contact_month_of_year_jul', 'last_contact_month_of_year_jan', 'contact_communication_type_telephone', 'last_contact_month_of_year_may', 'has_housing_loan', 'last_contact_month_of_year_jun', 'last_contact_month_of_year_nov'] <br>
    - Best parameters : <br>
    {'subsample': 1.0, 'scale_pos_weight': np.float64(12.813517513566847), 'n_estimators': 100, 'min_child_weight': 3, 'max_depth': 5, 'learning_rate': 0.05, 'gamma': 0.3, 'colsample_bytree': 1.0}
    - Threshold tuning : 0.9<br>
- CatBoost
    - First 15 features from SHAP was selected for SFS, was executed for only one possible subset as CatBoost is more expensive to train.<br>
    - Best possible sub set: 7 features : <br>
    ['contact_communication_type_unknown', 'last_contact_day_of_month', 'last_contact_month_of_year_aug', 'last_contact_month_of_year_jul', 'last_contact_month_of_year_may', 'last_contact_month_of_year_nov', 'contact_communication_type_telephone'] <br>
    - Best parameters : <br>
    {'scale_pos_weight': np.float64(12.813517513566847), 'learning_rate': 0.1, 'l2_leaf_reg': 3, 'iterations': 300, 'depth': 4, 'border_count': 128}
    - Threshold tuning : 0.9<br>

## Conclusion - 
Comparing the models the most important 7 features are
>{'contact_communication_type_telephone', 'last_contact_month_of_year_jul', 'last_contact_month_of_year_aug', 'last_contact_month_of_year_nov', 'contact_communication_type_unknown', 'last_contact_day_of_month', 'last_contact_month_of_year_may'}
>Increase in values causes increase in chances that the person will suscribe.
>The target is so imbalanced the optimal threshold is 0.9.
