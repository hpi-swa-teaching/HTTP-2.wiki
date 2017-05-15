# HTTP Requests with Netcat:
```
$ nc twitter.com 80
# self entered
HEAD / HTTP/1.1
Host: twitter.com
User-Agent: curl/7.51.0
Accept: */*

# reply
HTTP/1.1 301 Moved Permanently
content-length: 0
date: Mon, 15 May 2017 09:39:33 GMT
location: https://twitter.com/
server: tsa_o
set-cookie: guest_id=v1%3A149484117345904986; Domain=.twitter.com; Path=/; Expires=Wed, 15-May-2019 09:39:33 UTC
x-connection-hash: e148ec117bfd32ffbf5bd193b2d5f97f
x-response-time: 99
```

* send with a blank line
* minimal header:
```
HEAD /<path, might be empty> HTTP/1.1
Host: twitter.com

```
* trying Upgrade:
```
$ nc twitter.com 80
HEAD / HTTP/1.1
Host: twitter.com
Connection: Upgrade
Upgrade: h2c

HTTP/1.1 301 Moved Permanently
content-length: 0
date: Mon, 15 May 2017 10:21:25 GMT
location: https://twitter.com/
server: tsa_o
set-cookie: guest_id=v1%3A149484368578523745; Domain=.twitter.com; Path=/; Expires=Wed, 15-May-2019 10:21:25 UTC
x-connection-hash: ac120c3ce2d05c186a018d83c8197375
x-response-time: 99
```