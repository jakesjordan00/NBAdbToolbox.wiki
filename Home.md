# Introduction
Using SQL Server, NBAdbToolbox is a program that allows users to create, build and refresh Databases with NBA data from 1996 to present day. Listed below are its main features:
* SQL Server connectivity
* Creates database, tables, views and procedures using [build.sql](https://github.com/jakesjordan00/NBAdbToolbox/blob/master/Content/build.sql)
* Populates 12 main tables with data from 1996 through present day. [See Data Dictionary!](https://github.com/jakesjordan00/NBAdbToolbox/blob/master/Content/Documentation/NBAdb%20Toolbox%20Data%20Dictionary.pdf)
* Provides robust data integrity checks


Additionally, it serves as a data integrity tool, calling out missing data if any and fixing it when possible. While in season, it has the capability to pull real time game data 

# Purpose
I created the NBAdbToolbox with the idea of "democratizing" NBA game data in a queryable format, with true data integrity.

Back in 2022, I wanted to track down NBA data to learn and enhance my SQL skills, but the [program](https://github.com/mpope9/nba-sql/wiki)  I was using to pull the data seemed to arbitrarily miss lots of records and there wasn't any visibility regarding the accuracy of the data. Over the months and years, I ended up finding the NBA's publicly available endpoints with the Boxscore and PlayByPlay data for every game and used skills I picked up in C# to parse and transform the data myself. I've spent the time since then working on what interested me with the data, but now I want to allow others to be able to do the same. 

Whether this will be your first time using SQL, or if you're a master of your craft, my goal is to make this Toolbox work for **_you_**. If you want to learn SQL, there's no better way than to use a dataset you're passionate about, and if you're a stathead like me, you can rest assured knowing that you're working with the most up to date and true to source data there is for the NBA.