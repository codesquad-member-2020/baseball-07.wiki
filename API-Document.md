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
            "home_team": {
                "id": 1,
                "name": "Twins"
            },
            "away_team": {
                "id": 2,
                "name": "Marvel"
            }
        },
        {
            "id": 2,
            "home_team": {
                "id": 3,
                "name": "Rockets"
            },
            "away_team": {
                "id": 4,
                "name": "Tigers"
            }
        }
    ]
}

```
GET `/games/1`
- 게임 입장 가능 확인
```
{
     "homeTeamEmpty" : true,
     "homeTeam" : "Twins",
     "awayTeamEmpty": false,
     "awayTeam": "Marvel"
}
```
PATCH `/games/1/{teamName}`
- 입장 요청 
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games/1/Twins

```jsx
{
	result: "ok" | "fail"
}
```

POST `/games/1/{teamName}`
- team 이름, team별 score, 투구 수, 해당 이닝 타자 기록
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games/1/Twins

```jsx
{
	// Pitch버튼 요청 시 결과
	"result": {
		"pitcher": {
			"name": "최동원",
			"pitch_count": 10
		},
		"hitter": {
			"name": "류현진",
			"order": 7,
			"bat_count": 5,
			"hit_count": 1
		},
		"inning": 1,
		"turn": "top",
		// `pitch_result`필드는 out은 현재 볼을 던져서 나온 결과 
		"pitch_result": "ball" | "hit" | "strike" | "out",
		// `out`필드는 3strike면 true 아니면 false  
		"out": true | false,
	},
	// 		최신순으로 정렬
	"pitch_history": [
		{
			"hitter": "류현진",
			"hitter_order": 3,
			"pitch_results": [
				"ball",
				"ball",
				"strike",
				"out"
			]
		},
		{
			"hitter": "이용대",
			"hitter_order": 2,
			"pitch_results": [
				"ball",
				"ball",
				"strike",
				"ball",
				"ball"
			]
		},
		{
			"hitter": "아무개",
			"hitter_order": 1,
			"pitch_results": [
				"strike",
				"strike",
				"strike",
				"out"
			]
		}
	],
	"inning_total": {
		"ball": 2,
		"strike": 1,
		"out": 1,
		"base_1": "류현진",
		"base_2": null,
		"base_3": null
	},
	"game": {
		"id": 1,
		"home_team": {
			"id": 1,
			"name": "Twins",
			"score": 1,
		},
		"away_team": {
			"id": 2,
			"name": "Marvel",
			"score": 5
		}
	}
}

```

GET /games/1/score 
- 이닝 별 점수 기록 
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games/1/score

```
{
	"home_team" : {
		"name": "Tigers"
		"result": [1,0,1,1,1,1,1]
	}, 
	"away_team": {
		"name": "Marvels"
		"result": [1,1,1,1,1,1,1]
	}
}

```

GET /games/1/teams
- 각 팀 타자 정보
- [URL] https://a2ce38a7-8dc6-4960-847e-fd40393fe743.mock.pstmn.io/games/1/teams

```
{
	"home_team": [
		{
			"name": "김광진",
			"bat_count": 10,
			"hit_count": 1,
			"out_count": 0,
			"average": 0.1
		},
		{
			"name": "이동규",
			"bat_count": 10,
			"hit_count": 1,
			"out_count": 0,
			"average": 0.1
		},
		{
			"name": "아무개",
			"bat_count": 10,
			"hit_count": 1,
			"out_count": 0,
			"average": 0.1
		},
	],
	"away_team": [
		{
			"name": "모카",
			"bat_count": 10,
			"hit_count": 1,
			"out_count": 0,
			"average": 0.1
		},
		{
			"name": "엘리",
			"bat_count": 10,
			"hit_count": 1,
			"out_count": 0,
			"average": 0.1
		},
		{
			"name": "델마",
			"bat_count": 10,
			"hit_count": 1,
			"out_count": 0,
			"average": 0.1
		},
		{
			"name": "라임",
			"bat_count": 10,
			"hit_count": 1,
			"out_count": 0,
			"average": 0.1
		},
	]
}
```
