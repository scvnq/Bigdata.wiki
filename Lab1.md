
**Lab 1: Team 5**

Repository Link: https://github.com/scvnq/Bigdata/tree/master/lab1

Video Link: 

task1:https://youtu.be/rnIlBDhFUg0

task2：https://youtu.be/P1vjaouyDDI

task3:https://youtu.be/JxQwVJJFJJw


| Student Name | Class ID | Lab ID | Email | Task |
| :------: | :------: | :------: | :------: | :------: |
| Chen Sun | 16 |  5 | scvnq@mail.umkc.edu | Task 3 |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu | Task 2 |
| Tiancheng Xie | 18 |  5 | xtc569@mail.umkc.edu  | Task 1|
| Jiaqing Lyu | 10 |  5 | ljn29@mail.umkc.edu  | Task 3 |




task1
## HadoopMapReduce Algorithm
### Implement MapReduce algorithmforfindingFacebook common friends problem and run the MapReduce job on Apache Hadoop

### Input Set
* Data are separate by a dash, left side of dash represents the person, right side of the dash represent friends of the current person
* Also, friends are split by comma
![](https://github.com/scvnq/Bigdata/blob/master/lab1/task1/FRIENDS/INPUT.PNG?raw=true)

### Main function of the program

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task1/FRIENDS/MAIN.PNG?raw=true)

### map stage of the program
* Using regular expression to parse all input data, and store them into a list;
* Write down all key-value pairs as friend-friend form.
* Record all relationships.
![](https://github.com/scvnq/Bigdata/blob/master/lab1/task1/FRIENDS/MAP.PNG?raw=true)

### Reduce stage of the program.
* Using a hashmap to store all data
* use a tmp array to determine if two person have mutual friends, if so record this relationship and add to the output list
![](https://github.com/scvnq/Bigdata/blob/master/lab1/task1/FRIENDS/REDUCE.PNG?raw=true)

### Output of the program
![](https://github.com/scvnq/Bigdata/blob/master/lab1/task1/FRIENDS/OUTPUT.PNG?raw=true)

----------------------------------------------------------------------------

***

## Task 2: By Muhammad Mohzary

The main goal of task 2 is to implement MapReduce algorithm to perform analysis on YouTube dataset which has 10 attributes such as video id, up loader of the video, category of the video, and rating. This use case is divided into two parts, part 1 aims to find out the top 5 categories with maximum number of videos, and part 2 aims two find the top 10 rated videos in the dataset.

**Dataset:**

In this task we used YouTube dataset which consists of 10 columns, column 1 is of type text represents the video id, column 2, is in text type to store video uploader username, column 3 is numeric column to save time interval of the video, column 4 is text column to represent the video category. We are going to use the category column in the first part to find out the top 5 categories with maximum number of videos. Column 5 is numeric to store the length of the video. Column 6 is numeric as well and it is used to store number views for the video. Column 7 is a numeric attribute used to save rating given for the video. We are going to use this column in the second part to find out top 10 rated videos in the dataset. Column 8 is numeric as well and it is used to save number of ratings given to the video. Column 9 is in numeric format to save the number of comments. Finally, column 10 is text attribute to store related video id to the uploaded video.

YouTube Dataset can be found in this link: https://github.com/scvnq/Bigdata/blob/master/lab1/task2/datasets/youtubedata.txt 

-YouTube dataset in the IntelliJ IDE:   

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation/dataset-file.png)

**Problem 1:** to find out the top 5 categories with maximum number of videos

So, to solve this part, first we used YouTube dataset as an input file, then we split every line in the dataset to prepare the input data for the map function. After that, we run Map function in order to get key value pair for each record in in the dataset file, in this case category will be the key. out put of the mapper will look like (comedy, 1). Then, Shuffling function will run to sort the mapper output. As a result, we are going to have a map for each category like ((comedy, 1),(comedy, 1),(comedy, 1)) similar to the figure below. Then, we will run the reduce function to get the final total of videos in each category.

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation3/Digramp1.png)

First, we implement the MapReduce code using IntelliJ IDE. Next, We generate the Jar file to use it later in cloudera and Hadoop. 

- As shown in screenshot below, Code is running in the IntelliJ IDE, we created TopCategories class, Mapper, and Reducer classes.

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation/Intellij-Environment.png)

-The Mapper Code in the IntelliJ IDE. you can see, we first split the data by line using regex. Then, we used the mapper to map the data as key value pairs.

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation/Mapper.png)

-The Reducer code in the IntelliJ IDE.

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation/Reducer.png)

-The main code of the TopCategories class:

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation/Main-Code.png)

-The build result after we run the code:

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation/build-output.png)

-The output of our MapReduce code, as you can see below, it returns key value pairs of categories and number of videos in each category. Entertainment category is the most popular category with 911 videos.

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation/Output_File.png) 

-We generated the Jar file from the source code: 

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation3/1.png)

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation3/2.png)

Since we have the jar file for our source code now we can run it in hadoop. So, first we store the dataset in the HDFS. After that, we used the jar file to compute the number of videos in each category.

-To store the dataset in the HDFS:

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation3/put-dataset-in-HDFS.png)

-To show the top 5 categories with maximum number of videos:

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation3/top-5-categories.png)

-The final result in Hue:

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation3/output1-in-hue.png)

**Final result:** The top 5 categories with maximum number of videos are:

1.Entertainment 911

2.Music 870

3.Comedy 420

4.Sports 253

5.Education 65


Source Code for the first part can be found here:
https://github.com/scvnq/Bigdata/blob/master/lab1/task2/source/src/main/java/com/lendap/hadoop/TopCategories.java




**Problem 2:** to find out the top 10 rated videos in the YouTube dataset.

To solve this part, first we used YouTube dataset as an input file, then we split every line in the dataset to prepare the input data for the map function. After that, we run Map function in order to get key value pairs for each record in in the dataset file, in this case video id will be the key and the average of the rate will be the value. The output of the mapper will look like (vnrexuoiw, 4.90). Then, Shuffling function will run to sort the mapper output. Then, we will run the reduce function to get the final rate average for each category.

First, we implement the MapReduce code using IntelliJ IDE. Next, We generate the Jar file to use it later in cloudera and Hadoop. 

- As shown in screenshot below, Code is running in the IntelliJ IDE, we created TopRatedVideos class, Mapper, and Reducer classes.

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation2/Code-in-Intellij.png)

-The Mapper Code in the IntelliJ IDE. you can see, we first split the data by line using regex. Then, we used the mapper to map the data as key value pairs. Also, we get the video id and rate. We convert rate from string to float to compute the average later in the reducer.

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation2/Mapper.png)

-The Reducer code in the IntelliJ IDE.

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation2/Reducer.png)

-The main code of the topRatedVideos class:

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation2/main-code.png)

-The build result after we run the code:

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation/build-output.png)

-The output of our MapReduce code, as you can see below, it returns key value pairs of vidoe Id and the rate average for each video. 

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation2/Output.png) 

-We generated the Jar file from the source code: 

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation3/4.png)

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation3/5.png)

Since we have the jar file for our source code now we can run it in hadoop. So, first we store the dataset in the HDFS. After that, we used the jar file to compute the number of videos in each category.

-To store the dataset in the HDFS:

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation3/put-dataset-in-HDFS.png)

-To show the top 10 rated videos:

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation3/top-10-rated-videos.png)

-The final result in Hue:

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task2/documentation3/top-10-rated-videos-in-hue.png)

Source code for this problem can be found here:

https://github.com/scvnq/Bigdata/blob/master/lab1/task2/source/src/main/java/com/lendap/hadoop/TopRatedVideos.java



***

----------------------------------------------------------------------------



**Task 3**

HIVE USECASE

a.Create a Hive Table including Complex Data Types

b.Use built-in functions in your queries

c.Perform 10 intuitive questions in Dataset 

Super Heros Dataset https://www.kaggle.com/claudiodavi/superhero-set/data


**a.Frist creste two table named hero1 and heropower,and import dataset from local**

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%203.50.30%20PM.png)
![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%203.56.14%20PM.png)
![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%2011.30.18%20PM.png)
![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%202.09.45%20PM.png)


**Query1**

List name, Agility and Accelerated Healing.

-select name,Agility,AcceleratedHealing,LanternPowerRing from heropower limit 10;

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%207.44.34%20PM.png)
**Query2**

List 10 columns from hero1

-select * from hero1 limit 10

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%2010.52.02%20PM.png)

**Query3**

List 10 hero's name, hair,race and Agility.

-select h.name, h.hair,h.race,p.Agility from hero1 h JOIN heropower p ON (h.name=p.name) limit 10;

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%2010.58.20%20PM.png)

**Query4**

List 10 heroes' names, race and hair. Heroes' names start with B

-select name, race, hair from hero1 where name like 'B%' limit 10;

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%2011.00.02%20PM.png)

**Query5**

Find 10 agility heroes

-select name from heropower where Agility="True" limit 10;

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%209.52.04%20PM.png)

**Query6**

Find 10 agility heroes, and show his name ,hair, race .

-select h.name, h.hair,h.race,p.Agility from hero1 h JOIN heropower p ON (h.name=p.name) where p.Agility="True" limit 10;

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%2011.20.18%20PM.png)

**Query7**

How many human heroes?

-select count(1) from hero1 where race=“Human”;

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%2010.07.25%20PM.png)

**Query8**

Find the heroes from the publisher begin with M, list their name,gender, hair,race and agility

-select h.name,h.gender, h.hair,h.race,p.Agility from hero1 h JOIN heropower p ON (h.name=p.name) where h.Publisher like 'M%' limit 10;

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%2011.24.27%20PM.png)
**Query9**

Find the male heroes is not agility list their name,gender, hair,race and agility

-select h.name,h.gender, h.hair,h.race,p.Agility from hero1 h JOIN heropower p ON (h.name=p.name) where (h.Gender='Male' and p.Agility ='False') limit 10;

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%2011.28.21%20PM.png)

**Query10:**

Find the male heroes which weight is more than 111, list their name,gender, hair,race and agility


-select h.name,h.gender, h.hair,h.weight,p.Agility from hero1 h JOIN heropower p ON (h.name=p.name) where h.weight>111 limit 10;

![](https://github.com/scvnq/Bigdata/blob/master/lab1/task3/Screen%20Shot%202020-03-17%20at%2010.32.11%20PM.png)

