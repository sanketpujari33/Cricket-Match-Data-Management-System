# 🏏 Cricket Match Data Management System - Complete Documentation

## 🧩 Entity Relationship Overview

### Core Entities and Their Relationships

```
Country
├─> Team
│   ├─> Player
│   ├─> Coach
│   └─> Matches
├─> Arena
└─> Referee

League
├─> Tournament
├─> Season
├─> Match
│   ├─> Team (home/away)
│   │   ├─> Players (Lineups)
│   │   ├─> Coaches
|   |   |-> Venues (Matches, Weather, Pitch)
│   ├─> Arena
│   ├─> Referees
│   ├─> Odds <---- Bookmakers
│   ├─> TV Channels
│   ├─> Weather / Pitch
│   ├─> Media, News
├─> Standings
└─> Cup Bracket
```

### Entity Descriptions

| Entity               | Description                                                             | Key Relationships                                              |
| -------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------- |
| **Countries**        | Teams, players, referees, coaches, and arenas originate from countries. | Teams, Players, Leagues, Arenas, Matches, Referees, Coaches    |
| **Classes**          | Classification of matches (First Class, International, Club, U19).      | Matches, Leagues                                               |
| **Leagues**          | Recurring competitions (e.g., IPL, The Hundred).                        | Seasons, Tournaments, Matches                                  |
| **Tournaments**      | Single/multi-stage competition (Asia Cup, World Cup).                   | Matches, Seasons, Cup Bracket                                  |
| **Seasons**          | Timeframe for leagues or tournaments.                                   | Matches, Teams, Standings, Cup Brackets                        |
| **Cup Bracket**      | Knockout stages visualization.                                          | Matches, Standings, Results                                    |
| **Standings**        | Points table with team performance data.                                | Matches, Teams, Seasons                                        |
| **Teams**            | Main participants in every match.                                       | Players, Matches, Standings, Seasons, Odds                     |
| **Players**          | Members of teams with individual stats and media.                       | Lineups, Matches, Fantasy, Media, News                         |
| **Matches**          | Central, event connecting all entities.                                  | Format(matchType), Teams, Season, Tournament, Arena, Odds, Referees, etc. |
| **Odds**             | Betting data provided by Bookmakers.                                    | Bookmakers, Matches                                            |
| **Bookmakers**       | Provide betting odds and markets.                                       | Matches, Odds                                                  |
| **TV Channels**      | Broadcast info per region/language.                                     | Matches                                                        |
| **Coaches**          | Linked to teams and countries.                                          | Teams, visible in Match/Lineup                                 |
| **Referees/Umpires** | Manage and officiate matches.                                           | Matches, Countries                                             |
| **Arenas/Venues**    | Stadium and pitch information.                                          | Country, Matches, Weather, Pitch                               |
| **News**             | Articles about ongoing and past matches.                                | Matches, Players, Teams, Tournaments                           |
| **Media**            | Images, highlights, clips.                                              | Matches, Players, Teams, News                                  |


## 🏗️ Data Structure

### Primary Collections

#### 1. Matches Collection

```javascript
{
  matchId: "MATCH_001",
  title: "T20 England Women vs India Women",
  shortTitle: "EN-W vs IN-W",
  matchType: "T20",
  series: "Women's T20 Series",
  status: "upcoming", // "live", "completed", "cancelled"
  startDateTime: "2025-07-16T14:30:00Z",
  endDateTime: "2025-07-16T18:00:00Z",
  venue: {
    venueId: "VENUE_001",
    name: "The County Ground",
    city: "Worcester",
    country: "England",
    address: "New Road, Worcester, England",
    capacity: 5500,
    pitchType: "Grass"
  },
  weather: {
    condition: "Cloudy",
    temperature: "22°C",
    humidity: "65%",
    windSpeed: "15 km/h",
    rainProbability: "20%"
  },
  pitch: {
    condition: "Batting",
    goodFor: "Spinners",
    bounce: "Medium",
    wear: "Fresh"
  },
  teams: [
    {
      teamId: "TEAM_EN_W",
      name: "England Women",
      shortName: "EN-W",
      code: "EN-W",
      flag: "🏴󠁧󠁢󠁥󠁮󠁧󠁿",
      country: "England",
      color: "#FF0000",
      isHome: true
    },
    {
      teamId: "TEAM_IN_W",
      name: "India Women",
      shortName: "IN-W",
      code: "IN-W",
      flag: "🇮🇳",
      country: "India",
      color: "#FF8C00",
      isHome: false
    }
  ],
  recentPerformances: {
    "TEAM_EN_W": {
      last5Matches: ["W", "L", "W", "L", "W"],
      winsLast10: 6,
      lossesLast10: 4,
      avgScore: 165,
      avgWickets: 6.2
    },
    "TEAM_IN_W": {
      last5Matches: ["L", "W", "L", "W", "L"],
      winsLast10: 4,
      lossesLast10: 6,
      avgScore: 158,
      avgWickets: 6.8
    }
  },
  venueStats: {
    totalMatches: 25,
    team1Wins: 15,
    team2Wins: 10,
    avgFirstInningsScore: 231,
    avgSecondInningsScore: 180,
    highestScore: 240,
    avgMatchWon: {
      firstBatting: 38,
      secondBatting: 47,
      firstBattingPercentage: 44,
      secondBattingPercentage: 56
    }
  },
  toss: {
    winner: "TEAM_IN_W",
    decision: "bat", // "bat", "bowl"
    time: "2025-07-16T14:25:00Z"
  },
  result: {
    winner: "TEAM_IN_W",
    margin: "12 runs",
    resultText: "India Women won by 12 runs",
    winMethod: "runs", // "runs", "wickets", "tie", "no-result"
    matchPoints: {
      "TEAM_IN_W": 2,
      "TEAM_EN_W": 0
    }
  },
  officials: {
    umpires: [
      {
        umpireId: "UMP_001",
        name: "John Smith",
        role: "Field Umpire",
        country: "England"
      },
      {
        umpireId: "UMP_002",
        name: "Sarah Johnson",
        role: "Field Umpire",
        country: "Australia"
      }
    ],
    referee: {
      refereeId: "REF_001",
      name: "Mike Brown",
      country: "South Africa"
    }
  },
  broadcast: {
    tvChannels: [
      {
        channelId: "CH_001",
        name: "Sky Sports",
        region: "UK",
        language: "English"
      },
      {
        channelId: "CH_002",
        name: "Star Sports",
        region: "India",
        language: "Hindi"
      }
    ],
    streamingPlatforms: [
      {
        platformId: "ST_001",
        name: "Hotstar",
        region: "India",
        subscription: "Premium"
      }
    ]
  }
}
```

#### 2. Teams Collection

```javascript
{
  "matchId": "MATCH_001",
  "lastUpdated": "2025-07-16T17:45:00Z",
  "status": "completed",
  "matchStats": {
    "totalRuns": 342,
    "totalWickets": 14,
    "totalBalls": 240,
    "totalFours": 28,
    "totalSixes": 12,
    "totalExtras": 18,
    "totalWides": 8,
    "totalNoBalls": 3,
    "totalByes": 4,
    "totalLegByes": 3,
    "highestScore": 85,
    "bestBowlingFigures": "3/24",
    "mostRunsInOver": 18,
    "mostWicketsInOver": 2,
    "partnerships": [
      { "wicket": 1, "runs": 45, "balls": 32, "batsmen": ["PLAYER_001", "PLAYER_002"] },
      { "wicket": 2, "runs": 28, "balls": 22, "batsmen": ["PLAYER_002", "PLAYER_003"] }
    ]
  },
  "teamStats": {
    "TEAM_EN_W": {
      "innings": 2,
      "totalRuns": 165,
      "wickets": 7,
      "overs": 20.0,
      "balls": 120,
      "runRate": 8.25,
      "boundaries": 18,
      "fours": 15,
      "sixes": 3,
      "extras": 8,
      "wides": 5,
      "noBalls": 1,
      "byes": 1,
      "legByes": 1,
      "maidens": 0,
      "dotBalls": 45,
      "singles": 32,
      "doubles": 8,
      "triples": 2,
      "powerplayScore": 45,
      "powerplayWickets": 1,
      "middleOversScore": 78,
      "middleOversWickets": 4,
      "deathOversScore": 42,
      "deathOversWickets": 2,
      "fallOfWickets": [
        { "wicket": 1, "runs": 15, "over": 2.3, "batsman": "PLAYER_001" },
        { "wicket": 2, "runs": 45, "over": 6.2, "batsman": "PLAYER_002" }
      ]
    },
    "TEAM_IN_W": {
      "innings": 1,
      "totalRuns": 177,
      "wickets": 7,
      "overs": 19.2,
      "balls": 116,
      "runRate": 9.15,
      "boundaries": 22,
      "fours": 18,
      "sixes": 4,
      "extras": 10,
      "wides": 6,
      "noBalls": 2,
      "byes": 1,
      "legByes": 1,
      "maidens": 1,
      "dotBalls": 38,
      "singles": 28,
      "doubles": 12,
      "triples": 1,
      "powerplayScore": 52,
      "powerplayWickets": 2,
      "middleOversScore": 89,
      "middleOversWickets": 3,
      "deathOversScore": 36,
      "deathOversWickets": 2,
      "fallOfWickets": [
        { "wicket": 1, "runs": 28, "over": 4.1, "batsman": "PLAYER_101" },
        { "wicket": 2, "runs": 65, "over": 8.4, "batsman": "PLAYER_102" }
      ]
    }
  },
  "playerStats": {
    "PLAYER_001": {
      "batting": {
        "runs": 35,
        "balls": 28,
        "fours": 4,
        "sixes": 1,
        "strikeRate": 125.0,
        "dotBalls": 8,
        "dismissal": "caught",
        "bowlerOut": "PLAYER_201",
        "fielderOut": "PLAYER_202"
      },
      "bowling": null,
      "fielding": {
        "catches": 1,
        "stumpings": 0,
        "runOuts": 0,
        "droppedCatches": 0
      },
      "fantasyPoints": 58
    },
    "PLAYER_101": {
      "batting": {
        "runs": 45,
        "balls": 32,
        "fours": 6,
        "sixes": 1,
        "strikeRate": 140.6,
        "dotBalls": 12,
        "dismissal": "bowled",
        "bowlerOut": "PLAYER_001"
      },
      "bowling": null,
      "fielding": {
        "catches": 2,
        "stumpings": 1,
        "runOuts": 0,
        "droppedCatches": 0
      },
      "fantasyPoints": 78
    }
  },
  "overByOver": [
    {
      "over": 1,
      "team": "TEAM_IN_W",
      "runs": 8,
      "wickets": 0,
      "bowler": "PLAYER_005",
      "balls": [
        { "ball": 1, "runs": 1, "batsman": "PLAYER_101", "type": "single" },
        { "ball": 2, "runs": 4, "batsman": "PLAYER_102", "type": "four" },
        { "ball": 3, "runs": 0, "batsman": "PLAYER_102", "type": "dot" },
        { "ball": 4, "runs": 2, "batsman": "PLAYER_102", "type": "double" },
        { "ball": 5, "runs": 1, "batsman": "PLAYER_102", "type": "single" },
        { "ball": 6, "runs": 0, "batsman": "PLAYER_101", "type": "dot" }
      ]
    }
  ],
  "odds": {
    "matchId": "MATCH_001",
    "lastUpdated": "2025-07-16T14:25:00Z",
    "bookmakers": [
      {
        "bookmakerId": "BOOK_001",
        "name": "Bet365",
        "country": "UK",
        "markets": {
          "matchWinner": {
            "TEAM_EN_W": 1.85,
            "TEAM_IN_W": 1.95
          },
          "tossWinner": {
            "TEAM_EN_W": 1.90,
            "TEAM_IN_W": 1.90
          },
          "totalRuns": {
            "over": { "line": 315.5, "odds": 1.90 },
            "under": { "line": 315.5, "odds": 1.90 }
          },
          "topBatsman": {
            "PLAYER_001": 4.5,
            "PLAYER_101": 3.75,
            "PLAYER_102": 3.25,
            "PLAYER_003": 5.0
          },
          "topBowler": {
            "PLAYER_005": 3.2,
            "PLAYER_105": 2.8,
            "PLAYER_006": 4.1
          },
          "firstInningsRuns": {
            "over": { "line": 160.5, "odds": 1.85 },
            "under": { "line": 160.5, "odds": 1.95 }
          },
          "manOfTheMatch": {
            "PLAYER_101": 3.5,
            "PLAYER_102": 4.0,
            "PLAYER_003": 5.5
          }
        }
      },
      {
        "bookmakerId": "BOOK_002",
        "name": "FanDuel",
        "country": "USA",
        "markets": {
          "matchWinner": {
            "TEAM_EN_W": 1.80,
            "TEAM_IN_W": 2.00
          },
          "totalRuns": {
            "over": { "line": 315.5, "odds": 1.95 },
            "under": { "line": 315.5, "odds": 1.85 }
          }
        }
      }
    ],
    "premiumInsights": {
      "valueBlitzPicks": ["PLAYER_102", "PLAYER_005"],
      "upsetPotential": 25,
      "weatherImpact": "low",
      "pitchAdvantage": "batting",
      "headToHeadAdvantage": "TEAM_IN_W"
    }
  }
}

```



#### 4. Statistics Collection

```javascript
{
  matchId: "MATCH_001",
  lastUpdated: "2025-07-16T17:45:00Z",
  status: "completed",
  matchStats: {
    totalRuns: 342,
    totalWickets: 14,
    totalBalls: 240,
    totalFours: 28,
    totalSixes: 12,
    totalExtras: 18,
    totalWides: 8,
    totalNoBalls: 3,
    totalByes: 4,
    totalLegByes: 3,
    highestScore: 85,
    bestBowlingFigures: "3/24",
    mostRunsInOver: 18,
    mostWicketsInOver: 2,
    partnerships: [
      { wicket: 1, runs: 45, balls: 32, batsmen: ["PLAYER_001", "PLAYER_002"] },
      { wicket: 2, runs: 28, balls: 22, batsmen: ["PLAYER_002", "PLAYER_003"] }
    ]
  },
  teamStats: {
    "TEAM_EN_W": {
      innings: 2,
      totalRuns: 165,
      wickets: 7,
      overs: 20.0,
      balls: 120,
      runRate: 8.25,
      boundaries: 18,
      fours: 15,
      sixes: 3,
      extras: 8,
      wides: 5,
      noBalls: 1,
      byes: 1,
      legByes: 1,
      maidens: 0,
      dotBalls: 45,
      singles: 32,
      doubles: 8,
      triples: 2,
      powerplayScore: 45,
      powerplayWickets: 1,
      middleOversScore: 78,
      middleOversWickets: 4,
      deathOversScore: 42,
      deathOversWickets: 2,
      fallOfWickets: [
        { wicket: 1, runs: 15, over: 2.3, batsman: "PLAYER_001" },
        { wicket: 2, runs: 45, over: 6.2, batsman: "PLAYER_002" }
      ]
    },
    "TEAM_IN_W": {
      innings: 1,
      totalRuns: 177,
      wickets: 7,
      overs: 19.2,
      balls: 116,
      runRate: 9.15,
      boundaries: 22,
      fours: 18,
      sixes: 4,
      extras: 10,
      wides: 6,
      noBalls: 2,
      byes: 1,
      legByes: 1,
      maidens: 1,
      dotBalls: 38,
      singles: 28,
      doubles: 12,
      triples: 1,
      powerplayScore: 52,
      powerplayWickets: 2,
      middleOversScore: 89,
      middleOversWickets: 3,
      deathOversScore: 36,
      deathOversWickets: 2,
      fallOfWickets: [
        { wicket: 1, runs: 28, over: 4.1, batsman: "PLAYER_101" },
        { wicket: 2, runs: 65, over: 8.4, batsman: "PLAYER_102" }
      ]
    }
  },
  playerStats: {
    "PLAYER_001": {
      batting: {
        runs: 35,
        balls: 28,
        fours: 4,
        sixes: 1,
        strikeRate: 125.0,
        dotBalls: 8,
        dismissal: "caught",
        bowlerOut: "PLAYER_201",
        fielderOut: "PLAYER_202"
      },
      bowling: null,
      fielding: {
        catches: 1,
        stumpings: 0,
        runOuts: 0,
        droppedCatches: 0
      },
      fantasyPoints: 58
    },
    "PLAYER_101": {
      batting: {
        runs: 45,
        balls: 32,
        fours: 6,
        sixes: 1,
        strikeRate: 140.6,
        dotBalls: 12,
        dismissal: "bowled",
        bowlerOut: "PLAYER_001"
      },
      bowling: null,
      fielding: {
        catches: 2,
        stumpings: 1,
        runOuts: 0,
        droppedCatches: 0
      },
      fantasyPoints: 78
    }
  },
  overByOver: [
    {
      over: 1,
      team: "TEAM_IN_W",
      runs: 8,
      wickets: 0,
      bowler: "PLAYER_005",
      balls: [
        { ball: 1, runs: 1, batsman: "PLAYER_101", type: "single" },
        { ball: 2, runs: 4, batsman: "PLAYER_102", type: "four" },
        { ball: 3, runs: 0, batsman: "PLAYER_102", type: "dot" },
        { ball: 4, runs: 2, batsman: "PLAYER_102", type: "double" },
        { ball: 5, runs: 1, batsman: "PLAYER_102", type: "single" },
        { ball: 6, runs: 0, batsman: "PLAYER_101", type: "dot" }
      ]
    }
  ]
}
```

#### 5. Odds Collection

```javascript
{
  matchId: "MATCH_001",
  lastUpdated: "2025-07-16T14:25:00Z",
  bookmakers: [
    {
      bookmakerId: "BOOK_001",
      name: "Bet365",
      country: "UK",
      markets: {
        matchWinner: {
          "TEAM_EN_W": 1.85,
          "TEAM_IN_W": 1.95
        },
        tossWinner: {
          "TEAM_EN_W": 1.90,
          "TEAM_IN_W": 1.90
        },
        totalRuns: {
          over: { line: 315.5, odds: 1.90 },
          under: { line: 315.5, odds: 1.90 }
        },
        topBatsman: {
          "PLAYER_001": 4.50,
          "PLAYER_101": 3.75,
          "PLAYER_102": 3.25,
          "PLAYER_003": 5.00
        },
        topBowler: {
          "PLAYER_005": 3.20,
          "PLAYER_105": 2.80,
          "PLAYER_006": 4.10
        },
        firstInningsRuns: {
          over: { line: 160.5, odds: 1.85 },
          under: { line: 160.5, odds: 1.95 }
        },
        manOfTheMatch: {
          "PLAYER_101": 3.50,
          "PLAYER_102": 4.00,
          "PLAYER_003": 5.50
        }
      }
    },
    {
      bookmakerId: "BOOK_002",
      name: "FanDuel",
      country: "USA",
      markets: {
        matchWinner: {
          "TEAM_EN_W": 1.80,
          "TEAM_IN_W": 2.00
        },
        totalRuns: {
          over: { line: 315.5, odds: 1.95 },
          under: { line: 315.5, odds: 1.85 }
        }
      }
    }
  ],
  premiumInsights: {
    valueBlitzPicks: ["PLAYER_102", "PLAYER_005"],
    upsetPotential: 25,
    weatherImpact: "low",
    pitchAdvantage: "batting",
    headToHeadAdvantage: "TEAM_IN_W"
  }
}
```
