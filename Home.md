# Research Question:
Is there a relation between COVID-19 vaccinations and people admitted to Intensive Critical Care units in Canada? 

# Introduction:

Discovering novel trends, metrics, and analyses in data collected on COVID-19 can set precedents for future interactions between humans and novel viruses. Using datasets from the Center for Systems Science and Engineering (CSSE) at Johns Hopkins University created the opportunity to explore global demographic, timeseries, morbidity, and institutional forms of data. Applying machine learning techniques to these datasets allow us to model various features of interest in a global and local context. The analyses within this report are inferential in nature, given that the Global Pandemic is still ongoing. The datasets used within the analyses are time-sensitive in nature, and can be considered time-series datasets. 

# Data Description:

The “Our World in Data COVID Vaccination data repository”, was chosen because of it s up-to-date vaccination features and it shares the same data source for “total_cases'' and “total_deaths'' that the CSSE at Johns Hopkins University uses. The features of interest from  this dataset that were used to conduct the final analyses were:

**Date:** date of observation
**Total_cases:** daily new confirmed COVID-19 cases 
**Total_deaths:** new confirmed COVID-19 deaths 
**Reproduction_rate:** the average number of new infections by a single infected individual. If the rate is greater than 1, the infection is able to spread in the population. If it is below 1, the number occurring in the population will gradually decrease to zero 
**Icu_patients:** daily number of patients’ admitted to a hospital’s Intensive Care Unit because of COVID-19 
**Hosp_patients:** daily number of people admitted to a hospital’s Intensive Care Unit because of COVID-19 
**total_vaccinations:** total number of vaccinations administered. This is counted as a single dose, meaning that it will increase by 1 each time a person receives a dose. 
**People_vaccinated:** number of people that have taken their first dose of a vaccine 
**People_fully_vaccinated:** number of people that have taken all doses of a vaccine 
**New_vaccinations:** number of first doses approved to be administered 

# Techniques Used:

To investigate if a relationship existed between COVID-19 vaccinations and people admitted to ICU units in Canadian hospitals from COVID-related ailments, a comparison between a linear regression and LASSO linear regression was completed to infer the best features to use in  a future analysis. The predictor features were: people_vaccinated, people_fully_vaccinated, new_vaccinations. The outcome variable was: icu_patients. To confirm the choice of the features for the linear regression  a correlation matrix was used. 

A comparison of the coefficients of the LASSO Regression and the Linear Regression demonstrate that the LASSO regression identifies both people_vaccinated and total_vaccinations features as having the least impact on the outcome feature icu_patients. This comparison gives an indication of the features responsible for changes in the outcome variable. The first graph titled "Model Coefficients" demonstrates the coefficients of the  LASSO regression and the second graph titled "Model Coefficients" demonstrates the coefficients of the Linear Regression.

A computation of the Autocorrelation also known as the Lag was important for the time series features in this analysis. The autocorrelation determines the mean similarity between a predicted time series output and a shifted version of the predicted output,  as a function to account for delay between the two. The output of the predicted variable icu_patients was used as input for an autocorrelation function curve demonstrated in the notebook.  The x axis displays the number of lags and the y-axis displays the autocorrelation at the number of lags. By default, the plot starts at lag = 0 and the autocorrelation will always be 1 at lag = 0. The autocorrelation curves are demonstrating the lag from the 0 - 41. The notebook also computes the autocorrelation curves with seasonality removed. 

# Discussion:

Applying Linear Regression techniques to COVID-19 data can increase the potential of running into the problem of Multicollinearity. Much of the features collected in the COVID-19 datasets in this report are related in some way. Given the nature of the data being collected, it is fairly difficult to assume that each data point is independent of each other. Each data point is being collected in the same domain, and new factors for causation are being put forward by leading experts every day. The analysis focused on the effect of the vaccinations on ICU levels in Canada, and there was a linear relationship. However, it can be easily noted that vaccinations and ICU visits are not completely independent of each other. This is not producing any novel knowledge, although I think the analysis can serve as a reminder that the data scientists making predictions at the moment only have a partial outlook on the problem. The datasets are time series in nature, resulting in a limited amount of data to be used from the beginning of the analysis. 





