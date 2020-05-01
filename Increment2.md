# Project: Twitter Abusive Behavior identification

**Increment 2 part is at the bottom of this page**

### Team5:

| Student Name | Class ID | Lab ID | Email | 
| :------: | :------: | :------: | :------: | 
| Chen Sun | 16 |  5 | scvnq@mail.umkc.edu | 
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu | Task 2 |
| Tiancheng Xie | 18 |  5 | xtc569@mail.umkc.edu  | 
| Jiaqing Lyu | 10 |  5 | ljn29@mail.umkc.edu  | 


## Project proposal

### Goals and Objectives:

### Motivation: 

There exists a lot of abusive messages on the Internet which can be harmful to people. In order to reduce this kind of messages, we need a filter to detect if a tweet is abusive by considering its content. We want to use a large set of tweets which contains both abusive and non-abusive ones to train a model, so that we can use the model to predict if a tweet is abusive or not.

### Significance

In this project we want to detect abusive tweets so that we can build a filter to ignore them, in order to improve the experience of user.

### Objectives

1.Clean the dataset we got for the twitter. We remove the links, null value and repeat columns .

2.Use MapReduce.

3.Implement some queries using Apache Spark and Hive.

4.Visualizations

5.Use a large set of tweets as a training set, to build a model which is able to identify abusive tweets.

### Features
Because we use a large dataset as training set, it can be accurate to identify abusive tweets.

The features of our project will include the classification of tweets. When the user input some words or a sentence, the system can identify whether it is an abuse or a non-abuse based on the keyword.

Ignore abuse tweets by filter.

### References:

https://sites.google.com/view/icwsm2020datachallenge/home

## Increment1

### Dataset

In this project we used Twitter abusive behavior dataset [1] which is published in the 12th International AAAI Conference on Web and Social Media. The dataset consists of two files. First file consists of 100K labeled tweets. It has 3 columns which are tweets text, label and  the number of majority annotators. The second file consists of tweets id and occurrences of Tweet in the dataset. As mentioned before, Tweets are labeled based on the content into 4 categories normal, abusive, spam, and hateful.

### Detail design of Features

We have labeled dataset, we will create classification model using machine learning algorithms that are available in Apache Spark MLib. Our goal is to identify whether a tweet is an abuse or a non-abuse based on the keyword that will help social media platform to filter abusive tweets before users post them in their platforms.

Provide visualization about interesting findings after we complete the analysis stage.

Clean dataset and extract as much as possible of data from the tweets text such as tags, user names, and links.

Using various big data technologies such as map-reduce, hive and Apache Spark. 


### Implementation and Analysis

First, we used Apache Spark to clean the dataset and perform some analysis using Apache Spark SQL and Data Frames.

- Import dataset using Apache Spark read method:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/datacleaning1.png)

- To generate an unique id for each tweets:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/cleanning%202.png)

- To extract hashtags from tweet texts:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/gettags.png)

- To extract urls for tweet texts:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/geturls.png)

- To extract username from tweets texts:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/getusername.png)

- To remove links and hashtags from text using regex:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/togettextonly.png)


After we get text data, we implement key words to visualize most popular words in tweets. 

- Key-words Code:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/keywords-code.png)

- Output:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/IMG_0645.JPG)

You can see that a lot of abusive and hateful terms in the figure above, we are planning to implement a model to classify such tweets.

We are also interested in knowing more about what hashtags are trending in tweets that have abusive terms, we use hashtags dataset we extracted during data cleaning to find out the top 20 hashtags mentioned in tweets.

-code:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/top20hashtagscode.png)

-output:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/top20hashtaga.png)

We perform a query to find out number of tweets for each label:

- Code:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/perlabelcode.png)


-Output:
 
![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/numberoftweets.png)

### Preliminary Results

### Project Management

##   Implementation status report 

##     Work completed:

**1. Description:**

In the increment 1, we started by cleaning data using Apache Spark SQL and DataFrames. We used PySpark to import dataset and perform cleaning. From the Tweets dataset we extract links, hashtags, and username. We generate separate dataset file for each one. To do that we used twitter-text-python module [2] which helps parse tweet texts and extract data from them.  

After we clean the date we used Apache Spark to find keywords in our dataset and visualize them using word cloud module. Also, we perform queries to do data analysis using Apache Spark SQL. We used generated hashtags dataset we created during data cleaning to show the top 20 hashtags mentioned in tweets.



**1.1 Hive work**

Create table named Twitter and load the Twitter dataset from the local in the Hive. 

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%207.46.46%20PM.png)

Next, we list the 20 information from the table.

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%2010.34.58%20PM.png)

Perform queries to get number of tweets for each label:

1.1.1 label=nomal

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.32.03%20PM.png)

Output:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.31.32%20PM.png)

1.1.2 label=spam

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.36.43%20PM.png)

Output:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.37.46%20PM.png)

1.1.3 label=abusive 
 
![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.38.37%20PM.png)

Output:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.39.16%20PM.png)

1.1.4 label=hateful

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.40.12%20PM.png)

Output:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.40.51%20PM.png)

summary of word-count by Hive:
 
| Label| number |
| :------: | :------: | 
| normal | 53236 |
| spam | 13908 |
| abusive | 26825 |
| hateful  | 4848  | 

----

**2. Responsibility (Task, Person)**

| Student Name | Task |
| :------: | :------: | 
| Chen Sun | Hive |
| Muhammed Mohzary | Data cleaning using Apache Spark, find Keywords, find top 20 hashtags, find number of tweets per label |
| Tiancheng Xie | MapReduce, word Count |
| Jiaqing Lyu | MapReduce, word Count | 



**3. Contributions (members/percentage)**

| Student Name | percentage |
| :------: | :------: | 
| Chen Sun | 25% |
| Muhammed Mohzary | 25% |
| Tiancheng Xie | 25% |
| Jiaqing Lyu | 25%  | 


##     Work to be completed

**1. Description**

We are planning to implement Classification Model to identify tweets type, we believe that machine learning could help us to prevent the spread of heat speech in social media platforms. Also, we are planning to discover the hidden semantic structures in tweets text. To do that, we will use topic modeling algorithms in Apache Spark MLib and natural language processing techniques. Our goal in the next part of the project is to classify text in a tweet to a specific class, and build a list of corpus per class. 
   
**2. Responsibility (Task, Person)**

| Student Name | Task |
| :------: | :------: | 
| Chen Sun | Topic Modeling using Apache Spark |
| Muhammed Mohzary | Topic Modeling using Apache Spark |
| Tiancheng Xie | Tweets Classification using Apache Spark  |
| Jiaqing Lyu | Tweets Classification using Apache Spark   | 

***

### References/Bibliography:

[1]. Founta, Antigoni Maria, et al. "Large scale crowdsourcing and characterization of twitter abusive behavior." Twelfth International AAAI Conference on Web and Social Media. 2018.

[2]. twitter-text-python: https://github.com/edmondburnett/twitter-text-python




***

## Increment 2

### Introduction

In increment 2 we used Natural language Processing techniques to process our text dataset in order to perform modeling and classification. In this part of the project, we used Apache Pyspark SQL, Apache Pyspark Data Frames, and Natural Language Toolkit. We implement this part using Python.

In increment 1 we choose Twitter Abusive Behavior Dataset [1] which is published in the 12th International AAAI Conference on Web and Social Media. The dataset consists of 100K labeled tweets. It has 3 columns which are tweets text, label, and the number of majority annotators. Previously, We extracted Hashtags, URLs, and usernames that mentioned in the text of the tweet. So, by the end of increment 1, we created 4 datasets. one dataset for hashtags, another one for username, one more for URLs, and the tweet text dataset. Also, we generate an id for each tweet in our dataset. We have done this part using Spark SQL and Spark DataFrames. We used the Hive to perform some quires on the dataset as well.

### Background

Our project is based on (Large Scale Crowdsourcing and Characterization of Twitter Abusive Behavior) paper, link: https://arxiv.org/abs/1802.00393. In this research paper, they used crowdsourcing to annotate a large scale collection of tweets with a set of abuse-related labels. They provide annotated dataset of 100ktweets, which they make publicly available for scientific research that focuses on the offensive, abusive and hateful language in social media platforms.

### Model

_**1. Architecture Diagram**_ 

![](https://github.com/scvnq/Bigdata/blob/master/increment2/Documentation/_Architecture-Diagram.png)

As shown in the figure, we start this project by performing data cleaning we used Apache Spark SQL and DataFrame fro this part. Then, text data preprocessing, we used NLTK with Pyspark to perform the following steps: Tokenization, Part of Speech tagging, Lemmatization, and Stopwords Removal. Next, data modeling, in this part we are planning to perform feature extraction and model our text data to perform classification using Machine learning supervised algorithms.

_**2. Workflow Diagram**_

![](https://github.com/scvnq/Bigdata/blob/master/increment2/Documentation/_Workflow-Diagram.png)

This our project workflow. First of all, we pick the dataset. Then, we perform data cleaning on the dataset using Apache Spark SQL and DataFrames. Next, we used cleaned dataset with 3 different technologies. MapReduce to perform word counts on text, URLs, hashtags, and usernames. Hive to perform queries. Finally, Spark MLlib to perform classification on text data. But before classification, we used NLTK to process the text dataset using natural language processing techniques.

### Dataset

In this project, we used Twitter abusive behavior dataset [1] which is published in the 12th International AAAI Conference on Web and Social Media. The dataset consists of two files. The first file consists of 100K labeled tweets. It has 3 columns which are tweets text, label, and the number of majority annotators. The second file consists of tweets id and occurrences of Tweets in the dataset. As mentioned before, Tweets are labeled based on the content into 4 categories normal, abusive, spam, and hateful.

### Analysis of data 

_**1. Text Data Pre-processing**_ 

In increment 2, we are preparing our text dataset to perform classification using Spark MLlib. In order to do text data preprocessing, we used NLTK with Pyspark to perform the following steps: Tokenization, Part of Speech tagging, Lemmatization, and Stopwords Removal.

1. Tokenization: we used tokenization to divide tweets text up into words and sentences the new list of sentences and words called tokens.

2. Part of Speech tagging: We used lexical categories to classify the words (tokens) in tweets into their parts of speech and labeling them accordingly.

3. Lemmatization: We used lemmatization to reducing words (tokens) to their base root form based on part of speech of a word and the knowledge of the context.

4. Stopwords Removal: To remove the most commonly used words, we remove the word if it is in the list of stop words provided by NLTK.


### Implementation & Results

* Word-Count on the user name, Hashtags and urls: *
The word-count program:
![](https://github.com/scvnq/Bigdata/blob/master/increment2/Word_count/ScreenShots/1.jpg)
The result:
![](https://github.com/scvnq/Bigdata/blob/master/increment2/Word_count/ScreenShots/2.jpg)


### Project Management

* _**Work completed(should be >= 85%):**_ 

|Task| Status |
| :------: | :------: | 
| Spark SQL and DataFrames - Data Cleaning | ![](https://github.com/scvnq/Bigdata/blob/master/increment2/Documentation/icons8-checkmark-64.png) |
|Hive - to Perform analysis queries | ![](https://github.com/scvnq/Bigdata/blob/master/increment2/Documentation/icons8-checkmark-64.png) |
| Map Reduce - word counts | ![](https://github.com/scvnq/Bigdata/blob/master/increment2/Documentation/icons8-checkmark-64.png) | 
| NLTK - text data pre-processing | ![](https://github.com/scvnq/Bigdata/blob/master/increment2/Documentation/icons8-checkmark-64.png)| 


* _**Responsibility (Task, Person)**_

| Student Name | Task |
| :------: | :------: | 
| Chen Sun | Hive, Text data preprocessing using NLTK, text data modeling|
| Muhammed Mohzary | Data cleaning using Apache Spark, find Keywords, find top 20 hashtags, find number of tweets per label, Text data preprocessing using NLTK |
| Tiancheng Xie | MapReduce, word Count. Apache Spark MLlib |
| Jiaqing Lyu | MapReduce, word Count Apache Spark MLlib| 

* _**Contributions (members/percentage)**_

| Student Name | percentage |
| :------: | :------: | 
| Chen Sun | 25% |
| Muhammed Mohzary | 25% |
| Tiancheng Xie | 25% |
| Jiaqing Lyu | 25%  | 

* _**Work to be completed**_ 
 
| Work to be completed | Tools |
| :------: | :------: | 
| Feature Extraction from Text Data | NLTK, PySpark, scikit-learn, Apach Spark MLlib |
| Text Classifcation | PySpark, Apach Spark MLlib |


* _**Description**_

Our future work will focus on modeling our text data and apply a machine-learning algorithm to perform text classification to assigning tags to tweet according to its content. In the text data modeling, we will focus on feature engineering and dimensionality reduction to help get high classification accuracy. Will will continue using NLTK with the Spark machine learning library to complete this task.

* _**Responsibility (Task, Person)**_

| Student Name | Task |
| :------: | :------: | 
| Chen Sun | Text data modeling using Apache Spark |
| Muhammed Mohzary | Text data modeling using Apache Spark |
| Tiancheng Xie | Tweets Classification using Apache Spark  |
| Jiaqing Lyu | Tweets Classification using Apache Spark   | 

### References/Bibliography

[1]. Large Scale Crowdsourcing and Characterization of Twitter Abusive Behavior: https://arxiv.org/abs/1802.00393

[2]. Natural language processing in Apache Spark using NLTK: https://towardsdatascience.com/natural-language-processing-in-apache-spark-using-nltk-part-1-2-58c68824f660

[3]. Natural Language Toolkit: https://www.nltk.org/

[4]. Preparing Text for Natural Language Processing: https://medium.com/datadriveninvestor/preparing-text-for-natural-language-processing-f93b11bfb3fe