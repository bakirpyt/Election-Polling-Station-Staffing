# Election-Polling-Station-Staffing

A relational database project for managing election polling stations.

EPSS models elections, polling station buildings and rooms, voter registrations,
polling officials and their training, security posts, voter turnout, and
incidents reported on election day, all in a single schema.

## Database Schema

![ER Diagram](EPSS-erDiagram.svg)

## Main Entities

- **Election**, **Building**, **Room**, **PollingStation**: where and when voting takes place
- **Voter**: voters registered at a polling station
- **Official**, **Duty**, **TrainingModule**: who works at each station and their training results
- **SecurityPost**: security staffing at buildings
- **Turnout**: ballots cast and invalid ballots per station and election
- **Incident**: issues reported during an election and whether they were resolved
