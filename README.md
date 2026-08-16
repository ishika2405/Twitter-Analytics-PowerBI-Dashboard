 Twitter Analytics – Power BI Dashboard

 Project Overview

This project is a **Twitter Data Analytics Dashboard developed using Microsoft Power BI**. The objective of the project is to analyze Twitter engagement data and identify patterns in likes, retweets, replies, impressions, engagement rates, media interactions, and tweet performance.

The project uses **Power Query for data cleaning and transformation**, **DAX for calculated columns and measures**, and **Power BI visualizations** to convert raw Twitter data into meaningful insights.


 Tools & Technologies

* Microsoft Power BI
* Power Query
* DAX
* Microsoft Excel
* Data Cleaning
* Data Visualization
* Data Analysis

 Tasks Performed

### Task 1 – Twitter Data Analysis

Imported the Twitter dataset into Power BI and prepared the data for analysis. Data cleaning and transformation were performed using Power Query to ensure that the required columns had appropriate data types and could be used for visualization.

### Task 2 – Engagement Analysis

Analyzed different Twitter engagement metrics such as impressions, engagement rate, likes, replies, retweets, and other interactions. Appropriate Power BI charts and filters were used to understand user engagement patterns.

### Task 3 – Advanced Twitter Analytics

Created visualizations with different filtering conditions to analyze Twitter activity and engagement. DAX measures and calculated columns were used where required to satisfy specific analytical conditions.

### Task 4 – Replies, Retweets and Likes Comparison

Created a bar chart comparing the **total replies, retweets, and likes** received by tweets.

The data was filtered to include tweets posted between **June and August 2020**.

SUM aggregation was used to calculate:

* Total Replies
* Total Retweets
* Total Likes

This visualization provides a simple comparison of the major engagement metrics and helps identify the most common type of audience interaction.

### Task 5 – Monthly Engagement Rate Trend

Created a **line chart** showing the monthly trend of average engagement rate.

Tweets were divided into two categories:

* With Media
* Without Media

Month was used as the time dimension and **Average Engagement Rate** as the metric.

Month Number was also used to correctly sort Month Name chronologically.

This visualization helps compare how tweets with and without media perform over different months.

### Task 6 – Top 10 Tweets by Engagement

Created a visualization to identify the **Top 10 Tweets based on Likes + Retweets**.

Several conditions were applied:

* Weekend tweets were excluded.
* Tweet impressions had to be even numbers.
* Tweet dates had to be odd-numbered dates.
* Tweet word count had to be less than 30.
* Tweets were ranked according to total engagement.
* The visualization was designed to display according to the specified IST time condition.

The total engagement metric was calculated using:

**Total Engagement = Likes + Retweets**

This analysis helps identify high-performing tweets after applying specific engagement and content conditions.

---

 Data Cleaning & Transformation

Power Query was used to prepare the dataset before visualization.

Important transformations included:

* Converting tweet timestamps into proper Date values
* Extracting date information
* Creating Month Name
* Creating Month Number
* Creating Day Name
* Calculating tweet word count
* Handling invalid date records
* Checking appropriate numerical data types

---

 DAX Measures and Calculations

Several DAX calculations were created during the project, including:

* Total Likes
* Total Replies
* Total Retweets
* Total Engagement
* Average Engagement Rate
* Even Impressions classification
* Odd Date classification
* Time-based visual conditions

These calculations helped implement the analytical requirements of the different tasks.

---

 Key Insights

The dashboard makes it easier to:

* Compare likes, replies, and retweets.
* Understand monthly engagement-rate trends.
* Compare tweets with media against tweets without media.
* Identify high-performing tweets.
* Analyze engagement under different filtering conditions.
* Understand how content characteristics can influence Twitter engagement.

---

Skills Demonstrated

Through this project, I practiced:

**Power BI | Power Query | DAX | Data Cleaning | Data Transformation | Data Visualization | Data Filtering | Dashboard Development | Social Media Analytics**

---

 Project Files

The repository contains the Power BI project files and supporting project resources used to perform the Twitter analytics tasks.
 Conclusion

This project demonstrates how **Power BI can transform raw social media data into meaningful and interactive visualizations**. By using Power Query, DAX, filters, and different chart types, the project provides insights into Twitter engagement patterns and high-performing content.
