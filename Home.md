Welcome to the Real-Estate-REIT-Amsterdam-NL wiki!

https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/

![ams_wordcloudedited](https://github.com/alva922/Real-Estate-REIT-Amsterdam-NL/assets/102867612/29836818-f69b-404f-b788-ed97500e2b1a)

Amsterdam’s (AMS) Real Estate Market is experiencing an resurgence, with property [prices soaring by double-digits on an yearly basis since 2013](https://www.nytimes.com/2017/07/05/realestate/real-estate-in-amsterdam.html).
Can data science help us understand where we stand in the AMS housing market? Read more [here](https://towardsdatascience.com/ai-and-real-state-renting-in-amsterdam-part-1-5fce18238dbc).
Following the recent ML [studies](https://towardsdatascience.com/ai-and-real-state-renting-in-amsterdam-part-1-5fce18238dbc), let’s take a closer look at the city’s rental market landscape using [data science in Python](https://towardsdatascience.com/going-dutch-how-i-used-data-science-and-machine-learning-to-find-an-apartment-in-amsterdam-part-def30d6799e4).
Project 1: [Amsterdam Inside Airbnb](https://www.kaggle.com/code/senchopens/amsterdam-insideairbnb-eda/notebook)

From the project website: http://insideairbnb.com/about/

Inside Airbnb is a mission driven project that provides data and advocacy about Airbnb’s impact on residential communities.

We work towards a vision where data and information empower communities to understand, decide and control the role of renting residential homes to tourists.

Project 2: [Amsterdam House Price Prediction](https://www.kaggle.com/datasets/thomasnibb/amsterdam-house-price-prediction)

The housing prices have been obtained from [Pararius.nl](https://www.pararius.nl/) as a snapshot in August 2021 (courtesy of [Pararius](https://www.pararius.nl/)). The original data provided features such as price, floor area and the number of rooms. The data has been further enhanced by utilizing the [Mapbox API](https://docs.mapbox.com/api/overview/) to obtain the coordinates of each listing.

## Contents

[An Environment Setup](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#an-environment-setup)
[About Input Datasets in Projects 1-2](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#about-input-datasets)
[Project 1: Interactive Data Analysis with ITables](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#interactive-data-analysis-with-itables)
[Projects 1-2: Basic Statistical Data Analysis](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#basic-statistical-data-analysis)
[Projects 1-2: Exploratory Data Analysis (EDA) & ML](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#exploratory-data-analysis-eda)
[Project 1: SweetViz AutoEDA](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#sweetviz-autoeda)
[Project 1: AutoViz AutoEDA](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#autoviz-autoeda)
[Project 1: Geospatial EDA](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#plotly-geospatial-eda)
[Project 1: NLP Wordcloud Images](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#nlp-wordcloud-images)
[Project 1: ML Regression of Review Scores](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#ml-regression-of-review-scores)
[Project 2: Tuned RF Regression of Prices](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#ml-house-price-prediction)
[Conclusions](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#conclusions)
[Explore More](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#explore-more)
[References](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#references)
[Embed Socials](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#embed-socials)
[Infographics](https://newdigitals.org/2024/04/04/python-data-science-for-real-estate-reit-amsterdam-auto-eda-nlp-maps-ml/#infographics)
