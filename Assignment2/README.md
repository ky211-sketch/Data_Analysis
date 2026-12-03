# Exploratory Data Analysis on Hotel Bookings

## Project Overview:
 
This project is an Exploratory Data Analysis on Hotel Bookings Dataset, to apply learned knowlegde about exploring, cleaning and visualizing data.  
 

## About the Dataset:   
The dataset "hotel_bookings.csv" downloaded from kaggle.  
In this assignment you'll apply everything from this module to a **large, genuinely messy** real-world dataset: **119,390 hotel bookings with 32 columns**.
It has 4 columns with missing data (one is ~94% empty!), ~32,000 duplicate rows, dates stored as text, and some physically impossible values.     

Key columns:

- hotel :Resort Hotel or City Hotel
- is_canceled	1 = booking was cancelled, 0 = not
- lead_time: Days between booking and arrival
- arrival_date_month:	Month of arrival (text, e.g. "July")
- adults / children / babies:	Number of guests of each type
- meal, country, market_segment, customer_type :Categorical descriptors
- adr: Average Daily Rate (price per night)  
- agent / company: IDs of the booking agent / company (lots of missing)  
- reservation_status_date: Date of the last status change (text)  


## Libraries used: 
Main libraries:  
pandas  
numpy  
matplotlib  
sklearn   
seaborn
Check : requirements.txt file  

## EDA Workflow:  

1. Exploring / diagnosing the data  
2. Cleaning — missing values, duplicates, wrong data types, invalid values:    
-  Fill missing values in 'children' column  with `0`  
-  Fill missing  of `country' column with 'Unknown'  
-  Convert 'reservation_status_date' from 'text' to a real 'datetime'.  
-  Convert 'children' from 'float' because of the missing values to 'int'.

- 'adr' column represents price per night, keep only positive values.
- Drop 'company' and 'agent' columns, having highest percentages of missing values. 
- Create a new column 'total_guests' = adults + children + babies. drop no guests rows(having no sense).  

3. Visualizing with matplotlib and seaborn  
- lead time frequency  
- Monthly booking cancellation rate    
- Number of Bookings per Hotel Type
check : plots  

4. Manipulating — sorting, filtering, new columns, `groupby`, `pivot_table`, `crosstab`  
5. Drawing conclusions.  

## observation:   
- number of City Hotel bookings that were cancelled :16033 (18.38%)
- the number of canceled bookings is lower than the number of no canceled bookings for both City Hotels and Resort Hotels, while canceled bookings have the higher 'adr' average (price per night) in both hotel type.  

## Conclusion:  
After this detailed Exploratory Data Analysis and result visualization, we can conclude that:    

-In both type of hotel :  
canceled bookings have an average "adr" more then not canceled bookings  
City Hotel : the difference is about 8.74$ per day  
Resort Hotel : the difference is about 25.79$ per day   
 
- 'Augest' has the highest average of cancellation rate, 'November' has the lowest.     
- market segment "Online TA" has the highest estimate revenue, "Complementary" has the lowest.     
- bookings before a long time lead to a higher cancellation rate, while booking in the same day or few days before are less canceled.  
- usually new guest cancels booking more than an old guest  (repeated guest becomes as a loyal customer or guest).  


