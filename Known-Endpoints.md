This page will briefly cover any publicly available NBA endpoints I know of and attempt to explain any relevant information.

# Boxscore and PlayByPlay
Starting in the **2019-2020** Season, the NBA posts Boxscore and PlayByPlay data for _<b>almost*</b>_ every game, available via endpoint.
> Boxscore: [https://cdn.nba.com/static/json/liveData/boxscore/boxscore_00<b>_22400001_</b>.json](https://cdn.nba.com/static/json/liveData/boxscore/boxscore_0022400001.json)

> PlayByPlay: [https://cdn.nba.com/static/json/liveData/playbyplay/playbyplay_00<b>_22400001_</b>.json](https://cdn.nba.com/static/json/liveData/playbyplay/playbyplay_0022400001.json)

In the above links, note the bold and italicized number - that's our GameID value. If we want data for different game, all we need to do is change that number. I'll break down the GameID formatting below

## GameID formatting
Let's take that same game, 22400001. Our first number, 2 in this case, represents the Game Type. Below are the different Game Types I'm aware of:
* 1: Pre-Season: [https://cdn.nba.com/static/json/liveData/playbyplay/playbyplay_0012400001.json](https://cdn.nba.com/static/json/liveData/playbyplay/playbyplay_0012400001.json)
* 2: Regular Season: [https://cdn.nba.com/static/json/liveData/playbyplay/playbyplay_0022401230.json](https://cdn.nba.com/static/json/liveData/playbyplay/playbyplay_0022401230.json)
* 4: Postseason: [https://cdn.nba.com/static/json/liveData/boxscore/boxscore_0042400407.json](https://cdn.nba.com/static/json/liveData/boxscore/boxscore_0042400407.json) (2024 Finals G7)
* 5: Play-In: [https://cdn.nba.com/static/json/liveData/boxscore/boxscore_0052100121.json](https://cdn.nba.com/static/json/liveData/boxscore/boxscore_0052100121.json) (2021 Pat Bev celebration game)
* 6: NBA Cup Final: [https://cdn.nba.com/static/json/liveData/boxscore/boxscore_0062300001.json](https://cdn.nba.com/static/json/liveData/boxscore/boxscore_0062300001.json) (2023 Cup Final)

The second and third numbers represent the Season of the Game. In this example, 2**24**00001, our Season is 2024-2025. If our GameID was 2**96**00001, we'd be in the 1996-1997 season. 

# Playoff Endpoints
From what I've seen, these endpoints only contain useful data for the 2018 season and onwards.

Playoff Picture: https://stats.nba.com/stats/playoffbracket?LeagueID=00&SeasonYear=2024&State=0

Play-In Bracket: https://stats.nba.com/stats/playoffbracket?LeagueID=00&SeasonYear=2024&State=1

Playoff Bracket: https://stats.nba.com/stats/playoffbracket?LeagueID=00&SeasonYear=2024&State=2

# Schedule
Ongoing/Upcoming season: https://cdn.nba.com/static/json/staticData/scheduleLeagueV2_1.json

Last season: https://cdn.nba.com/static/json/staticData/scheduleLeagueV2_2.json

# Daily Lineups
Replacing the date value in the link will return the Lineups for all teams playing on that particular day.

https://stats.nba.com/js/data/leaders/00_daily_lineups_20241121.json

https://stats.nba.com/js/data/leaders/00_daily_lineups_20250421.json

# NBA Player Movement
All Player Trades, Signings and Waives

https://stats.nba.com/js/data/playermovement/NBA_Player_Movement.json


# Today's scoreboard
Shows Scores and game information about any games being played on current day

https://cdn.nba.com/static/json/liveData/scoreboard/todaysScoreboard_00.json

# Daily Game Broadcasters
Shows Broadcasters/Channels for any games being played on current day

https://cdn.nba.com/static/json/liveData/channels/v2/channels_00.json