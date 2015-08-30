Database things.

# playbyplay

Column | Description
-------| --------
season| Season of game. For the upcoming 2015-2016 season, this value would be 20152016.
gcode|20001-21230 for regular season. 30XXX for playoffs: round, series, game. This ID is assigned via NHL.com
refdate| number of days since January 1, 2001 (obsolete)
event| numbered event in the game. For each game, this resets to 1.
period| Period #. In regular season: 1-3 for Periods 1-3. Overtime is period 4. The shootout is period 5. In playoffs, 1OT is 4, 2OT is 5, etc.
seconds| time on the clock, in seconds. The start of the first period is 0. End of the third period is 3,600.
etype| Event classification. This will be one of the event types [here](linktobelow)
a1| away player 1
a2| away player 2
a3| away player 3
a4| away player 4
a5| away player 5
a6| away player 6
h1| home player 1
h2| home player 2
h3| home player 3
h4| home player 4
h5| home player 5
h6| home player 6
ev.team| which team is registered for the event.
ev.player.1|
ev.player.2|
ev.player.3|
distance|
type|
homezone|
xcoord|
ycoord|
awayteam|
hometeam|
home.score|
away.score|
event.length|
away.G|
home.G|
home.skaters|
away.skaters|
adjusted.distance|
shot.feature|
import.ies|
loc.section|
new.loc.section|
newxc|
newyc|
score.diff.cat|
subdistance|
Date|

## Event Types
etype | description| eteam |ev.player.1|ev.player.2|ev.player.3
------|--------
FAC|Faceoff| ? | Faceoff winner | Faceoff loser | -
HIT| Hit| ? | Hitter| Hittee | -
SHOT| Shot| Team taking shot | Player taking shot | - | -
STOP|
CHANGE|
BLOCK|
GIVE|
MISS|
GOAL|
TAKE|
PEND|
PENL|
SOC|
GOFF|