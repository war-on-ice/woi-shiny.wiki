WAR On Ice Site Map
================
Players
-------
- __Player Dashboard__: An overview of a player. Basic biographical info. Last "x" games played & game links/stats. Current status. Transactions view. Contracts. Statistics like [current player statistics app](http://war-on-ice.com/playerseason.html) would be linked from here. Player/goaltender hextally links/preview. Statistical comparables, Salary comparables. Other visual/summary info with links to get details.
- __Skater Comparison__: Like [current player comparisons app](http://war-on-ice.com/playertable.html).
    - [ ] Graphical View: d3.js-ify the bubble charts
    - Tabular View: Data table
- __Skater Hextally__: Like [current skater hextally app](http://war-on-ice.com/hexplayers.html). If we're looking for inspiration [this site for the NBA](http://peterbeshai.com/buckets/app/#/leagueView/2014?l_countMin=20&l_stat=pps&l_colors=five&t_colors=five&teams=true) is super cool, although a bit of information overload. Maybe a "simple" version and then this for later.
    - [ ] Update [icerink](https://github.com/war-on-ice/icerink) to divide rink into hexagons for hextally use.
    - [ ] Create plot mechanism for hextallys
- __Goaltender Comparison__: Like [current goaltender comparisons app](http://war-on-ice.com/goalietable.html). 
    - Graphical View: Use bubble chart library.
    - Tabular View: Data table
- __Goaltender Hextally__: Like [current skater hextally app](http://war-on-ice.com/hexplayers.html).
	- See above for Skater Hextally.
- __Wins Above Replacement__: Like [current WAR app](http://war-on-ice.com/WARboard.html). Will also fold these numbers into base player metrics. This would be more of an illustration of the calculation?
	- To start, just the data tables and maybe some easier filtering. Eventually, we should try to make this a better tool for explaining the components of WAR, etc.
- __Statistical Similarity Calculator__: For @MannyElk's [similarity scores calculator](http://war-on-ice.com/similarity-scores.html). (Or this could go in Labs)
- __Bombay Ratings__: For @MannyElk's [bombay ratings](http://war-on-ice.com/bombay-scores.html). (Or this could go in Labs)

Teams
------
- __Individual Team Dashboard__: Overview of a team. Current roster with links to player profiles. Last "x" games, Next "x" games, with basic stats Cap situation. Stat preview, with link to detailed information in app like [Team Statistics](http://war-on-ice.com/teambygame.html)
- __Team Hextally__: Like [current team hextally app](http://war-on-ice.com/hexteams.html). Ability to select multiple teams and see results.
	- See above, Player Hextally.
- __Team Standings__: Like [current team standings app](http://war-on-ice.com/standings.html). These are "enhanced" because we have the standsings in various "point scenarios" -- 3-point system, No loser point, Ending in a tie. It would be cool to have a better visual for the current season -- construct playoff picture, etc.
	- Can start as data table. Should add some filters.
- __Team Comparison__: Like [current team comparisons app](http://war-on-ice.com/teamtable.html). 
    - See Team Comparison

Games
------
- __Game Table__: [This](http://war-on-ice.com/gametable.html) is just a viewing of all games, to get to each game page. It would be neat to make this easy to search, perhaps even a calendar view or something (just an idea). 
- __Game Report__: Like [this](http://war-on-ice.com/game1.html?seasongcode=2014201530416) for a single game. Lots of things need updating here...
	- [ ] d3.js-ify the Scoring Chances/Shot Attempts Charts -- Make flexible so we could use for other metrics.
	- [ ] d3.js-ify the Shift Charts -- Maybe we can use @datarink's ones or use that as a starting plate?
	- [ ] d3.js-ify the Win Probability Chart -- Do Win probability data generation either in R or Python.
- __Series Summary__:  Like [this](http://war-on-ice.com/series.html). This is basically the game report, sans the winning probability, so we might be able to combine this and Game Report.
	- Same plots required as above.

Off-Ice (Cap/Transactions)
-----
- __Cap Home__: Summary page -- signings, transactions, get to all team cap pages.
- __Team Payrolls Summary__: Page like the "Quick Look: Team Payrolls" [here](http://war-on-ice.com/cap/). Have filter for season (default to current).
- __Team Cap Pages__: The team cap page, like [this](http://war-on-ice.com/cap/BUF.html). Create filters for viewing salary or cap. Have "effective cap" somewhere near the top.
	- [ ] Create app with ability to view cap at present & for past seasons.
- __Dead Money Pages__: Summary pages with details on all current retained salary, buyouts on the books, etc.
- __Transactions__: Searchable transactions. Summarize as necessary. Example, group trades together, be able to go to player/team pages, etc.
- __Buyout and Recapture Calculator__: Like [this](http://war-on-ice.com/buyout.html).
	- [ ] Need to re-write this in Flask.
- __Salary Comparables__: Create salary comparables page. Give option to adjust AAV to year of contract.
	- [ ] Needs to be created.
- __CBA FAQ__: Like [this](http://blog.war-on-ice.com/salary-cap-faq/).

Labs
------
- __Pulling the Goalie__: Like [current app](http://war-on-ice.com/pull-the-goalie.html). 
- __Bench Assists & Gordie Howe Hat Tricks__: Like [current app](http://war-on-ice.com/bench-assists.html). There might be a better place for stuff like this, I don't know. 
- __dCorsi and dFenwick__: For @SteveBurtch's dCorsi/dFenwick [app](http://war-on-ice.com/burtch-dcorsi.html). 

Blog
------
For posting about new features, how-to stat articles, announcements, etc.