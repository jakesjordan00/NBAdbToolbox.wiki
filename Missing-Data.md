Unfortunately, there are a handful of Games in which the NBA doesn't have any data for. Fortunately, we're talking about just _six_ games across 29 seasons. That's 6 games missing out of 36,702 or just .016%...Not bad!

## 1996
[29600332](https://www.nba.com/game/gsw-vs-sea-0029600332/play-by-play)
and [29600370](https://www.nba.com/game/dal-vs-sea-0029600370/play-by-play): Missing PlayByPlay and TeamBoxLineups
## 1998
[29800661](https://www.nba.com/game/njn-vs-det-0029800661): Missing PlayByPlay and TeamBoxLineups
## 2003
[20300778](https://www.nba.com/game/was-vs-noh-0020300778/play-by-play): Missing PlayByPlay and TeamBoxLineups
## 2006
[20600975](https://www.nba.com/game/bos-vs-dal-0020600975/play-by-play): Missing PlayByPlay
## 2007
[20700753](https://www.nba.com/game/lal-vs-cha-0020700753/play-by-play): Missing PlayByPlay

***
# 2019
The 2019 season is a weird one, not even referring to the stoppage...For whatever reason, a slew of games in this season don't have PlayByPlay data available at the expected endpoint. For example, here's the PlayByPlay endpoint for [21900193](https://cdn.nba.com/static/json/liveData/playbyplay/playbyplay_0021900193.json); It works just fine. Now if we try to go to [21900194](https://cdn.nba.com/static/json/liveData/playbyplay/playbyplay_0021900194.json)...Access Denied! Huh?

That said, we can thankfully access the PlayByPlay data via the data files, which were populated from the [PlayByPlay](https://www.nba.com/game/sas-vs-dal-0021900194/play-by-play) and [Boxscore](https://www.nba.com/game/sas-vs-dal-0021900194/box-score) data within the code for NBA's Game page. To my knowledge, there are 288 games such as these, all being from the 2019-2020 season, and all of which are accounted for. 

If you'd like to verify for yourself, here are those 288! [Missing 2019 Games.txt](https://github.com/user-attachments/files/21605093/Missing.2019.Games.txt)

