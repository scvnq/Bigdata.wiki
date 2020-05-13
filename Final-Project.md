
# Project: Twitter Abusive Behavior identification

project link:https://github.com/scvnq/Bigdata/tree/master/final_project

**Increment 2 part is at the bottom of this page**

### Team5:

| Student Name | Class ID | Lab ID | Email | 
| :------: | :------: | :------: | :------: | 
| Chen Sun | 16 |  5 | scvnq@mail.umkc.edu | 
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu | Task 2 |
| Tiancheng Xie | 18 |  5 | xtc569@mail.umkc.edu  | 
| Jiaqing Lyu | 10 |  5 | ljn29@mail.umkc.edu  | 

# 1.Proposal:

## 1.1 Motivation 

There exists a lot of abusive messages on the Internet which can be harmful to people. In order to reduce this kind of messages, we need a filter to detect if a tweet is abusive by considering its content. We want to use a large set of tweets which contains both abusive and non-abusive ones to train a model, so that we can use the model to predict if a tweet is abusive or not.

## 1.2 Significance

In this project we want to detect abusive tweets so that we can build a filter to ignore them, in order to improve the experience of user.
## 1.3 Objectives
1.Clean the dataset we got for the twitter. We remove the links, null value and repeat columns .

2.Use MapReduce.

3.Implement some queries using Apache Spark and Hive.

4.Visualizations

5.Use a large set of tweets as a training set, to build a model which is able to identify abusive tweets.

## 1.4 Features

Because we use a large dataset as training set, it can be accurate to identify abusive tweets.
The features of our project will include the classification of tweets. When the user input some words or a sentence, the system can identify whether it is an abuse or a non-abuse based on the keyword.

Ignore abuse tweets by filter.

# 2.Tools:
* Hadoop, Hive, Scala, Apache Spark SQL, IntelliJ IDEA, Twitter API, Python, PySpark, Apache Spark MLlib

# 3.Diagram

## 3.1 System architecture 

![](https://github.com/scvnq/Bigdata/blob/master/increment2/Documentation/_Architecture-Diagram.png)

As shown in the figure, we start this project by performing data cleaning we used Apache Spark SQL and DataFrame fro this part. Then, text data preprocessing, we used NLTK with Pyspark to perform the following steps: Tokenization, Part of Speech tagging, Lemmatization, and Stopwords Removal. Next, data modeling, in this part we are planning to perform feature extraction and model our text data to perform classification using Machine learning supervised algorithms.

## 3.2 Workflow Diagram

![](https://github.com/scvnq/Bigdata/blob/master/increment2/Documentation/_Workflow-Diagram.png)

This is our project workflow. First of all, we pick the dataset. Then, we perform data cleaning on the dataset using Apache Spark SQL and DataFrames. Next, we used datasets with 3 different technologies. MapReduce to perform word counts on text, URLs, hashtags, and usernames. Hive to perform queries. Finally, Spark MLlib to perform classification on text data. But before classification, we used NLTK to process the text dataset using natural language processing techniques.

# 4.Dataset

In this project we used Twitter abusive behavior dataset [1] which is published in the 12th International AAAI Conference on Web and Social Media. The dataset consists of two files. First file consists of 100K labeled tweets. It has 3 columns which are tweets text, label and the number of majority annotators. The second file consists of tweets id and occurrences of Tweet in the dataset. As mentioned before, Tweets are labeled based on the content into 4 categories normal, abusive, spam, and hateful.

## 4.1Detail design of Features

We have labeled dataset, we will create classification model using machine learning algorithms that are available in Apache Spark MLib. Our goal is to identify whether a tweet is an abuse or a non-abuse based on the keyword that will help social media platform to filter abusive tweets before users post them in their platforms.
Provide visualization about interesting findings after we complete the analysis stage.
Clean dataset and extract as much as possible of data from the tweets text such as tags, user names, and links.
Using various big data technologies such as map-reduce, hive and Apache Spark.

## 4.2 Implementation Data

### 4.2.1 Clean Data

We started by cleaning data using Apache Spark SQL and DataFrames. We used PySpark to import dataset and perform cleaning. From the Tweets dataset we extract links, hashtags, and username. We generate separate dataset file for each one. To do that we used twitter-text-python module  which helps parse tweet texts and extract data from them.

* Import dataset using Apache Spark read method:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/datacleaning1.png)

* To generate an unique id for each tweets:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/cleanning%202.png)

* To extract hashtags from tweet texts:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/gettags.png)

* To extract urls for tweet texts:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/geturls.png)

* To extract username from tweets texts:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/getusername.png)

* To remove links and hashtags from text using regex:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/togettextonly.png)

After we get text data, we implement key words to visualize most popular words in tweets.

Key-words Code:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/keywords-code.png)

Output:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/IMG_0645.JPG)

You can see that a lot of abusive and hateful terms in the figure above, we are planning to implement a model to classify such tweets.
We are also interested in knowing more about what hashtags are trending in tweets that have abusive terms, we use hashtags dataset we extracted during data cleaning to find out the top 20 hashtags mentioned in tweets.:

-output:

We perform a query to find out number of tweets for each label:
Code:

-Output:

After we clean the date we used Apache Spark to find keywords in our dataset and visualize them using word cloud module. Also, we perform queries to do data analysis using Apache Spark SQL. We used generated hashtags dataset we created during data cleaning to show the top 20 hashtags mentioned in tweets.

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/top20hashtagscode.png)

-output:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/top20hashtaga.png)

We perform a query to find out number of tweets for each label:

- Code:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/perlabelcode.png)


-Output:
 
![](https://github.com/scvnq/Bigdata/blob/master/increment%201/Documentation/numberoftweets.png)

### 4.2.2 Hive work

Create table named Twitter and load the Twitter dataset from the local in the Hive. 

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%207.46.46%20PM.png)

Next, we list the 20 information from the table.

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%2010.34.58%20PM.png)

Perform queries to get number of tweets for each label:

label=nomal

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.32.03%20PM.png)

Output:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.31.32%20PM.png)

label=spam

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.36.43%20PM.png)

Output:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.37.46%20PM.png)

 label=abusive 
 
![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.38.37%20PM.png)

Output:

![](https://github.com/scvnq/Bigdata/blob/master/increment%201/hive/Screen%20Shot%202020-04-14%20at%208.39.16%20PM.png)

label=hateful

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

### 4.2.3Spark-word-count

Word-Count on the user name, Hashtags and urls:

The word-count program:

![](https://github.com/scvnq/Bigdata/blob/master/increment2/Word_count/ScreenShots/1.jpg)

Output:

![](https://github.com/scvnq/Bigdata/blob/master/increment2/Word_count/ScreenShots/2.jpg)

# 5.Text Analysis and Feature Extraction

We analyze our text dataset to perform classification using Spark MLlib. In order to do text data preprocessing, we used NLP with Pyspark to perform the following steps: Tokenization,  Stopwords Removal, and generate vectors of token counts using CountVectorizer library.

* Tokenization: we used tokenization to divide tweets text up into words and sentences the new list of sentences and words called tokens.
* Stopwords Removal: To remove the most commonly used words, we remove the word if it is in the list of stop words.
* Vectors of token counts: we used CountVectorizer to extract the vocabulary, and provide a CountVectorizerModel. Then, we used the model to generate sparse representations for the tweets text over the vocabulary.

**Code and result:**

Tokenization:

![](https://github.com/scvnq/Bigdata/blob/master/final_project/Classification/Documentation/6.png)

Stopwords Removal:

![](https://github.com/scvnq/Bigdata/blob/master/final_project/Classification/Documentation/7.png)

Sparse Vector:

![](https://github.com/scvnq/Bigdata/blob/master/final_project/Classification/Documentation/8.png)

6.Tweets Classification:

We used Spark MLlib to perform text classification. After we perpred our dataset using NLP tools in pyspark, we perform the text classification using followings machine learning algorithms:

* Logistic Regression
* Naïve Bayes
* Decision Tree
* Clustering, using KMeans

**Code and result:**

First of all, we split our dataset into two parts, 80% for training and 20% for testing, we used the random split method.

![](https://github.com/scvnq/Bigdata/blob/master/final_project/Classification/Documentation/10.png)

Logistic Regression

![](https://github.com/scvnq/Bigdata/blob/master/final_project/Classification/Documentation/11.png)

Naïve Bayes

![](https://github.com/scvnq/Bigdata/blob/master/final_project/Classification/Documentation/12.png)

Decision Tree

![](https://github.com/scvnq/Bigdata/blob/master/final_project/Classification/Documentation/13.png)

Clustering, using KMeans

![](https://github.com/scvnq/Bigdata/blob/master/final_project/Classification/Documentation/14.png)

**Conclusion：**

As shown in the code and result part, Naïve Bayes achieved a 0.763 accuracy score better than Logistic Regression with 0.74 and Decision Tree model with 0.756. For the k-means model, the silhouette and squared euclidean distance score is -0.0438.

# 7.Contribution and Responsibility:


* _**Contributions (members/percentage)**_

| Student Name | percentage |
| :------: | :------: | 
| Chen Sun | 25% |
| Muhammed Mohzary | 25% |
| Tiancheng Xie | 25% |
| Jiaqing Lyu | 25%  | 

**Responsibility:**

| Student Name | Task |
| :------: | :------: | 
| Chen Sun | Hive, Text data preprocessing, text data modeling, text classification using Apache Spark MLlib |
| Muhammed Mohzary | Data cleaning using Apache Spark, find Keywords, find top 20 hashtags, find number of tweets per label, Text data preprocessing, text classification using Apache Spark MLlib |
| Tiancheng Xie | MapReduce, word Count. Apache Spark MLlib  |
| Jiaqing Lyu | MapReduce, word Count. Apache Spark MLlib   | 

# 8.Project links:

**GitHub:**

https://github.com/scvnq/Bigdata/tree/master/final_project

**Presentation Slide:**

 https://docs.google.com/presentation/d/1mgaWAuQ0ZW9BwzCfwUROizDhB8TOmHcCXwPOAGzBmoo/edit?usp=sharing

# 9.References

[1]. Large Scale Crowdsourcing and Characterization of Twitter Abusive Behavior: https://arxiv.org/abs/1802.00393

[2]. Natural language processing in Apache Spark using NLTK: https://towardsdatascience.com/natural-language-processing-in-apache-spark-using-nltk-part-1-2-58c68824f660

[3]. Natural Language Toolkit: https://www.nltk.org/

[4]. Preparing Text for Natural Language Processing: https://medium.com/datadriveninvestor/preparing-text-for-natural-language-processing-f93b11bfb3fe

[5]. Feature Extractors: https://spark.apache.org/docs/2.0.2/ml-features.html#countvectorizer

[6]. Tokenizer: https://spark.apache.org/docs/2.0.2/ml-features.html#tokenizer

[7]. Stopwordsremover: https://spark.apache.org/docs/2.0.2/ml-features.html#stopwordsremover

[8]. K-means: https://spark.apache.org/docs/2.0.2/ml-clustering.html#k-means

[9]. Logistic Regression: https://spark.apache.org/docs/2.0.2/ml-classification-regression.html#logistic-regression

[10]. Decision tree classifier: https://spark.apache.org/docs/2.0.2/ml-classification-regression.html#decision-tree-classifier

[11]. Naive Bayes: https://spark.apache.org/docs/2.0.2/ml-classification-regression.html#naive-bayes
