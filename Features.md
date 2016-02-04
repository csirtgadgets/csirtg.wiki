# CSIRTG Web Interface

### Explore

Explore the OSINT data repositories by the following:

* [Explore](https://csirtg.io/explore)
  * Top Tags, Top Feeds, Top Users, Top Indicators
* Browse a specific user's feeds ([csirtgadgets](https://csirtg.io/users/csirtgadgets)) [1]
* Browse a specific feed ([csirtgadgets/uce-urls](https://csirtg.io/users/csirtgadgets/feeds/uce-urls))
* Search for an [indicator](https://csirtg.io/search?q=95.215.9.222) with comments [1]

_\[1\] (requires user account)_

### Search

* Search public csirtg feeds for indicators (ipv4, ipv6, fqdn, uri, email)
* Search private csirtg feeds that have enabled public queries
* Search other private repositories through "integrations"
* Use Insights to alert on ip's or fqdn's seen in feeds
* Download search results as a CSV file

### Create

Here is a list of things you can create within the Web Interface:

* User accounts
* API tokens
* Prefixes
* Feeds (data repositories)
 * Public
 * Private
  * Query-able - can be queried publicly but not pulled as a feed
  * Make public after 1,2,3,7 days
* A comment on an indicator
* Submit a single indicator to a feed
* Submit a bulk list of indicators to a feed

# CSIRTG API

### Search

* [Search](https://github.com/csirtgadgets/csirtg/wiki/API#search) for an indicator [ipv4, ipv6, fqdn, uri, email]

### Feed

* Get a [list of feeds](https://github.com/csirtgadgets/csirtg/wiki/API#list-feeds) by user
* Get a [feed](https://github.com/csirtgadgets/csirtg/wiki/API#get-feed) by name

### Create

* [Create](https://github.com/csirtgadgets/csirtg/wiki/API#create-feed) a new feed
* [Create](https://github.com/csirtgadgets/csirtg/wiki/API#create) a new observable

# Python SDK

See the [README](https://github.com/csirtgadgets/py-csirtgsdk/blob/master/README.md) or the [SDK doc](http://py-csirtgsdk.readthedocs.org/en/latest/)