### Team5
**Chen Sun #16**




task1
..

task2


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

List 10 heroes' names, race and hair. Heroes' names start with M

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

