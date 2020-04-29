| Student Name | Class ID | Lab ID | Email | Task |
| :------: | :------: | :------: | :------: | :------: |
| Tiancheng Xie | 18 |  5 | xtc569@mail.umkc.edu | Task 1 |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu | Task 2 |
| Jiaqing Lyu | 10 |  5 | ljn29@mail.umkc.edu  | Task 3|
| Chen Sun| 16 |  5 | scvnq@mail.umkc.edu | Task 4 |

### Video Links:

Task1:https://youtu.be/HpCd-mumXcM

Task2: https://youtu.be/naff-pxxQdA

Task3: https://youtu.be/wMxqQl_UJg0

Task4:https://youtu.be/ZMMKK7VnPSA
### Task1 by Tiancheng Xie
* Finding facebook common friends using apache spark. In this approach we find common friends between people. If we take any basic friend list of 4 persons such as person friends Moh ,Tian ,Sun,Lyu

* Tian             Sun, Lyu

* Moh              Tian, Lyu

* Lyu             Tian, Sun

* Here we can see that A has B, Sun and Lyu in her friends list and Tian has Sun and Lyu in their friends list. Now the common friend between Moh and Tian are Sun, Lyu. As explained, we compute in the same manner for the rest of the persons present above.

* This phases are done in two parts that is mapper and reducer phase. In the mapper function, first the line is splited by using " ". in mapper phase we give each friend its key and value. Here the slice method is used on words and it takes start and end index and will return the new collection with elements that are within the start and end index range which is taken from 1 to words size. From there the mapping starts and are passed on to the reducer phase.

* Next comes the reducer phase where the data is grouped based on the key values.Then the list is produced and we get the mutual friends. Here accumulator is used to intersect the data and find mutual friends.

* In the last the loaded dataset is given to the file and run the mapper and reducer functions and the output data is stored into the another file.


## DATASETS USED
* no specific input files are used, just tested and ensure the correctness of the algorithm

### WORKFLOW
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/raw/master/LAB-2/FRIENDS/DOCUMENTATION/1.JPG)

### MAPPER PHASE
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/raw/master/LAB-2/FRIENDS/DOCUMENTATION/2.JPG)

### REDUCER PHASE
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/raw/master/LAB-2/FRIENDS/DOCUMENTATION/3.JPG)

### MAIN CLASS
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/raw/master/LAB-2/FRIENDS/DOCUMENTATION/4.JPG)

### PARAMETERS
### INPUT
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/raw/master/LAB-2/FRIENDS/DOCUMENTATION/ip.JPG)

### OUTPUT
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/raw/master/LAB-2/FRIENDS/DOCUMENTATION/op.JPG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/raw/master/LAB-2/FRIENDS/DOCUMENTATION/opfile.JPG)

### CONFIGURATIONS
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/raw/master/LAB-2/FRIENDS/DOCUMENTATION/build.JPG)

### CONCLUSION
* Time difference is present here and spark in Scala programs saves time and runs faster rather than the traditional map reduce program.


***



### Task2: by Muhammed Mohzary

The main goal of task 2 is to use Spark RDD, Spark SQL, and Spark Data Frames to perform analysis on the FIFA World Cups dataset which consists of 3 CSV files. This use case is divided into three parts, part 1 aims to create data frames out of CSV files in the dataset, part 2 aims to perform 10 intuitive queries in the dataset, part 3 aims to perform 5 queries in the dataset using RDD and Data Frames.

**Dataset**

FIFA World Cups dataset can be found in this link:
 
https://github.com/scvnq/Bigdata/tree/master/Lab2/Task2/Dataset/fifa-world-cup

The first CSV file is WorldCupMatches, it represents some information about World Cups matches such as national teams' names, stage, stadium, city, goals, and number of attendance for each match. The second file is WorldCups it provides brief information about every world cup from 1930 to 2014. Examples of attributes in the WorldCups are year, country, winner, runners up, third-place team name, and the number of attendance.

For this lab, I used WorldCupMatches in part 2 and  WorldCups in part 3. 

**Part 1:** To import data from CSV file and create data frames:

-Code:
![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/1-import-datasets.png)

-Output:

1.WorldCupMatches data frame schema and first 5 records:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/1-matches-datasets-output.png)

2.WorldCups data frame schema and first 5 records:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/1-cups-dataset-output.png)

**Part(2):** To perform 10 intuitive queries in the World Cups Matches dataset

_**Query(1):**_ To find how many matches USA team wins when it plays as Home team and group number of wins by Away team

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query1-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query1-output.png)

_**Query(2):**_ to find out a list of matches that played on Camp Nou stadium, one of the most famous places in the world

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query2-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query2-output.png)

_**Query(3):**_ to find out a number of matches for each stadium:

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query3-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query3-output.png)

_**Query(4):**_ to find out matches Brazil and Germany national teams played together

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query4-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query4-output.png)

_**Query(5):**_ to find out the match with the maximum number of attendance

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query5-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query5-output.png)

_**Query(6):**_ To find out the average number of Attendance for each stadium

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query6-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query6-output.png)

_**Query(7):**_ To find out the match with minimum number of attendance

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query7-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query7-output.png)

_**Query(8):**_ To Find out how many times city hosted the final of the world cup

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query8-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query8-output.png)

_**Query(9):**_ To find out a list of a stadium that hosted final matches

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query9-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query9-output.png)

_**Query(10):**_ To find out a list of final matches and show some details about each match

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query10-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/2-query10-output.png)


**Part(3):** To perform 5 queries in the World Cups dataset using RDD and Data Frames

_**Query(1):**_   To find out Country hosted World Cup in 2014 

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query1-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query1-output.png)

_**Query(2):**_  To find a list of winning teams and year

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query2-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query2-output1.png)

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query2-output2.png)

_**Query(3):**_ To find out a list of World Cups where GoalsScored is greater than 150

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query3-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query3-output1.png)

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query3-output2.png)

_**Query(4):**_ To find out a list of World Cups where Winner is Brazil and the Runners-up is Germany

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query4-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query4-output.png)

_**Query(5):**_ To show how many matches had Argentina played and won

-Code:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query5-code.png)

-Output:

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Documentation/3-query5-output.png)


-Source Code for task2 can be found here:

https://github.com/scvnq/Bigdata/blob/master/Lab2/Task2/Source/FIFAWorldCup/src/test/scala/FIFAWorldCup.scala

***

### Task3 by Jiaqing Lyu
**Goal:** 
Use Tweets Streaming API to collect tweets and do word-count on the data:

**1. The tweets streaming API Key:**
![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Lab2_part3/ScreenShot/API.jpg)

**2. Use the API to collect tweets related to "Coronavirus" and "COVID":**
![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Lab2_part3/ScreenShot/streamer.jpg)
**result tweets:**
![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Lab2_part3/ScreenShot/tweets.jpg)
 
**3. Use spark dataframe to select the text part of the tweets and write them down as the dataset**
![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Lab2_part3/ScreenShot/getText.jpg)
**result text:
![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Lab2_part3/ScreenShot/text.jpg)
**4. Do the word-count:**
![](https://github.com/scvnq/Bigdata/blob/master/Lab2/Lab2_part3/ScreenShot/word-count.jpg)



***


### Task4 by Chen Sun

**4.Spark Graphx Task**

**Goal:** 
Use datasets:Nashville-meetup Dataset:

https://www.kaggle.com/stkbailey/nashville-meetup

**Perform the following tasks**

a.Perform Page Rank

b.State importance of using graphx on the chosen dataset

**Tool:**

IntelliJ

**Code and Result:**

**Step1:I updated the build.sbt file with scala version and graphframes. I used scala 2.11, spark 2.4, so I downloaded**

libraryDependencies += "graphframes" % "graphframes" % "0.7.0-spark2.4-s_2.11"

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/task4/0.png)

**Step2:Next, import csv file from the local.**

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/task4/1.png)

**Step3:Create vertices and show some vertices**

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/task4/2.png)

**Result:**

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/task4/2-1.png)

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/task4/2-2.png)

show vertex in degree and vertex out degree

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/task4/3.png)

**Result:**

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/task4/3-1.png)
![](https://github.com/scvnq/Bigdata/blob/master/Lab2/task4/3-2.png)

**Perform Page Rank**

Because it takes very long time and so big memory to run all the page rankings, I only ran 2000 with vertices

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/task4/4.png)

**Result:**

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/task4/Screen%20Shot%202020-04-26%20at%206.25.23%20PM.png)

![](https://github.com/scvnq/Bigdata/blob/master/Lab2/task4/5.png)
**State importance of using graphx on the chosen dataset**

With GraphFrames, I can easily search for patterns within graphs, find important vertices, and more. It is powerful, GraphFrames allow users to phrase queries in the familiar, powerful APIs of Spark SQL and DataFrames.GraphFrames are very effective when dealing with large amounts of data.

### Contributions (members/percentage)

| Student Name | percentage |
| :------: | :------: | 
| Chen Sun | 25% |
| Muhammed Mohzary | 25% |
| Tiancheng Xie | 25% |
| Jiaqing Lyu | 25%  | 

**References:**

[1]. RDD Programming Guide: https://spark.apache.org/docs/latest/rdd-programming-guide.html

[2]. Introduction to DataFrames - Scala: https://docs.databricks.com/spark/latest/dataframes-datasets/introduction-to-dataframes-scala.html

[3]. FIFA World Cup Dataset: https://www.kaggle.com/abecklas/fifa-world-cup

[4]. Graph Frames: https://github.com/graphframes/graphframes/blob/master/docs/user-guide.md