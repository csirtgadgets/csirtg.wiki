# CSIRTG Web Interface

### Explore

Explore the OSINT data repositories by the following:

* [Tag Cloud](https://csirtg.io/explore) - Browse feeds by tag cloud
* Feed Name - Browse a [feed](https://csirtg.io/users/csirtgadgets/feeds/port-scanners) by feed name
* Indicator - View an [indicator](https://csirtg.io/search?q=95.215.9.222) with comments [1]
* User - Browse feeds by user [1]

_\[1\] (requires user account)_

### Search

* Search OSINT feeds for an observable: [ipv4, ipv6, fqdn, uri, email]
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