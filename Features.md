# WhiteFace Web Interface

### Explore

Explore the OSINT data repositories by the following:

* [Tag Cloud](https://whiteface.csirtgadgets.com/explore) - Browse feeds by tag cloud
* Feed Name - Browse a [feed](https://whiteface.csirtgadgets.com/users/wes/feeds/scanners) by feed name
* Observable - View an [observable](https://whiteface.csirtgadgets.com/search?q=95.215.9.222) with comments
* User - Browse feeds by user [1]

### Search

* Search search OSINT feeds for an observable: [ipv4, ipv6, fqdn, uri, email]
* Download search results as a CSV file

### Create

Here is a list of things you can create within the Web Interface:

* User accounts
* API tokens
* Prefixes
* Feeds (data repositories)
* A comment on an observable [ipv4, ipv6, fqdn, uri, email]

# Whiteface API

### Search

* [Search](https://github.com/csirtgadgets/whiteface/wiki/API#search) for an observable [ipv4, ipv6, fqdn, uri, email]

### Feed

* Get a [list of feeds](https://github.com/csirtgadgets/whiteface/wiki/API#list-feeds) by user
* Get a [feed](https://github.com/csirtgadgets/whiteface/wiki/API#get-feed) by name

### Create

* [Create](https://github.com/csirtgadgets/whiteface/wiki/API#create-feed) a new feed
* Create a new observable

# Python SDK

# Python CLI

### Search

 * Search for an observable

  ```wf --search badsite.com```

### Feed

 * Get a list of feeds by user
 
  ```wf --user wes --feeds```
 * Get a feed by name

  ```$ wf --user wes --feed scanners```

### Create

 * Create a new feed
  
  ```$ wf --user wes --feed-create zeus```
 * Create a new observable

  ```$ wf --user wes --feed zeus --observable-create --thing badsite.com --tags zeus,bot --comment 'this is bad'```

\[1\] (requires user account)