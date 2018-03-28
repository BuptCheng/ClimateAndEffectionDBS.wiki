## API def
## user information

[response]
{
	"user":{
		"id":"123",
		"name":"name",
		"email":"email",
		"role":1
	},
	"status":1,
	"timestamp":date
	"type":0
}
1. GET /signIn | name, password
2. POST /signUp
body {
	"id":"123",
	"name":"name",
	"password":"pass"
     }
3. PUT /changePassword
body {
	"id":"123",
	"name":"name",
	"password":"pass"
     }

### query
[response]
{
	"id":"123",
	"status":1,
	"timestamp":"date",
	"query":{
		"id":"q123",
		"sql":"select..",
		"type":1
	},
	"errMsg":"error",
	"flight":{
		"count":100,
		"fList":[{
			"fId":"1",
			"from":"a",
			"to":"b",
			"fromAirport":"x",
			"toAirport":"y",
			"duration":100,
			"airline":"airline",
			"schedule":"time",
			"status":2
		}]
	}
	"sort":0,
	"page":4,
	"count":10
        
}

1. /search/getFlightList | from, to, [dep], [arr], [sort], [page], [count]
2. /search/getFlightList | airport, date, [dep], [arr], [sort], [page], [count]
3. /search/getFlightList | airline, date, [dep], [arr], [sort], [page], [count]
4. /search/getFlight | flightId
5. POST /insight/saveQuery | 
body {
	"id":"q123",
	"name":"queryName",
        "desc":"description,
	"userId":"id",
        "timestamp":"time"
     }

6. POST /query/goQuery
body {
	"query":"select...",
	"id":"q123",
	"uid":"123"
     }

7. POST /insight/saveQuery
body {
	"id":"q123",
	"name":"queryName",
        "desc":"description,
	"userId":"id",
        "timestamp":"time"
     }
8. POST /addInsight 
body {
	"id":"q123",
	"name":"queryName",
        "desc":"description,
	"userId":"id",
        "timestamp":"time"
     }
9. PUT /addInsight/modifyDesc
body {
	"id":"q123",
        "desc":"description,
	"userId":"id",
        "timestamp":"time"
     }
10. POST /addDesc
body {
	"id":"q123",
        "desc":"description,
	"userId":"id",
        "timestamp":"time"
     }
11./addInsight/getInsight
12./analysis/getInsightList
[response]


### page description
1. /welcome/getBrief
## Server status def
