# Curl

* ignored Upgrade request:
```
$ curl --verbose --head --http2 --include http://twitter.com/ > /dev/null
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0*   Trying 104.244.42.1...
* TCP_NODELAY set
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Connected to twitter.com (104.244.42.1) port 80 (#0)
> HEAD / HTTP/1.1
> Host: twitter.com
> User-Agent: curl/7.51.0
> Accept: */*
> Connection: Upgrade, HTTP2-Settings
> Upgrade: h2c
> HTTP2-Settings: AAMAAABkAAQAAP__
> 
< HTTP/1.1 301 Moved Permanently
< content-length: 0
< date: Mon, 15 May 2017 10:35:28 GMT
< location: https://twitter.com/
< server: tsa_o
< set-cookie: guest_id=v1%3A149484452851659240; Domain=.twitter.com; Path=/; Expires=Wed, 15-May-2019 10:35:28 UTC
< x-connection-hash: 2da0f68c24e3e1264ca29eaf1dc2ec9b
< x-response-time: 99
< 
* Curl_http_done: called premature == 0
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
* Connection #0 to host twitter.com left intact
```

```
curl -v --http1.1 -o /dev/null https://twitter.com/
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0*   Trying 104.244.42.193...
* TCP_NODELAY set
* Connected to twitter.com (104.244.42.193) port 443 (#0)
* Initializing NSS with certpath: sql:/etc/pki/nssdb
*   CAfile: /etc/pki/tls/certs/ca-bundle.crt
  CApath: none
* ALPN, server accepted to use http/1.1
* SSL connection using TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
* Server certificate:
* 	subject: CN=twitter.com,OU=FRA2 Point of Presence,O="Twitter, Inc.",L=San Francisco,ST=California,C=US
* 	start date: Aug 10 00:00:00 2015 GMT
* 	expire date: Aug 10 23:59:59 2017 GMT
* 	common name: twitter.com
* 	issuer: CN=Symantec Class 3 Secure Server CA - G4,OU=Symantec Trust Network,O=Symantec Corporation,C=US
> GET / HTTP/1.1
> Host: twitter.com
> User-Agent: curl/7.51.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< cache-control: no-cache, no-store, must-revalidate, pre-check=0, post-check=0
< content-length: 306156
< content-type: text/html;charset=utf-8
< date: Mon, 15 May 2017 09:00:55 GMT
< expires: Tue, 31 Mar 1981 05:00:00 GMT
< last-modified: Mon, 15 May 2017 09:00:55 GMT
< pragma: no-cache
< server: tsa_o
< set-cookie: fm=0; Expires=Mon, 15 May 2017 09:00:45 UTC; Path=/; Domain=.twitter.com; Secure; HTTPOnly
< set-cookie: _twitter_sess=BAh7CSIKZmxhc2hJQzonQWN0aW9uQ29udHJvbGxlcjo6Rmxhc2g6OkZsYXNo%250ASGFzaHsABjoKQHVzZWR7ADoPY3JlYXRlZF9hdGwrCHLHVgtcAToMY3NyZl9p%250AZCIlZjhkYmFiYzMzMDVkY2M4YjE5NmZjZjU1MjBiYmIzOGI6B2lkIiUwZDkw%250AYWMxYjY1ODA0ZmVmOWE0MjMxYTVkNjExZjkwMQ%253D%253D--56c242f0b8f9eeee1a4785340e9643700eaa9f39; Path=/; Domain=.twitter.com; Secure; HTTPOnly
< set-cookie: ct0=2aea88494690ddb6e134c488ebc68d8d; Expires=Mon, 15 May 2017 15:00:55 UTC; Path=/; Domain=.twitter.com; Secure
< set-cookie: guest_id=v1%3A149483885553718197; Domain=.twitter.com; Path=/; Expires=Wed, 15-May-2019 09:00:55 UTC
< status: 200 OK
< strict-transport-security: max-age=631138519
< x-connection-hash: 23d45fbbcc12767a9e8a29207a2f77fa
< x-content-type-options: nosniff
< x-frame-options: SAMEORIGIN
< x-response-time: 335
< x-transaction: 008a218000d303c9
< x-twitter-response-tags: BouncerCompliant
< x-ua-compatible: IE=edge,chrome=1
< x-xss-protection: 1; mode=block
< 
  0  298k    0     0    0     0      0      0 --:--:--  0:00:01 --:--:--     0{ [4545 bytes data]
 66  298k   66  198k    0     0  70945      0  0:00:04  0:00:02  0:00:02 70934* Curl_http_done: called premature == 0
100  298k  100  298k    0     0  85223      0  0:00:03  0:00:03 --:--:-- 85232
* Connection #0 to host twitter.com left intact
```
curl --verbose --head --http2 --include http://sohu.com/ > /dev/null
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0*   Trying 220.181.90.20...
* Connected to sohu.com (220.181.90.20) port 80 (#0)
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0> HEAD / HTTP/1.1
> Host: sohu.com
> User-Agent: curl/7.47.1
> Accept: */*
> Connection: Upgrade, HTTP2-Settings
> Upgrade: h2c
> HTTP2-Settings: AAMAAABkAAQAAP__
> 
  0     0    0     0    0     0      0      0 --:--:--  0:00:01 --:--:--     0< HTTP/1.1 302 Moved Temporarily
< Server: nginx
< Date: Fri, 19 May 2017 07:36:19 GMT
< Content-Type: text/html
< Content-Length: 154
< Connection: keep-alive
< Location: http://www.sohu.com/
< FSS-Proxy: Powered by 2646903.3957633.3325067
< 
  0   154    0     0    0     0      0      0 --:--:--  0:00:02 --:--:--     0
* Connection #0 to host sohu.com left intact
```

