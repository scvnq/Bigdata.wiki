| Student Name | Class ID | Lab ID | Email | Task |
| :------: | :------: | :------: | :------: | :------: |
| Tiancheng Xie | 18 |  5 | xtc569@mail.umkc.edu | Task 1 |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu | Task 2 |
| Jiaqing Lyu | 10 |  5 | ljn29@mail.umkc.edu  | Task 3|
| Chen Sun| 16 |  5 | scvnq@mail.umkc.edu | Task 4 |

### Task1 by Tiancheng Xie



### Task2 by Muhammed Mohzar



### Task3 by Jiaqing Lyu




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

https://github.com/graphframes/graphframes/blob/master/docs/user-guide.md