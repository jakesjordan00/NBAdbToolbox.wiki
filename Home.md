# Introduction
Using SQL Server, NBAdbToolbox is a program that allows users to create, build and refresh Databases with NBA data from 1996 to present day. Listed below are its main features:
* SQL Server connectivity
* Creates database, tables, views and procedures using [build.sql](https://github.com/jakesjordan00/NBAdbToolbox/blob/master/Content/build.sql)
* Populates 12 main tables with data from 1996 through present day. [See Data Dictionary!](https://github.com/jakesjordan00/NBAdbToolbox/blob/master/Content/Documentation/NBAdb%20Toolbox%20Data%20Dictionary.pdf)
* Provides robust data integrity checks and indicates if there are mismatches in row or game count from expected values for all completed seasons
* If mismatch is found, can 'Repair' database by finding missing games or rows and populating them with correct data
* Refreshes database with live game data while season/games are in play
* Populates all Player Transaction data (Trades/Signings/Waives) since 2015
* Downloads Data Files for 1996-2024 Seasons
* Shows beginner queries for users to learn data structure and table relationships with tangible, real-world examples

_**[Please see here for the Documentation page!](https://github.com/jakesjordan00/NBAdbToolbox/wiki/Documentation)**_
# Purpose
I created the NBAdbToolbox with the idea of "democratizing" NBA game data in a queryable format, with true data integrity.

Back in 2022, I wanted to track down NBA data to learn and enhance my SQL skills, but the [program](https://github.com/mpope9/nba-sql/wiki)  I was using to pull the data seemed to arbitrarily miss lots of records and there wasn't any visibility regarding the accuracy of the data. Over the months and years, I ended up finding the NBA's publicly available endpoints with the Boxscore and PlayByPlay data for every game and used skills I picked up in C# to parse and transform the data myself. I've spent the time since then working on what interested me with the data, but now I want to allow others to be able to do the same. 

Whether this will be your first time using SQL, or if you're a master of your craft, my goal is to make this Toolbox work for **_you_**. If you want to learn SQL, there's no better way than to use a dataset you're passionate about, and if you're a stathead like me, you can rest assured knowing that you're working with the most up to date and true to source data there is for the NBA.

# Trailer and Walkthrough
Click for video!
[![JJ's NBAdbToolbox Trailer and Walkthrough](https://raw.githubusercontent.com/jakesjordan00/NBAdbToolbox/refs/heads/master/Content/Images/Thumbnail.png)](https://www.youtube.com/watch?v=tt5BOgddyDo "JJ's NBAdbToolbox Trailer and Walkthrough")

