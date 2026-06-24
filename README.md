Flight Price Prediction

A machine learning project that predicts Indian domestic flight ticket prices based on flight details such as airline, route, departure time, number of stops, and journey date.


Dataset

The dataset (Data_Train.xlsx) contains ~10,000 flight records with the following features:


Airline, Source, Destination, Route
Date of Journey, Departure Time, Arrival Time, Duration
Total Stops, Additional Info
Price (target variable, in INR)



Project Workflow

1. Data Cleaning
Checked for and removed missing values (one null row in Total_Stops)
Identified and dropped duplicate records
Verified data types across all columns


2. Feature Engineering
Parsed Date_of_Journey into Journey_day, Journey_month, and Journey_year
Extracted hour and minute from Dep_Time and Arrival_Time
Parsed the Duration column (handling edge cases with missing hours or minutes) into Duration_hour and Duration_minutes
Created duration_total_mins as a combined duration metric


3. Exploratory Data Analysis
Categorised departure times into shifts (Early Morning, Morning, Noon, Evening, Night, Late Night)
Visualised flight distribution by departure shift using bar charts (Matplotlib, Seaborn, Plotly)
Analysed the relationship between flight duration and price via scatter plot and linear fit


4. Data Preprocessing
One-hot encoding applied to Source
Target-guided encoding applied to Airline and Destination (mapped to their mean price rank)
Label encoding applied to Total_Stops (non-stop = 0, 1 stop = 1, etc.)
Dropped low-value or redundant columns: Additional_Info, Route, Journey_year, Source (original), duration_total_mins


5. Outlier Detection & Treatment
Used IQR method to identify price outliers
Replaced values above ₹35,000 with the median price


6. Feature Selection
Trained a RandomForestRegressor on the full feature set
Ranked features by importance to understand which variables drive price predictions most


7. Model Training & Evaluation
Split data: 75% train / 25% test

Models tested:
RandomForestRegressor
DecisionTreeRegressor

Evaluation metrics: R² Score, MAE, MAPE
Final model saved using pickle


Libraries Used
pandas, numpy — data manipulation
matplotlib, seaborn, plotly — visualisation
scikit-learn — machine learning
pickle — model serialisation
