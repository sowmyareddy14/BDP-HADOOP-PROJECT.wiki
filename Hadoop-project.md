# Hadoop - Project

## The main idea of the Hive use case is to collect Zomato Restaurants information using hive Queries. These Queries can be used in real time to collect some useful information like which restaurants have highest rating and which restaurants have more number of cuisines available.

### Hive Table is created first to perform Queries. To Create a hive table below command is used :  

create table Zomato(Restaurant_ID INT, Restaurant_Name STRING, Country_Code SMALLINT, City STRING, Address ARRAY<STRING>, Locality ARRAY<STRING>, Locality_Verbose ARRAY<STRING>, Longitude FLOAT, Latitude FLOAT, Cuisines ARRAY<STRING>, AverageCost_2 INT, Currency STRING,Has_Tablebooking STRING,Has_Onlinedelivery STRING, Isdelivering_now STRING, Switchtoorder_menu STRING, Price_range TINYINT, Aggregate_rating FLOAT, Rating_color STRING, Rating_text STRING, Votes INT)row format delimited fields terminated by ‘,’ collection items terminated by '#' stored as textfile tblproperties ("skip.header.line.count"="1");


### Loading Data into Table :  

load data local inpath '/home/cloudera/Desktop/zomato.csv' into table Zomato;


![](https://github.com/sowmyareddy14/BDP-HADOOP-PROJECT/blob/master/3HiveUseCase/1tablecreation_dataload.PNG)


## Queries Executed On table are shown below






