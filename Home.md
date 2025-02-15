## Intraclub is a neighborhood tennis tournament each summer in [Martin's Landing](https://martinslanding.org/)
This repository hosts a React/Golang/MongoDB web application used for team administration, league information / scores, and a live scoreboard during match day.

## Top-level types
- Users: people who play tennis, manage a team, or otherwise use the Intraclub web application
- LeagueSeason: tennis seasons composed of several Teams who compete for Playoff spots in order to win a league championship
- Blurbs: Blog-style posts which summarize an event during a LeagueSeason
- Ratings: Rating structure to roughly sort Users in a LeagueSeason by skill level
- Facilities: Locations at which LeagueSeasons are held

## League-specific types
- Teams: Captained by a User during an individual LeagueSeason and composed of Players
- Players: Users who are assigned a Rating
- Weeks: Dates where Teams will face one another in six mixed-skill-level Matchups
- Availability: Weeks that a particular User is available to play during a season
- Pairings: Pairs of Players who will play an individual Matchup during a Week of the season
- Formats: Rating combinations used to determine which types of Pairings will make up a Lineup
- Lineups: Set of pairings used for a particular Format for one Team in a Matchup
- Matchups: Set of doubles matches between two Team's Lineups on a given Week
- Playoffs: Rules to determine which regular-season teams get to face off to become an intraclub Champion
- Champion: Team which wins the championship for a LeagueSeason


