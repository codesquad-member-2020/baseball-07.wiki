# Mock API

## Games

GET `/games` 
- 게임 리스트 요청
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games

```jsx
{
    "games": [
        {
            "id": 1,
            "homeTeam": {
                "id": 1,
                "name": "Twins"
            },
            "awayTeam": {
                "id": 2,
                "name": "Marvel"
            }
        },
        {
            "id": 2,
            "homeTeam": {
                "id": 3,
                "name": "Rockets"
            },
            "awayTeam": {
                "id": 4,
                "name": "Tigers"
            }
        }
    ]
}

```
GET `/games/{gameId}`
- 게임 입장 가능 확인
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games/1
```
{
     "homeTeamEmpty" : true,
     "homeTeam" : "Twins",
     "awayTeamEmpty": false,
     "awayTeam": "Marvel"
}
```
PATCH `/games/{gameId}/teams/{teamName}`
- 입장 요청 
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games/1/teams/Twins

```jsx
{
	result: "ok" | "fail"
}
```

POST `/games/{gameId}/teams/{teamName}`
- pitch 버튼 클릭 시 반환 api
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games/1/teams/Twins

```jsx
{
	// Pitch버튼 요청 시 결과
	"result": {
		"pitcher": {
			"name": "최동원",
			"pitchCount": 10
		},
		"hitter": {
			"name": "류현진",
			"order": 7,
			"batCount": 5,
			"hitCount": 1
		},
		"inning": 1,
		"turn": "top",
		// `pitchResult`필드는 out은 현재 볼을 던져서 나온 결과 
		"pitchResult": "ball" | "hit" | "strike" | "out",
		// `out`필드는 3strike면 true 아니면 false  
		"out": true | false,
	},
	"inningTotal": {
		"ball": 2,
		"strike": 1,
		"out": 1,
		"base": 3        //3루 까지 풀 베이스
	},
	"game": {
		"id": 1,
		"homeTeam": {
			"id": 1,
			"name": "Twins",
			"score": 1,
		},
		"awayTeam": {
			"id": 2,
			"name": "Marvel",
			"score": 5
		}
	}
}
```

GET `/games/{gameId}/teams/{teamName}`
- 게임에 입장 했을 때 최초 전체 데이터
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games/1/teams/Twins
```
{
	// 		최신순으로 정렬
	"pitchHistory": [
		{
                        "inning" : 1,
                        "turn" : "top",
			"hitter": "류현진",
			"hitterOrder": 3,
			"pitchResults": [
				"ball",
				"ball",
				"strike",
				"out"
			]
		},
		{
                        "inning" : 1,
                        "turn" : "top",
			"hitter": "이용대",
			"hitterOrder": 2,
			"pitchResults": [
				"ball",
				"ball",
				"strike",
				"ball",
				"ball"
			]
		},
		{
                        "inning" : 1,
                        "turn" : "top",
			"hitter": "아무개",
			"hitterOrder": 1,
			"pitchResults": [
				"strike",
				"strike",
				"strike",
				"out"
			]
		}
	],
	"inningTotal": {
		"ball": 2,
		"strike": 1,
		"out": 1,
		"base": 3        //3루 까지 풀 베이스
	},
	"game": {
		"id": 1,
		"homeTeam": {
			"id": 1,
			"name": "Twins",
			"score": 1,
		},
		"awayTeam": {
			"id": 2,
			"name": "Marvel",
			"score": 5
		}
	}
}
```

GET `/games/{gameId}/teams/{teamName}/inning/{inning}`
- 이닝별 타자 기록
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games/1/teams/Twins/inning/1
```
{
	"pitchHistory": [
		{
			"inning": 1,
			"turn": "top",
			"hitter": "류현진",
			"hitterOrder": 3,
			"pitchResults": [
				"ball",
				"ball",
				"strike",
				"out"
			]
		},
		{
			"inning": 1,
			"turn": "top",
			"hitter": "이용대",
			"hitterOrder": 2,
			"pitchResults": [
				"ball",
				"ball",
				"strike",
				"ball",
				"ball"
			]
		},
		{
			"inning": 1,
			"turn": "top",
			"hitter": "아무개",
			"hitterOrder": 1,
			"pitchResults": [
				"strike",
				"strike",
				"strike",
				"out"
			]
		}
	]
}
```

GET `/games/{gameId}/score`
- 이닝 별 점수 기록 
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games/1/score

```
{
	"homeTeam" : {
		"name": "Tigers"
		"result": [1,0,1,1,1,1,1]
	}, 
	"awayTeam": {
		"name": "Marvels"
		"result": [1,1,1,1,1,1,1]
	}
}

```

GET `/games/{gameId}/teams`
- 각 팀 타자 정보
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games/1/teams

```
{
	"homeTeam": [
		{
			"name": "김광진",
			"batCount": 10,
			"hitCount": 1,
			"outCount": 0,
			"average": 0.1
		},
		{
			"name": "이동규",
			"batCount": 10,
			"hitCount": 1,
			"outCount": 0,
			"average": 0.1
		},
		{
			"name": "아무개",
			"batCount": 10,
			"hitCount": 1,
			"outCount": 0,
			"average": 0.1
		},
	],
	"awayTeam": [
		{
			"name": "모카",
			"batCount": 10,
			"hitCount": 1,
			"outCount": 0,
			"average": 0.1
		},
		{
			"name": "엘리",
			"batCount": 10,
			"hitCount": 1,
			"outCount": 0,
			"average": 0.1
		},
		{
			"name": "델마",
			"batCount": 10,
			"hitCount": 1,
			"outCount": 0,
			"average": 0.1
		},
		{
			"name": "라임",
			"batCount": 10,
			"hitCount": 1,
			"outCount": 0,
			"average": 0.1
		},
	]
}
```
