# WhiteFace Web Interface

### Explore

Explore the OSINT data repositories by the following:

* [Tag Cloud](https://whiteface.csirtgadgets.com/explore) - Browse feeds by tag cloud
* Feed Name - Browse a [feed](https://whiteface.csirtgadgets.com/users/wes/feeds/scanners) by feed name
* Observable - View an [observable](https://whiteface.csirtgadgets.com/search?q=95.215.9.222) with comments
* User - Browse feeds by user [1]

_\[1\] (requires user account)_

### Search

* Search search OSINT feeds for an observable: [ipv4, ipv6, fqdn, uri, email]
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
* A comment on an observable

# Whiteface API

### Search

* [Search](https://github.com/csirtgadgets/whiteface/wiki/API#search) for an observable [ipv4, ipv6, fqdn, uri, email]

### Feed

* Get a [list of feeds](https://github.com/csirtgadgets/whiteface/wiki/API#list-feeds) by user
* Get a [feed](https://github.com/csirtgadgets/whiteface/wiki/API#get-feed) by name

### Create

* [Create](https://github.com/csirtgadgets/whiteface/wiki/API#create-feed) a new feed
* [Create](https://github.com/csirtgadgets/whiteface/wiki/API#create) a new observable

# Python SDK

See the [README](https://github.com/csirtgadgets/py-whitefacesdk/blob/master/README.md) or the [SDK doc](http://py-whitefacesdk.readthedocs.org/en/latest/)