# Getting Started
### So you just opened the Toolbox for the first time! You'll be greeted with something similar to the image below:
<img width="951" height="635" alt="image" src="https://github.com/user-attachments/assets/7056d5f4-bef2-400b-9b89-b87692d917d1" />

**First thing to note is our panel in the middle and that dialog. Upon clicking that 'Create Server/Db Connection' button, you'll be greeted with a popup window pictured in the second image.**

## Creating a Connection
**IF YOU DO NOT HAVE A SERVER TO CONNECT TO OR ARE EXPERIENCING DIFFICULTY HERE, PLEASE EMAIL ME!! Jakesjordan00@gmail.com**
<img width="703" height="381" alt="image" src="https://github.com/user-attachments/assets/c908cb6f-8e66-45f7-8b01-6bd60b9761db" />

**Server**: Since my SQL Server instance is hosted locally, I can enter 'localhost'. If I were on another machine/network, I would have to type in my public IP address.

Server Alias: You can leave blank if you'd like to show the actual server address, otherwise this will display on UI.

**Database**: Name of the Database to be created/connected to. This should only ever be an already built NBA database, or one that does not yet exist and needs to be built.
* **Create Database?**: If the database doesn't exist, check this box. If input doesn't match actual db status, program will adjust accordingly.
  *  For example, if the database 'NBA' already exists, and I try to create it again, Toolbox will instead connect and notify that db already exists.
* **Set as Default Db**: If checked, Toolbox will connect to this database on launch.
* **Use Windows Authentication**: If hosting locally, you should be able to check this box. If connecting remotely, Username and PW are required

**Username**: Username for account with permissions on specified server

**Password**: Password for said account

Below are two examples of how I'd connect to the same server and database, the first being from my local machine and the second being a remote connection. In these examples, the 'NBAdbToolbox0804' db **DOES NOT** exist.

<img width="286" height="446" alt="image" src="https://github.com/user-attachments/assets/bc6c96ff-ee3b-40db-8930-f83f69c00318" />
<img width="286" height="446" alt="image" src="https://github.com/user-attachments/assets/8ce77256-bb67-4d47-a2d2-664c9fb7d8b7" />

## Build your Database!
We've now connected to the server and need to build our database. Hopefully, your program should look similar to mine.
<img width="951" height="635" alt="image" src="https://github.com/user-attachments/assets/dd78baee-85a7-40e6-872f-b091a5c8b18a" />


This one is easy, just click the 'Build Database' button and the Toolbox will execute [build.sql](https://github.com/jakesjordan00/NBAdbToolbox/blob/master/Content/build.sql). The account you're using should be an admin on your server and have permissions on master to get this done. Following this step, we are ready to populate our database!


# Database Utilities
<img width="951" height="635" alt="image" src="https://github.com/user-attachments/assets/35e40847-a55e-4a73-9348-362531372704" />


Within the Toolbox, the dialog sequence will guide you through the Database Utilities section, but I'll note some important callouts here. As of writing, you need to download the [data files](https://github.com/jakesjordan00/NBAdbToolbox/tree/master/Content/Historic%20Data) for each particular season before you're able to populate it. For 2019-2024 (and onwards), this isn't technically necessary as the Boxscore and PlayByPlay data is made available via endpoint and I could get away with a hardcoded list of GameIDs, but having the data files downloaded acts as a redundancy to any missing data. I'll cover the "missing data" in further detail in another section.

## Populate Season Data
First, select one or multiple seasons in which you'd like to populate, then click 'Populate Db'. 

<img width="414" height="182" alt="image" src="https://github.com/user-attachments/assets/bd98a57d-7354-4a0f-8f9d-02b86a699415" />

Hovering over any underline text will show a popup definition, which I will cover next. If using the Toolbox for the first time, I would recommend using the data files first as they populate legitimately 5x faster. (~1.5 minutes for data file vs ~6.5-10 min for endpoints per season on my computer)
* Source: 1996-2018 is sourced from data files **_ONLY_**. 2019-2024 can be sourced by either.
* Data Files:
  * Populates much faster than endpoints
  * Data gathered from NBA game pages
  * Valid source for all seasons
  * Has more information, but is of lesser detail than data gathered from endpoints
    * For example, it contains less non-critical PlayByPlay information for each row.
* Endpoints:
  * Data gathered from NBA endpoints
  * Valid source for 2019-2024 and onwards. 2019 is missing a batch of games for whatever reason, unrelated to the season stoppage. This is accounted for and all missing data is fully populated via data files for anything not available at the expected NBA endpoint.
  * Data has more detail per row for PlayByPlay and Boxscore

## Download Data Files
Select one or multiple seasons and click the 'Download' button to download each season's data files from [this repo](https://github.com/jakesjordan00/NBAdbToolbox/tree/master/Content/Historic%20Data) and save them to your Toolbox's Historic Data folder.

## Refresh Current Data
Clicking 'Refresh Data' will use the [Schedule League V2_1 Endpoint](https://cdn.nba.com/static/json/staticData/scheduleLeagueV2_1.json) to find any games that have been played or started since the last data load or refresh and insert the data for them into our db.

## Database Overview
Clicking anywhere on the Database Overview panel will expand or minimize the Overview section. For each populated Season, the expanded Overview shows Entity or the Game and Row counts of 10 tables in our db: Game, Team, Arena, Player, Official, PlayerBox, TeamBox, PlayByPlay, StartingLineups, and TeamBoxLineups.
<img width="1013" height="268" alt="demo" src="https://github.com/user-attachments/assets/92eecada-4548-4272-b17c-eb5ecc9065e4" />

If there is a mismatch in Game/Entity or Row count for any table, the Season will be highlighted yellow or red and the table in question will have the incorrect values highlighted red. In the example below, we have all Games in the 2024 season, but we are missing rows somewhere in PlayByPlay.

<img width="380" height="134" alt="image" src="https://github.com/user-attachments/assets/c7febd49-7f3a-48cc-9bc6-b20b84fbc9c2" />
<img width="245" height="105" alt="image" src="https://github.com/user-attachments/assets/f2e77a36-ca77-40b4-b70a-26d8f8edd368" />

## Repair Incomplete Seasons
After opening Database Overview, if there are any populated Seasons missing data, the 'Repair Db' button will be enabled. To determine if a Season is missing data, a query is run that pulls the row and Game/Entity counts for each table and compares each to a hashset containing the expected values for each respective Season and table.

Clicking 'Repair Db' will initiate by getting the misaligned Seasons and tables and determining if it's missing a full game or more, or just missing parts of a game(s). Depending on the source you chose when loading that season, it will read the data file or hit the endpoint(s) to retrieve any missing data, then insert into each respective table missing data.

As of 08/04/2025, still a work in progress. Ideally, this is made to quickly fix any seasons pulled via Endpoint. If missing a large portion of the season, I'd recommend just trying to populate again; that should resolve most issues.

As of 10/21/2025, I believe we should be all clear on this front. If not, please repopulate that season and/or let me know by emailing jakesjordan00@gmail.com!

## Load Player Movement Data
Clicking the 'Load Transactions' button will insert all Player trades, signings and waives since July 2015 using the [NBA Player Movement endpoint](https://stats.nba.com/js/data/playermovement/NBA_Player_Movement.json). 


## Get Schedule
Clicking the 'Get Schedule' button will insert the 2024-25 schedule and Upsert the 2025-26 schedule. A copy of the 24-25 schedule is stored in this repo and in your Documentation folder, [linked here](https://github.com/jakesjordan00/NBAdbToolbox/blob/master/Content/Documentation/2024%20Schedule.json).   
The 2025-26 schedule is pulled from the [NBA's endpoint](https://cdn.nba.com/static/json/staticData/scheduleLeagueV2_1.json).

# Library
The Library section is there to help new users get the hang of the data structure by demonstrating some basic joins with tangible, real-world examples, as well as providing some helpful resources like the [Data Dictionary](https://github.com/jakesjordan00/NBAdbToolbox/blob/master/Content/Documentation/NBAdb%20Toolbox%20Data%20Dictionary.pdf) and [ERD](https://raw.githubusercontent.com/jakesjordan00/NBAdbToolbox/refs/heads/master/Content/Documentation/ERD.png)

