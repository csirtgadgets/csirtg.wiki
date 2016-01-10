# Overview

This describes the resources that make up the WhiteFace API. If you have any problems or requests please [log an issue](https://github.com/csirtgadgets/whiteface-api/issues)

# Rate Limiting

Authenticated you can make up to 500 requests per day.

```bash
X-Ratelimit-Limit: 500
X-Ratelimit-Remaining: 499
X-Ratelimit-Period: day
```

# Current SDKs
The current SDKs can be found [here](https://github.com/csirtgadgets?query=-whitefacesdk).

# Current Version
By default, all requests receive the **v0** of the API. We encourage you to explicitly request this version via the `Accept` header.

    Accept: application/vnd.whiteface.v0


# Authorization

```bash
$ curl -H "Accept: application/vnd.whiteface.v0" -H "Authorization: Token token=646cc6d029998c702f1a377260e5f6a0" https://whiteface.csirtgadgets.com/api
```

# Schema
All data is sent and received as JSON.

Blank fields are can be included as 'null' or omitted.

# Root Endpoint
The root endpoint for the API is `/api`.

```bash
$ curl https://whiteface.csirtgadgets.com/api
{
  "current_user_url": "https://whiteface.csirtgadgets.com/api/users/:user",
  "user_feeds_url": "https://whiteface.csirtgadgets.com/api/users/:user/feeds",
  "user_feed_url": "https://whiteface.csirtgadgets.com/api/users/:user/feeds/:feed"
}
```

# Parameters
Many API methods take optional parameters. 

Name|Type|Limit|Description
----|----|-----|-----------
thing|string|255 characters|(ipv4, ipv6, fqdn, url, email)
itype|string|255 characters|(ipv4, ipv6, fqdn, url, email)
portlist|string|255 characters|Hyphenated or comma separated list of destination ports
portlist_src|string|255 characters|Hyphenated or comma separated list of source ports
firsttime|datetime||Format: YYYY-MM-DDTHH:MM:SSZ
lasttime|datetime||Format: YYYY-MM-DDTHH:MM:SSZ or Integer (ie: 3 for "greater than or equal to 3 days ago")
protocol|integer||6 or 17
tags|string|255 characters|Comma separated list of one word tags
application|string|255 characters|Comma separated list of one word tags
description|string|255 characters|String

For GET requests, any parameters not specified as a segment in the path can be passed as an HTTP query string parameter:

```bash
$ curl -H ... -i "https://whiteface.csirtgadgets.com/api/search?q=example.com&limit=5"
```

For POST/PUT requests, parameters not included in the URL should be encoded as JSON with a Content-Type of ‘application/json’:

```bash
$ curl -XPOST -H "Content-Type: application/json" http://whiteface.csirtgadgets.com/api/users/wes/feeds/zeus/indicators -d '{"indicator": { "thing": "badsite.com" }, "tags": ["zeus","bot"], "comment": "this will pwn you!" }'
```

## Search
```bash
$ curl https://whiteface.csirtgadgets.com/api/search?q=example.com
```
```json
[
  {
    "indicator": {
      "id": 50242,
      "thing": "example.com",
      "portlist": null,
      "lasttime": null,
      "created_at": "2015-02-20 14:13:09 UTC",
      "updated_at": "2015-02-20 14:13:09 UTC",
      "comments": [
        {
          "comment": {
            "text": "test",
            "updated_at": "2015-02-20 14:13:09 UTC",
            "user_id": "wes"
          }
        }
      ],
      "feed_id": "zeus",
      "user_id": "wes",
      "tags": [
        "zeus",
        "bot"
      ]
    }
  }
]
```

## Feeds
### List Feeds
```bash
$ curl https://whiteface.csirtgadgets.com/api/users/wes/feeds
```

```json
[
  {
      "feed": {
        "name": "zeus",
        "description": null,
        "created_at": "2015-02-20 14:11:48 UTC",
        "updated_at": "2015-02-20 14:11:48 UTC",
        "license": {
          "name": "CC BY-SA 4.0",
          "url": "http://creativecommons.org/licenses/by-sa/4.0/"
        }
      }
    }
]
```

### Get Feed
```bash
$ curl https://whiteface.csirtgadgets.com/api/users/wes/feeds/scanners
```

```json
{
  "feed": {
    "name": "scanners",
    "description": "test",
    "updated_at": "2015-02-23 15:29:06 UTC",
    "created_at": "2015-02-23 15:29:06 UTC",
    "license": {
      "name": "CC BY-SA 4.0",
      "url": "http://creativecommons.org/licenses/by-sa/4.0/"
    },
    "indicators": [
      {
        "indicator": {
          "id": 50340,
          "thing": "1.2.3.4",
          "portlist": "22",
          "lasttime": "2015-02-28 14:22:00 UTC",
          "created_at": "2015-02-28 14:22:30 UTC",
          "updated_at": "2015-02-28 14:22:30 UTC",
          "comments": [

          ],
          "tags": [
            "scanners",
            "ssh"
          ]
        }
      }
    ],
    "user": "wes"
  }
}
```

### Create Feed
```bash
$ curl -XPOST -H "Content-Type: application/json" https://whiteface.csirtgadgets.com/api/users/wes/feeds -d '{"feed": { "name": "spyeye", "description": "spyeye bad" } }'
```

```json
{
  "feed": {
    "name": "spyeye",
    "description": "bad",
    "updated_at": "2015-02-28 14:33:57 UTC",
    "created_at": "2015-02-28 14:33:57 UTC",
    "license": {
      "name": "CC BY-SA 4.0",
      "url": "http://creativecommons.org/licenses/by-sa/4.0/"
    },
    "indicators": [

    ],
    "user": "wes"
  }
}
```

## Indicators
### Create
```bash
$ curl -XPOST -H "Content-Type: application/json" https://whiteface.csirtgadgets.com/api/users/wes/feeds/zeus/indicators -d '{"indicator": { "thing": "badsite.com" }, "tags": ["zeus","bot"], "comment": "this will pwn you!" }'
```

```json
{
  "indicator": {
    "id": 50347,
    "thing": "badsite.com",
    "portlist": null,
    "protocol": null,
    "lasttime": null,
    "created_at": "2015-02-28 14:40:39 UTC",
    "updated_at": "2015-02-28 14:40:39 UTC",
    "comments": [
      {
        "comment": {
          "text": "this will pwn you!",
          "created_at": "2015-02-28 14:40:39 UTC",
          "user": "wes"
        }
      }
    ],
    "license": {
      "name": "CC BY-SA 4.0",
      "url": "http://creativecommons.org/licenses/by-sa/4.0/"
    },
    "tags": [
      "spyeye",
      "bot"
    ],
    "feed": "spyeye",
    "user": "wes",
    "location": "https://whiteface.csirtgadgets.com/api/users/wes/feeds/spyeye/indicators/50347"
  }
}
```