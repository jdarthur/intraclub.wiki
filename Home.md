## Intraclub is a neighborhood tennis tournament each summer in [Martin's Landing](https://martinslanding.org/)
This repository hosts a React/Golang/MongoDB web application used for team administration, league information / scores, and a live scoreboard during match day.

## Top-level types
- [Users](https://github.com/jdarthur/intraclub/wiki/User): people who play tennis, manage a team, or otherwise use the Intraclub web application
- [Season](https://github.com/jdarthur/intraclub/wiki/Season): tennis seasons composed of several Teams who compete for Playoff spots in order to win a league Championship
- Blurbs: Blog-style posts which summarize an event during a LeagueSeason
- Ratings: Rating structure to roughly sort Users in a LeagueSeason by skill level
- Formats: Set of Rating parings which will make up a Lineup during a given Week of a LeagueSeason
- Facilities: Locations at which LeagueSeasons are held
- Roles: Used to assign privileges to a particular `User`

## League-specific types
- Drafts: Assignment of Users to a Team before the commencement of a LeagueSeason
- Teams: Captained by a User during an individual LeagueSeason and composed of Players
- Weeks: Dates where Teams will face one another in six mixed-skill-level Matchups
- Matchups: Set of doubles matches between two Team's Lineups on a given Week
- Playoffs: Rules to determine which regular-season teams get to face off to become an intraclub Champion
- Champion: Team which wins the championship for a LeagueSeason

## Team-specific types
- Players: Users on a team who are assigned a Rating
- Lineups: List of pairs of Players used for the league's Format for this team in a given Matchup
- Availability: Weeks that a particular User on this team is available to play during a season

## Blurb-specific types
- Comments: Individual post by a User at some time, to a Blurb or in reply to another Comment
- Reactions: Emoji-reactions by a User to the Blurb or a particular Comment
- Photos: links to photo files for a particular Blurb 