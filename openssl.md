# OpenSSL
* connect to HTTPS Server
```
$ openssl s_client -connect twitter.com:443
CONNECTED(00000003)
depth=2 C = US, O = "VeriSign, Inc.", OU = VeriSign Trust Network, OU = "(c) 2006 VeriSign, Inc. - For authorized use only", CN = VeriSign Class 3 Public Primary Certification Authority - G5
verify return:1
depth=1 C = US, O = Symantec Corporation, OU = Symantec Trust Network, CN = Symantec Class 3 Secure Server CA - G4
verify return:1
depth=0 C = US, ST = California, L = San Francisco, O = "Twitter, Inc.", OU = FRA2 Point of Presence, CN = twitter.com
verify return:1
---
Certificate chain
 0 s:/C=US/ST=California/L=San Francisco/O=Twitter, Inc./OU=FRA2 Point of Presence/CN=twitter.com
   i:/C=US/O=Symantec Corporation/OU=Symantec Trust Network/CN=Symantec Class 3 Secure Server CA - G4
 1 s:/C=US/O=Symantec Corporation/OU=Symantec Trust Network/CN=Symantec Class 3 Secure Server CA - G4
   i:/C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=(c) 2006 VeriSign, Inc. - For authorized use only/CN=VeriSign Class 3 Public Primary Certification Authority - G5
---
Server certificate
-----BEGIN CERTIFICATE-----
MIIFBTCCA+2gAwIBAgIQbWdKBoxoKsjvK/DINlRhBjANBgkqhkiG9w0BAQsFADB+
MQswCQYDVQQGEwJVUzEdMBsGA1UEChMUU3ltYW50ZWMgQ29ycG9yYXRpb24xHzAd
BgNVBAsTFlN5bWFudGVjIFRydXN0IE5ldHdvcmsxLzAtBgNVBAMTJlN5bWFudGVj
IENsYXNzIDMgU2VjdXJlIFNlcnZlciBDQSAtIEc0MB4XDTE1MDgxMDAwMDAwMFoX
DTE3MDgxMDIzNTk1OVowgYkxCzAJBgNVBAYTAlVTMRMwEQYDVQQIDApDYWxpZm9y
bmlhMRYwFAYDVQQHDA1TYW4gRnJhbmNpc2NvMRYwFAYDVQQKDA1Ud2l0dGVyLCBJ
bmMuMR8wHQYDVQQLDBZGUkEyIFBvaW50IG9mIFByZXNlbmNlMRQwEgYDVQQDDAt0
d2l0dGVyLmNvbTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMmzHtB0
a/Lyom0PoIJk80AkLSLdkNHSPJQuTajMQh3nIDdSVm5MksDTIl/6FpEfvmiuVY3T
Z0I+9UK7abB31xRRaYUvG8vq7qkrg7BgV4CP1MlPgjkJBDHr9e2KQIWuQjjAZxnh
JTrWvEiuZGKLalJpNXGLfT725LmxR8yVtgE/IiB7mKS8vdcCSSo1XOH0hFY39slw
A8YrNK0cg30IA9LSIBYG+OtNl5NGe1O6x2RjT0siq40qb6bpN750ZeXtOB77rWIJ
q43sQDQI+Nh2ptzrRHfZEFYWYIbg3y/kesjOJHCOD8doHK6nJeXY9nfmF4xKdI4k
8TdOkimLSrfJSX0CAwEAAaOCAXEwggFtMCcGA1UdEQQgMB6CC3R3aXR0ZXIuY29t
gg93d3cudHdpdHRlci5jb20wCQYDVR0TBAIwADAOBgNVHQ8BAf8EBAMCBaAwHQYD
VR0lBBYwFAYIKwYBBQUHAwEGCCsGAQUFBwMCMGEGA1UdIARaMFgwVgYGZ4EMAQIC
MEwwIwYIKwYBBQUHAgEWF2h0dHBzOi8vZC5zeW1jYi5jb20vY3BzMCUGCCsGAQUF
BwICMBkaF2h0dHBzOi8vZC5zeW1jYi5jb20vcnBhMB8GA1UdIwQYMBaAFF9gz2GQ
Vd+EQxSKYCqy9Xr0QxjvMCsGA1UdHwQkMCIwIKAeoByGGmh0dHA6Ly9zcy5zeW1j
Yi5jb20vc3MuY3JsMFcGCCsGAQUFBwEBBEswSTAfBggrBgEFBQcwAYYTaHR0cDov
L3NzLnN5bWNkLmNvbTAmBggrBgEFBQcwAoYaaHR0cDovL3NzLnN5bWNiLmNvbS9z
cy5jcnQwDQYJKoZIhvcNAQELBQADggEBAHz4AmJ8S6t3dJkciqGcf73gokgoRIoF
zjcYjpzc198sQ2o1lL5STD8bbMB4KAbvkueuKsDPc2nCu7Zjk1EaM6L7hQomIQjM
U4LTrJl6uvi3XMgVMCkAcauOUgr6zaJ30HSHJUfCIe8CJLbHdEXuwILU7zftF0An
6I0VUUxvxPuNWBT7E4moTR2angxXaO3wykAYI/bvJLFOZ5cY21JXHj9hObUPa7VG
UjvpJE3z3hZxqMszcVPbXwVPBcg+HCMUGohfjFo/juHDR6mfkHIsoTM8dEG3DX7P
zKwCGYK69hogLqkUUvQaFqR4o+7po+1Jov8bjm5iEYUpzbOy1JnWl24=
-----END CERTIFICATE-----
subject=/C=US/ST=California/L=San Francisco/O=Twitter, Inc./OU=FRA2 Point of Presence/CN=twitter.com
issuer=/C=US/O=Symantec Corporation/OU=Symantec Trust Network/CN=Symantec Class 3 Secure Server CA - G4
---
No client certificate CA names sent
Peer signing digest: SHA512
Server Temp Key: ECDH, P-256, 256 bits
---
SSL handshake has read 3291 bytes and written 327 bytes
---
New, TLSv1/SSLv3, Cipher is ECDHE-RSA-AES128-GCM-SHA256
Server public key is 2048 bit
Secure Renegotiation IS supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
SSL-Session:
    Protocol  : TLSv1.2
    Cipher    : ECDHE-RSA-AES128-GCM-SHA256
    Session-ID: C4358C6EAC390886CD738B2B9DDC3B4B4CB72CF4E0701AF852176BE9F1B470A8
    Session-ID-ctx: 
    Master-Key: AF7D97092541CC3C1A320821D3A08CACB1B24140C27DB8B838AF92524370A629966B49371F4D6ECFAB25D3C1E2FEC310
    Key-Arg   : None
    Krb5 Principal: None
    PSK identity: None
    PSK identity hint: None
    TLS session ticket lifetime hint: 129600 (seconds)
    TLS session ticket:
    0000 - cb 7b 23 5b 05 3a eb 98-33 6f 84 24 b5 d5 74 1b   .{#[.:..3o.$..t.
    0010 - f7 a4 14 ce b2 bc 0a 03-80 61 36 b8 5c d7 27 e4   .........a6.\.'.
    0020 - 74 e2 cc 02 85 21 c8 a7-bf bd 8c f8 6d 76 fe d8   t....!......mv..
    0030 - 73 6b 9b aa 47 05 a8 b4-61 29 8b 49 8c 20 10 d9   sk..G...a).I. ..
    0040 - 86 a6 ce 6d 3d d0 a6 93-93 5a 3a f1 1e bf 34 c2   ...m=....Z:...4.
    0050 - fb b1 f5 3d 9f 22 c7 14-2a 44 2b b0 9a 11 b4 d3   ...=."..*D+.....
    0060 - 50 b9 a1 eb 65 6b e7 9d-36 e1 2d 9a 72 bb 5d 98   P...ek..6.-.r.].
    0070 - 4c 6e 36 58 5d 25 01 36-f6 a0 cc 6d b6 c3 db 8f   Ln6X]%.6...m....
    0080 - b2 3c 13 19 35 ec ca 0a-9a 85 24 9b 42 1f da 8b   .<..5.....$.B...
    0090 - 74 ea 14 07 f1 6d 32 33-4e 1e ae d7 04 46 ab c0   t....m23N....F..

    Start Time: 1494843948
    Timeout   : 300 (sec)
    Verify return code: 0 (ok)
---
HEAD / HTTP/1.1
Host: twitter.com
Connection: Upgrade
Upgrade: h2c

HTTP/1.1 200 OK
cache-control: no-cache, no-store, must-revalidate, pre-check=0, post-check=0
content-length: 310904
content-type: text/html;charset=utf-8
date: Mon, 15 May 2017 10:25:51 GMT
expires: Tue, 31 Mar 1981 05:00:00 GMT
last-modified: Mon, 15 May 2017 10:25:51 GMT
pragma: no-cache
server: tsa_o
set-cookie: fm=0; Expires=Mon, 15 May 2017 10:25:41 UTC; Path=/; Domain=.twitter.com; Secure; HTTPOnly
set-cookie: _twitter_sess=BAh7CSIKZmxhc2hJQzonQWN0aW9uQ29udHJvbGxlcjo6Rmxhc2g6OkZsYXNo%250ASGFzaHsABjoKQHVzZWR7ADoPY3JlYXRlZF9hdGwrCK%252BIpAtcAToMY3NyZl9p%250AZCIlZGU3ZjViOTJhZmQzNTMxMzJiY2M1YTMwYjJiNTI0MWM6B2lkIiVkYzgy%250ANjJjYzQxNjVhMjZiNGUyZDY4Y2I4ZmZiZjAwMg%253D%253D--e06063422f8bb487c82d29342d110a1c4388d1bb; Path=/; Domain=.twitter.com; Secure; HTTPOnly
set-cookie: ct0=8670d053b856fc845cb63285ea5fba5a; Expires=Mon, 15 May 2017 16:25:51 UTC; Path=/; Domain=.twitter.com; Secure
set-cookie: guest_id=v1%3A149484395127807102; Domain=.twitter.com; Path=/; Expires=Wed, 15-May-2019 10:25:51 UTC
status: 200 OK
strict-transport-security: max-age=631138519
x-connection-hash: 6818fc7b3ec5ec9980f1ee242d666a71
x-content-type-options: nosniff
x-frame-options: SAMEORIGIN
x-response-time: 341
x-transaction: 00c3b89000624454
x-twitter-response-tags: BouncerCompliant
x-ua-compatible: IE=edge,chrome=1
x-xss-protection: 1; mode=block


closed
```