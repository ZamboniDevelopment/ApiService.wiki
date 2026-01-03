# NHL 10 API

Route prefix:
/nhl10/api

---

## Available Routes

GET /players  
GET /player/{gamertag}  
GET /games  
GET /game/{id}/reports  
GET /games/{id}/summary  
GET /leaderboard/{range}  
GET /stats/global  
GET /reports/latest  
GET /user/{id}/history  
GET /raw/games  
GET /raw/reports  

---

## GET /players

Returns a list of all unique player gamertags.

Cached using Redis.

Response:
```
[
  "PlayerOne",
  "PlayerTwo"
]
```
---

## GET /player/{gamertag}

Returns aggregated profile data for a player.

Response:
```
{
  "userId": 123,
  "playerName": "PlayerOne",
  "totalGames": 42,
  "totalGoals": 87
}
```
---

## GET /games

Returns a list of games with aggregated statistics.

Cached using Redis.

Response:
```
{
  "game_id": 1,
  "created_at": "2024-01-01T12:00:00Z",
  "players": 2,
  "totalGoals": 6,
  "avgFps": 59,
  "avgLatency": 40,
  "status": "Finished",
  "teams": [
    {
      "team_name": "Team A",
      "score": 3,
      "gamertag": "PlayerOne"
    }
  ]
}
```
---

## GET /game/{id}/reports

Returns all reports for a game.

Response:
```
{
  "gameId": 1,
  "reports": [
    {
      "user_id": 1,
      "gamertag": "PlayerOne",
      "score": 3
    }
  ]
}
```
---

## GET /games/{id}/summary

Returns summarized game data and winner.

Response:
```
{
  "game": {
    "gameId": 1,
    "homeTeam": "Team A",
    "awayTeam": "Team B",
    "homeScore": 3,
    "awayScore": 2
  },
  "reports": [],
  "winnerTeam": "Team A"
}
```
---

## GET /leaderboard/{range}

Range: day/week/month

Returns leaderboard data for a time range.

Cached using Redis.

Response:
```
{
  "gamertag": "PlayerOne",
  "totalGoals": 25,
  "gamesPlayed": 10,
  "rank": 1
}
```
---

## GET /stats/global

Returns global statistics.

Response:
```
{
  "totalGames": 120,
  "totalReports": 240,
  "totalPlayers": 87
}
```
---

## GET /reports/latest?limit=50

Returns latest reports.

Limit range: 1–500

---

## GET /user/{id}/history

Returns user history with opponent data.

Response:
```
{
  "game_id": 1,
  "score": 3,
  "opponent": "OtherPlayer",
  "opponent_team": "Team B"
}
```

---

## RAW Endpoints

Returns raw db rows

GET /raw/games  
GET /raw/reports  