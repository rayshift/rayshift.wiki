## API

The rayshift API is available at https://rayshift.io/api/v1. It uses a JSON format. The response is in JSON format for all text-based APIs.

### Rate limit
API end points are rate limited. If you exceed this rate limit, you will receive a response such as:
```
{
    "status": 429,
    "response": {},
    "message": "rate limit exceeded",
    "wait": 57
}
```
You should then wait the number of seconds specified before retrying your request.

## Public API Endpoints
### /support/decks

**Endpoint:** `https://rayshift.io/api/v1/support/decks/{region}/{friendCode}`

**Request type:** GET

Where `region` is `jp` or `na`, and `friendcode` is a 9 digit friend code.

#### Example response:
Success:
```
{
    "status": 200,
    "response": {
        "lastUpdate": 1595864824,
        "name": "Name",
        "code": "123456789",
        "lastLogin": 1595859008,
        "decks": {
            "0": "/static/images/deck/jp/123456789/1595864824/normal_t.png",
            "1": "/static/images/deck/jp/123456789/1595864824/event_t.png"
        }
    },
    "message": "ok"
}
```
Failure:
```
{
    "status": 404,
    "response": {},
    "message": "Friend support not found"
}
```

`both_t` is also available to show both decks (not currently in the API). You should never call the /static/images URLs without first verifying a user exists through the support/decks API.

You can also replace `normal_t`, `event_t` and `both_t` with `normal`, `event` or `both` to get an image with a black background.

## Private API Endpoints
These API endpoints require authentication.
To authenticate, set `apiKey=key` in your request. To get an API key, you need to apply for one, please PM Neo#8090 on discord with your use application and endpoints you need to access.

### /support/lookup
This endpoint is used to refresh a player's profile.

**Endpoint:** `https://rayshift.io/api/v1/support/lookup`

**Request Type:** GET, POST

Parameters:
```
region: 1 (JP), 2 (NA)
friendId: 9 digit friend ID
```

Example request:
`https://rayshift.io/api/v1/support/lookup?apiKey=key&region=1&friendId=123456799`

Response:
`{"status":200,"response":{},"message":"in queue"}`

You should then requery this endpoint every 1-2 seconds until you get a response other than processing or in queue. If you are running a lookup bot, please let us know the IP address for rate limit whitelisting.

* Status code `503`: Server under maintenance
* Status code `404`: User not found
* Status code `200`: Processing / in queue / finished
* Status code `500`: Internal failure

A completed lookup will have `message` "finished" and return the same `response` result as the lookup endpoint.

For example:
```
{
    "status": 200,
    "response": {
        "lastUpdate": 1595976026,
        "name": "Player Name",
        "code": "123456789",
        "lastLogin": 1595959565,
        "decks": {
            "0": "/static/images/deck/jp/123456789/1595976026/normal_t.png",
            "1": "/static/images/deck/jp/123456789/1595976026/event_t.png"
        },
        "time": 1595976021425
    },
    "message": "finished"
}
```