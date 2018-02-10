# Getting Started

Welcome to the CSIRTG-EX Software Development Kit! 

These SDKs and HowTo's will help you get integrated into the CSIRTG platform.

* [Working with the REST API](REST-API)
* [Working with the SDKs](SDKs)
* [OSX Automator](Automator)
* [Working with the Websockets Firehose](Firehose)

# Getting Help
 * [the FAQ](FAQ) <--- Need Help? Read this first!
 * [Known Issues](https://github.com/csirtgadgets/csirtg/issues?labels=bug&state=open)
 * [Mailing List](https://groups.google.com/forum/#!forum/csirtgx)
 * [Advanced Help](https://csirtg.io/support)

# Where do I start?
## Install the Python Client
```
$ pip install csirtgsdk
$ export CSIRTG_TOKEN=1234
$ csirtg --user csirtgadgets --feed uce-urls --limit 5
+------+------+----------------------------------+----------------------------+----------------------------+-------+----------+----------+----------+--------------+----------------------------------+-----+---------+---------------------------+
| user | feed |            indicator             |         firsttime          |          lasttime          | count | comments | protocol | portlist |     tags     |           description            |  cc |   asn   |          asn_desc         |
+------+------+----------------------------------+----------------------------+----------------------------+-------+----------+----------+----------+--------------+----------------------------------+-----+---------+---------------------------+
|      |      | http://www.pandkind.com/?p=vmg.. | 2018-02-09T10:08:44.00000Z | 2018-02-09T10:08:44.00000Z |   1   |          |          |   None   | uce-urls,uce | url parsed out of the message .. | --  | 13335.0 |       CLOUDFLARE INC      |
|      |      | http://www.pandkind.com/?p=vmg.. | 2018-02-09T10:08:45.00000Z | 2018-02-09T10:08:45.00000Z |   1   |          |          |   None   | uce-urls,uce | url parsed out of the message .. | --  | 13335.0 |       CLOUDFLARE INC      |
|      |      | http://www.pandkind.com/?p=vmg.. | 2018-02-09T10:08:45.00000Z | 2018-02-09T10:08:45.00000Z |   1   |          |          |   None   | uce-urls,uce | url parsed out of the message .. | --  | 13335.0 |       CLOUDFLARE INC      |
|      |      |     http://csirtgadgets.org      | 2018-02-09T11:17:11.00000Z | 2018-02-09T11:17:11.00000Z |   1   |          |          |   None   | uce-urls,uce | url parsed out of the message .. | US  | 53831.0 |     SQUARESPACE, INC.     |
|      |      |     http://aka.ms/weboutlook     | 2017-04-25T18:04:11.00000Z | 2018-02-09T12:19:24.00000Z |   2   |          |          |   None   | uce,uce-urls | url parsed out of the message .. | --  | 16625.0 | AKAMAI TECHNOLOGIES, INC. |
+------+------+----------------------------------+----------------------------+----------------------------+-------+----------+----------+----------+--------------+----------------------------------+-----+---------+---------------------------+

```

## What does the data look like?
```
$ export AUTH="Authorization: Token token=646cc6d029998c702f1a377260e5f6a0"
$ export ACCEPT="Accept: application/vnd.csirtg.v1"

$ curl -H "$ACCEPT" -H "$AUTH" https://csirtg.io/api
$ curl -H "$ACCEPT" -H "$AUTH" https://csirtg.io/api/users/csirtgadgets/feeds/port-scanners?limit=1

{
  "name": "port-scanners",
  "description": "hosts blocked in firewall logs",
  "updated_at": "2015-11-05 13:57:04 UTC",
  "created_at": "2015-11-05 13:57:04 UTC",
  "license": {
    "name": "CC BY-SA 4.0",
    "url": "http://creativecommons.org/licenses/by-sa/4.0/"
  },
  "indicators": [
    {
      "id": 9121815,
      "indicator": "95.208.172.200",
      "itype": "ipv4",
      "portlist": "23",
      "firsttime": "2017-10-06 12:44:03 UTC",
      "lasttime": "2017-10-06 12:44:03 UTC",
      "created_at": "2017-10-06 12:44:04 UTC",
      "updated_at": "2017-10-06 12:44:04 UTC",
      "description": "iptable drop logs",
      "count": 1,
      "asn": 29562,
      "asn_desc": "KABEL BW",
      "cc": "DE ",
      "tags": [
        "telnet",
        "scanner"
      ]
    }
  ],
  "user": "csirtgadgets"
}
```
