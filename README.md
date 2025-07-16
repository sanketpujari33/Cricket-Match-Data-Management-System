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
|   |   |-> Venues
│   ├─> Arena
│   ├─> Referees
│   ├─> TV Channels
│   ├─> Weather / Pitch
│   ├─> News
├─> Standings
└─> Cup Bracket
```

### Entity Descriptions

| Entity               | Description                                                                           | Key Relationships                                                       |
| -------------------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | --- |
| **Countries**        | Every Team, Player, Coach, Referee, Arena belongs to a Country                        | Teams, Players, Leagues, Arenas, Matches, Referees, Coaches             |
| **Classes**          | Optional classification like divisions/levels (First Class, International, Club, U19) | Matches, Leagues                                                        |
| **Leagues**          | Recurring competitions (IPL, The Hundred)                                             | Seasons, Tournaments, Matches                                           |
| **Tournaments**      | Standalone or part of League (Asia Cup, World Cup)                                    | Matches, Seasons, Cup Bracket                                           |
| **Seasons**          | Time period for Tournament/League                                                     | Matches, Teams, Standings, Cup Brackets                                 |
| **Cup Bracket**      | Knockout stage visualization                                                          | Matches, Standings, Results                                             |
| **Standings**        | Team performance table (Wins, Losses, Points, NRR)                                    | Matches, Teams, Seasons                                                 |
| **Teams**            | Central entity in every Match                                                         | Players, Matches, Standings, Seasons, News                              |
| **Matches**          | Core entity connecting all others                                                     | Format(T20, T10, etc.) Teams, Season, Tournament, Arena, Referees, etc. |     |
| **TV Channels**      | Broadcasts Matches                                                                    | Matches                                                                 |
| **Coaches**          | Assigned to Team                                                                      | Team, Country, visible in Match/Lineup                                  |
| **Referees/Umpires** | Assigned to Matches                                                                   | Country, Matches                                                        |
| **Arenas/Venues**    | Physical location of Matches                                                          | Country, Match, Weather, Pitch Condition                                |
| **News**             | Articles about Matches, Players, Teams                                                | Match, Team, Player, Tournament                                         |
| **Media**            | Images, videos, highlights                                                            | Matches, Players, Teams, News                                           |

---

## 🏗️ Data Structure

### Primary Collections

```javascript
{
  "matches": [
    {
      "matchId": "MATCH_001",
      "title": "T20 England Women vs India Women",
      "shortTitle": "EN-W vs IN-W",
      "matchType": "T20",
      "series": "Women's T20 Series",
      "status": "upcoming", // "live", "completed", "cancelled"
      "startDateTime": "2025-07-16T14:30:00Z",
      "endDateTime": "2025-07-16T18:00:00Z",
      "venue": {
        "name": "The County Ground",
        "city": "Worcester",
        "country": "England",
        "address": "New Road, Worcester (New Road, England)"
      },
      "weather": {
        "condition": "Cloudy",
        "temperature": "22°C",
        "humidity": "65%",
        "windSpeed": "15 km/h"
      },
      "pitch": {
        "condition": "Batting",
        "goodFor": "Spinners"
      },
      "teams": [
        {
          "teamId": "TEAM_EN_W",
          "name": "England Women",
          "shortName": "EN-W",
          "code": "EN-W",
          "flag": "🏴󠁧󠁢󠁥󠁮󠁧󠁿",
          "country": "England",
          "color": "#FF0000",
          "isHome": true
        },
        {
          "teamId": "TEAM_IN_W",
          "name": "India Women",
          "shortName": "IN-W",
          "code": "IN-W",
          "flag": "🇮🇳",
          "country": "India",
          "color": "#FF8C00",
          "isHome": false
        }
      ],
      "recentPerformances": {
        "TEAM_EN_W": {
          "last5Matches": ["W", "L", "W", "L", "W"],
          "winsLast10": 6,
          "lossesLast10": 4
        },
        "TEAM_IN_W": {
          "last5Matches": ["L", "W", "L", "W", "L"],
          "winsLast10": 4,
          "lossesLast10": 6
        }
      },
      "venueStats": {
        "totalMatches": 25,
        "team1Wins": 15,
        "team2Wins": 10,
        "avgFirstInningsScore": 231,
        "avgSecondInningsScore": 180,
        "highestScore": 240,
        "avgMatchWon": {
          "firstBatting": 38,
          "secondBatting": 47,
          "firstBattingPercentage": 44,
          "secondBattingPercentage": 56
        }
      },
      "toss": {
        "winner": null,
        "decision": null // "bat", "bowl"
      },
      "result": {
        "winner": null,
        "margin": null,
        "resultText": null
      }
    }
  ],
  "teams": [
    {
      "teamId": "TEAM_EN_W",
      "name": "England Women",
      "shortName": "EN-W",
      "code": "EN-W",
      "flag": "🏴󠁧󠁢󠁥󠁮󠁧󠁿",
      "country": "England",
      "color": "#FF0000",
      "squad": [
        {
          "playerId": "PLAYER_001",
          "name": "S Smale",
          "role": "WK",
          "battingStyle": "Right-handed",
          "bowlingStyle": "Right-arm medium",
          "isPlaying11": true,
          "isCaptain": false,
          "isWicketKeeper": true,
          "points": 143,
          "selectionPercentage": 89.58,
          "credits": 9.5,
          "averagePoints": 8.2,
          "recentForm": [15, 8, 12, 6, 20],
          "stats": {
            "matches": 45,
            "runs": 1250,
            "average": 32.5,
            "strikeRate": 125.6,
            "wickets": 0,
            "economyRate": 0,
            "catches": 25,
            "stumpings": 8
          }
        },
        {
          "playerId": "PLAYER_002",
          "name": "B Heath",
          "role": "WK",
          "battingStyle": "Left-handed",
          "bowlingStyle": "Right-arm off-spin",
          "isPlaying11": true,
          "isCaptain": false,
          "isWicketKeeper": true,
          "points": 89,
          "selectionPercentage": 23.9,
          "credits": 8.0,
          "averagePoints": 6.8,
          "recentForm": [12, 4, 8, 15, 6],
          "stats": {
            "matches": 32,
            "runs": 890,
            "average": 28.7,
            "strikeRate": 118.5,
            "wickets": 5,
            "economyRate": 7.2,
            "catches": 18,
            "stumpings": 3
          }
        },
        {
          "playerId": "PLAYER_003",
          "name": "D Perrin",
          "role": "BAT",
          "battingStyle": "Right-handed",
          "bowlingStyle": "Right-arm medium",
          "isPlaying11": true,
          "isCaptain": false,
          "isWicketKeeper": false,
          "points": 46,
          "selectionPercentage": 21.35,
          "credits": 7.5,
          "averagePoints": 5.2,
          "recentForm": [8, 12, 3, 7, 11],
          "stats": {
            "matches": 28,
            "runs": 756,
            "average": 27.0,
            "strikeRate": 115.2,
            "wickets": 2,
            "economyRate": 8.5,
            "catches": 12,
            "stumpings": 0
          }
        }
      ]
    },
    {
      "teamId": "TEAM_IN_W",
      "name": "India Women",
      "shortName": "IN-W",
      "code": "IN-W",
      "flag": "🇮🇳",
      "country": "India",
      "color": "#FF8C00",
      "squad": [
        {
          "playerId": "PLAYER_101",
          "name": "R Ghosh",
          "role": "WK",
          "battingStyle": "Right-handed",
          "bowlingStyle": "Right-arm medium",
          "isPlaying11": true,
          "isCaptain": false,
          "isWicketKeeper": true,
          "points": 177,
          "selectionPercentage": 87.59,
          "credits": 9.0,
          "averagePoints": 9.8,
          "recentForm": [18, 12, 15, 8, 22],
          "stats": {
            "matches": 52,
            "runs": 1456,
            "average": 35.2,
            "strikeRate": 128.4,
            "wickets": 0,
            "economyRate": 0,
            "catches": 32,
            "stumpings": 12
          }
        },
        {
          "playerId": "PLAYER_102",
          "name": "S Mandhana",
          "role": "BAT",
          "battingStyle": "Left-handed",
          "bowlingStyle": "Right-arm medium",
          "isPlaying11": true,
          "isCaptain": true,
          "isWicketKeeper": false,
          "points": 371,
          "selectionPercentage": 89.24,
          "credits": 10.5,
          "averagePoints": 12.5,
          "recentForm": [25, 18, 30, 12, 35],
          "stats": {
            "matches": 68,
            "runs": 2456,
            "average": 42.8,
            "strikeRate": 135.6,
            "wickets": 3,
            "economyRate": 7.8,
            "catches": 25,
            "stumpings": 0
          }
        }
      ]
    }
  ],
  "contests": [
    {
      "contestId": "CONTEST_001",
      "matchId": "MATCH_001",
      "title": "Mega Contest",
      "entryFee": 100,
      "totalPrize": 50000,
      "maxParticipants": 1000,
      "currentParticipants": 756,
      "contestType": "public",
      "status": "open", // "closed", "live", "completed"
      "startTime": "2025-07-16T14:00:00Z",
      "endTime": "2025-07-16T14:30:00Z",
      "winnerCount": 250,
      "prizeDistribution": [
        {
          "rank": 1,
          "prize": 10000
        },
        {
          "rank": 2,
          "prize": 5000
        },
        {
          "rankRange": "3-10",
          "prize": 1000
        }
      ],
      "rules": {
        "bestPerformersCount": 7,
        "badPerformersCount": 4,
        "shockPenalty": -10,
        "correctPredictionBonus": 50,
        "maxTeamFromSingleSide": 7
      }
    }
  ],
  "userTeams": [
    {
      "userTeamId": "USER_TEAM_001",
      "userId": "USER_001",
      "contestId": "CONTEST_001",
      "matchId": "MATCH_001",
      "teamName": "My Dream Team",
      "predictedWinner": "TEAM_EN_W",
      "bestPerformers": [
        "PLAYER_001",
        "PLAYER_002",
        "PLAYER_003",
        "PLAYER_004",
        "PLAYER_005",
        "PLAYER_006",
        "PLAYER_007"
      ],
      "badPerformers": ["PLAYER_101", "PLAYER_102", "PLAYER_103", "PLAYER_104"],
      "totalCredits": 100,
      "substitutes": ["PLAYER_008", "PLAYER_109"],
      "createdAt": "2025-07-16T12:00:00Z",
      "lastUpdated": "2025-07-16T13:30:00Z"
    }
  ],
  "scoring": {
    "cricket": {
      "batting": {
        "run": 1,
        "four": 1,
        "six": 2,
        "fifty": 8,
        "hundred": 16,
        "duck": -2,
        "strikeRateBonus": {
          "above150": 6,
          "130to150": 4,
          "120to130": 2
        }
      },
      "bowling": {
        "wicket": 25,
        "maiden": 12,
        "threeWickets": 8,
        "fourWickets": 16,
        "fiveWickets": 32,
        "economyRateBonus": {
          "below5": 6,
          "5to7": 4,
          "7to9": 2
        }
      },
      "fielding": {
        "catch": 8,
        "stumping": 12,
        "runOut": 12,
        "directHit": 16
      },
      "shock": {
        "bestPerformerFail": -10,
        "badPerformerSuccess": -15,
        "wrongWinnerPrediction": -25
      }
    }
  },
  "leaderboard": [
    {
      "rank": 1,
      "userId": "USER_001",
      "userTeamId": "USER_TEAM_001",
      "teamName": "My Dream Team",
      "totalPoints": 456,
      "shockPenalties": -20,
      "netPoints": 436,
      "correctPrediction": true,
      "bestPerformersPoints": 280,
      "badPerformersPoints": 45,
      "shockDetails": [
        {
          "playerId": "PLAYER_101",
          "playerName": "R Ghosh",
          "type": "badPerformerSuccess",
          "points": -15,
          "reason": "Selected as bad performer but scored 45 runs"
        }
      ]
    }
  ],
  "statistics": {
    "matchStats": {
      "totalRuns": 342,
      "totalWickets": 14,
      "totalFours": 28,
      "totalSixes": 12,
      "highestScore": 85,
      "bestBowlingFigures": "3/24"
    },
    "teamStats": {
      "TEAM_EN_W": {
        "totalRuns": 165,
        "wickets": 7,
        "overs": 20,
        "runRate": 8.25,
        "boundaries": 18
      },
      "TEAM_IN_W": {
        "totalRuns": 177,
        "wickets": 7,
        "overs": 19.2,
        "runRate": 9.15,
        "boundaries": 22
      }
    }
  }
}

```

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
  teamId: "TEAM_EN_W",
  name: "England Women",
  shortName: "EN-W",
  code: "EN-W",
  flag: "🏴󠁧󠁢󠁥󠁮󠁧󠁿",
  country: "England",
  color: "#FF0000",
  logo: "https://example.com/england-logo.png",
  founded: "1973",
  homeGround: "Lord's",
  captain: "PLAYER_003",
  coach: "COACH_001",
  squad: [
    {
      playerId: "PLAYER_001",
      name: "Sarah Smale",
      fullName: "Sarah Louise Smale",
      role: "WK", // WK, BAT, BOWL, AR (All-rounder)
      battingStyle: "Right-handed",
      bowlingStyle: "Right-arm medium",
      isPlaying11: true,
      isCaptain: false,
      isWicketKeeper: true,
      isViceCaptain: false,
      jerseyNumber: 1,
      age: 28,
      dateOfBirth: "1997-03-15",
      birthPlace: "London, England",
      height: "165 cm",
      weight: "60 kg",
      debut: {
        international: "2019-07-12",
        t20: "2019-07-12",
        odi: "2019-08-15"
      },
      fantasyData: {
        points: 143,
        selectionPercentage: 89.58,
        credits: 9.5,
        averagePoints: 8.2,
        recentForm: [15, 8, 12, 6, 20],
        dreamTeamCount: 1245,
        captaincy: 15.6
      },
      stats: {
        t20: {
          matches: 45,
          innings: 42,
          runs: 1250,
          notOut: 8,
          highestScore: 89,
          average: 32.5,
          strikeRate: 125.6,
          centuries: 0,
          fifties: 8,
          fours: 125,
          sixes: 28,
          wickets: 0,
          economyRate: 0,
          catches: 25,
          stumpings: 8,
          runOuts: 3
        },
        odi: {
          matches: 32,
          innings: 30,
          runs: 1156,
          notOut: 5,
          highestScore: 95,
          average: 46.24,
          strikeRate: 89.2,
          centuries: 0,
          fifties: 9,
          fours: 98,
          sixes: 12,
          wickets: 0,
          economyRate: 0,
          catches: 18,
          stumpings: 12,
          runOuts: 2
        }
      },
      currentForm: {
        last5Matches: [
          { matchId: "MATCH_995", runs: 15, balls: 12, wickets: 0 },
          { matchId: "MATCH_996", runs: 8, balls: 8, wickets: 0 },
          { matchId: "MATCH_997", runs: 12, balls: 10, wickets: 0 },
          { matchId: "MATCH_998", runs: 6, balls: 6, wickets: 0 },
          { matchId: "MATCH_999", runs: 20, balls: 15, wickets: 0 }
        ],
        trending: "up", // "up", "down", "stable"
        confidence: 8.2
      }]
      OneOnOne10Matches: [
          { matchId: "MATCH_995", runs: 15, balls: 12, wickets:0 },
          { matchId: "MATCH_996", runs: 8, balls: 8, wickets: 0 },
          { matchId: "MATCH_997", runs: 12, balls: 10, wickets:0 },
          { matchId: "MATCH_998", runs: 6, balls: 6, wickets: 0 },
          { matchId: "MATCH_999", runs: 20, balls: 15, wickets: 0 }
           { matchId: "MATCH_995", runs: 15, balls: 12, wickets: 0 },
          { matchId: "MATCH_996", runs: 8, balls: 8, wickets: 0 },
          { matchId: "MATCH_997", runs: 12, balls: 10, wickets: 0 },
          { matchId: "MATCH_998", runs: 6, balls: 6, wickets: 0 },
          { matchId: "MATCH_999", runs: 20, balls: 15, wickets: 0 }
      ]
          trending: "up", // "up", "down", "stable"
        confidence: 8.2,
}
      injuries: [],
      availability: "available" // "available", "injured", "suspended", "unavailable"
    },
    {
      playerId: "PLAYER_002",
      name: "Bess Heath",
      fullName: "Bess Louise Heath",
      role: "WK",
      battingStyle: "Left-handed",
      bowlingStyle: "Right-arm off-spin",
      isPlaying11: false,
      isCaptain: false,
      isWicketKeeper: true,
      isViceCaptain: false,
      jerseyNumber: 12,
      age: 25,
      dateOfBirth: "1999-11-22",
      birthPlace: "Birmingham, England",
      height: "160 cm",
      weight: "58 kg",
      debut: {
        international: "2021-05-18",
        t20: "2021-05-18",
        odi: "2021-06-20"
      },
      fantasyData: {
        points: 89,
        selectionPercentage: 23.9,
        credits: 8.0,
        averagePoints: 6.8,
        recentForm: [12, 4, 8, 15, 6],
        dreamTeamCount: 456,
        captaincy: 3.2
      },
      stats: {
        t20: {
          matches: 32,
          innings: 28,
          runs: 890,
          notOut: 6,
          highestScore: 65,
          average: 28.7,
          strikeRate: 118.5,
          centuries: 0,
          fifties: 4,
          fours: 78,
          sixes: 18,
          wickets: 5,
          economyRate: 7.2,
          catches: 18,
          stumpings: 3,
          runOuts: 2
        }
      },
             currentForm: {
        last5Matches: [
          { matchId: "MATCH_995", runs: 15, balls: 12, wickets: 0 },
          { matchId: "MATCH_996", runs: 8, balls: 8, wickets: 0 },
          { matchId: "MATCH_997", runs: 12, balls: 10, wickets: 0 },
          { matchId: "MATCH_998", runs: 6, balls: 6, wickets: 0 },
          { matchId: "MATCH_999", runs: 20, balls: 15, wickets: 0 }
        ],
        trending: "up", // "up", "down", "stable"
        confidence: 8.2
      }]
      OneOnOne10Matches: [
          { matchId: "MATCH_995", runs: 15, balls: 12, wickets:0 },
          { matchId: "MATCH_996", runs: 8, balls: 8, wickets: 0 },
          { matchId: "MATCH_997", runs: 12, balls: 10, wickets:0 },
          { matchId: "MATCH_998", runs: 6, balls: 6, wickets: 0 },
          { matchId: "MATCH_999", runs: 20, balls: 15, wickets: 0 }
           { matchId: "MATCH_995", runs: 15, balls: 12, wickets: 0 },
          { matchId: "MATCH_996", runs: 8, balls: 8, wickets: 0 },
          { matchId: "MATCH_997", runs: 12, balls: 10, wickets: 0 },
          { matchId: "MATCH_998", runs: 6, balls: 6, wickets: 0 },
          { matchId: "MATCH_999", runs: 20, balls: 15, wickets: 0 }
      ]
          trending: "up", // "up", "down", "stable"
        confidence: 8.2,
},
      playerId: "PLAYER_003",
      name: "Danni Perrin",
      fullName: "Danielle Marie Perrin",
      role: "BAT",
      battingStyle: "Right-handed",
      bowlingStyle: "Right-arm medium",
      isPlaying11: true,
      isCaptain: true,
      isWicketKeeper: false,
      isViceCaptain: false,
      jerseyNumber: 8,
      age: 30,
      dateOfBirth: "1995-01-08",
      birthPlace: "Manchester, England",
      height: "170 cm",
      weight: "65 kg",
      debut: {
        international: "2017-04-12",
        t20: "2017-04-12",
        odi: "2017-05-15"
      },
      fantasyData: {
        points: 246,
        selectionPercentage: 78.35,
        credits: 10.5,
        averagePoints: 12.2,
        recentForm: [28, 12, 33, 7, 41],
        dreamTeamCount: 2156,
        captaincy: 25.8
      },
      stats: {
        t20: {
          matches: 65,
          innings: 62,
          runs: 1890,
          notOut: 12,
          highestScore: 98,
          average: 37.8,
          strikeRate: 132.2,
          centuries: 0,
          fifties: 12,
          fours: 185,
          sixes: 45,
          wickets: 8,
          economyRate: 8.5,
          catches: 25,
          stumpings: 0,
          runOuts: 5
        }
      },
       currentForm: {
        last5Matches: [
          { matchId: "MATCH_995", runs: 15, balls: 12, wickets: 0 },
          { matchId: "MATCH_996", runs: 8, balls: 8, wickets: 0 },
          { matchId: "MATCH_997", runs: 12, balls: 10, wickets: 0 },
          { matchId: "MATCH_998", runs: 6, balls: 6, wickets: 0 },
          { matchId: "MATCH_999", runs: 20, balls: 15, wickets: 0 }
        ],
        trending: "up", // "up", "down", "stable"
        confidence: 8.2
      }]
      OneOnOne10Matches: [
          { matchId: "MATCH_995", runs: 15, balls: 12, wickets:0 },
          { matchId: "MATCH_996", runs: 8, balls: 8, wickets: 0 },
          { matchId: "MATCH_997", runs: 12, balls: 10, wickets:0 },
          { matchId: "MATCH_998", runs: 6, balls: 6, wickets: 0 },
          { matchId: "MATCH_999", runs: 20, balls: 15, wickets: 0 }
           { matchId: "MATCH_995", runs: 15, balls: 12, wickets: 0 },
          { matchId: "MATCH_996", runs: 8, balls: 8, wickets: 0 },
          { matchId: "MATCH_997", runs: 12, balls: 10, wickets: 0 },
          { matchId: "MATCH_998", runs: 6, balls: 6, wickets: 0 },
          { matchId: "MATCH_999", runs: 20, balls: 15, wickets: 0 }
      ]
          trending: "up", // "up", "down", "stable"
        confidence: 8.2,
}
  ],
  teamStats: {
    t20: {
      matchesPlayed: 125,
      won: 78,
      lost: 45,
      tied: 2,
      winPercentage: 62.4,
      avgScore: 156.8,
      avgWickets: 6.2,
      highestScore: 195,
      lowestScore: 89,
      avgRunRate: 7.84
    },
    odi: {
      matchesPlayed: 98,
      won: 65,
      lost: 30,
      tied: 1,
      noResult: 2,
      winPercentage: 66.3,
      avgScore: 245.6,
      avgWickets: 7.1,
      highestScore: 312,
      lowestScore: 125,
      avgRunRate: 4.91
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
