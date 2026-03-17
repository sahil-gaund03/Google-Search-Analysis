# Google-Search-Analysis
Google Search Analysis using Pytrends
This project automates the process of analyzing Google Search trends using the pytrends library. It is designed to help data professionals extract geographical and temporal insights into keyword popularity and compare multiple search terms dynamically.

🚀 Project Objectives
The notebook provides a reusable framework to answer key data-driven questions:

Dynamic Search: Implementation of a flexible code structure where changing a single keyword updates the entire analysis.

Geographical Insights: Identifying the top 15 countries with the highest search interest for specific keywords.

Temporal Trends: Extracting and visualizing how keyword interest has evolved over different years.

Keyword Comparison: Comparing related keywords and plotting their relative interest over time.

Geospatial Mapping: Generating a world map to visualize global search density.

📊 Key Features & Visualizations
Interest by Region: A bar chart representing the countries where the keyword is most popular.

Time-Series Analysis: Line graphs showing the rise and fall of search interest over a specific period.

Keyword Comparison Plot: A multi-line graph comparing the performance of different search terms (e.g., comparing "Python" vs. "Java").

Interactive World Map: Visual representation of search trends across the globe using geospatial data.

🛠️ Requirements & Dependencies
To run this project, you will need to install the following libraries:

pytrends: The unofficial API for Google Trends.

pandas: For data structuring and manipulation.

matplotlib: For creating static plots and charts.

Install them using pip:

Bash
pip install pytrends pandas matplotlib
📖 How to Use
Initialize Trend Request: The notebook uses TrendReq to connect to Google.

Define Keywords: Simply update the kw_list variable with the terms you wish to analyze.

Execute Analysis: Run the cells to generate regional interest data and temporal trend graphs.

Error Handling: The project includes logic to manage common API issues like 429 Too Many Requests.

Author
Sahil First-year student at Elphinstone College, Mumbai IBM Certified in Python for Data Science & AI

Note: This project demonstrates the ability to work with live APIs and transform raw trend data into actionable business insights.
