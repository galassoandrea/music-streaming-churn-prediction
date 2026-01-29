# 🎧 Predictive Churn Analysis in the Music Streaming Industry
Predict which users are likely to churn in a music streaming platform.

## 📌 Executive Summary
The term "churn" refers to the phenomenon of losing subscribers or users within a streaming service. Churn occurs when subscribers discontinue their usage of a streaming platform, either by switching to a competitor or ceasing to use the service altogether. In the realm of streaming services, understanding and addressing churn is crucial, as user loss can have substantial financial implications, impacting both profitability and the overall reputation of the service.
The significance of churn for streaming services is multifaceted. Retaining existing subscribers is often more cost-effective than acquiring new ones, and long-term subscribers contribute significantly to sustained revenue. Moreover, customer satisfaction is closely tied to loyalty, making it imperative for streaming services to address any issues that may lead to subscriber attrition.
The primary objective in managing churn within the streaming service industry is to foresee potential subscriber departures and implement proactive strategies to prevent them. Predicting churn empowers streaming services to identify users at risk of leaving, providing an opportunity to implement corrective measures. These measures may include personalized recommendations, exclusive content offers, or improvements in the overall user experience to retain subscribers.
In the competitive landscape of streaming services, users have the flexibility to switch platforms based on content offerings, user experience, or pricing. Retaining subscribers is paramount for the success of a streaming service. Predicting churn within this industry enables platforms to engage with at-risk subscribers, offering tailored content suggestions, exclusive access, or personalized incentives to maintain loyalty and prevent the loss of business to other streaming platforms.

## 📌 Objective of the Analysis
The main objective of this notebook is to address a proof-of-concept analysis to categorize users who are at risk of churn in a music streaming platform, indicating those who are likely to switch from the premium tier to the free tier or cancel their service altogether.

## 📊 Dataset Description
The dataset used for this work consists in some files in the parquet format, organized in records containing information about the interactions of the users with the streaming service.
In particular, the dataset is composed of 89229 rows and 19 columns with:
- personal information about users (user_first_name, user_last_name, user_gender, etc...)
- information expressing the interaction between a user and the platform (user_registration_date, subscription_level, authentication_status, etc...)
- information about the songs in the platform (song_title, song_artist, song_length, etc...)

## 📜 Analysis Steps
1. Data Loading and Exploration
2. Data preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Enginering
5. Classification Method

## 🛠️ Tools and Libraries
The analysis is conducted using Python and the PySpark API to use Apache Spark.
More into the details, the modules used are the pyspark.ml module and the pyspark.sql module.

## 🔎 Troubleshoot
If the notebook is not rendered correctly, you can visualize it here: https://nbviewer.org/github/galassoandrea/music-streaming-churn-prediction/blob/main/notebook.ipynb
