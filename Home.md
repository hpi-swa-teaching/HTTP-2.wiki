# Implementierung eines HTTP2-Clients in Squeak
## aktuelle Implementierungen:
* Network Protocols -> ProtocolClient + HTTPSocket
* WebClientCore: alles

## Instructions to get a controllable connection
* create a raw socket
```
stream := SocketStream openConnectionToHost: (NetNameResolver addressForName: '127.0.0.1') port: 4242.
stream nextPutAll: 'hi'.
stream close. SocketStream[inbuf:4kb/outbuf:4kb]
```
  * validated with "nc -l 127.0.0.1 4242"

## Create Upgrade Header
https://http2.github.io/http2-spec/#versioning
https://http2.github.io/faq/#can-i-implement-http2-without-implementing-http11

Testing Server: http://stackoverflow.com/questions/37334596/what-website-supports-http-2-on-port-80-with-no-ssl

### on plain TCP
* identification string: h2c
* special Header Parameter
* might be ignored without encryption
```
GET / HTTP/1.1
Host: server.example.com
Connection: Upgrade, HTTP2-Settings
Upgrade: h2c
HTTP2-Settings: <base64url encoding of HTTP/2 SETTINGS payload>
```
results, if successful, in:
```
HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: h2c

[ HTTP/2 connection ...
```
otherwise ignored

### with TLS
A client that makes a request to an "https" URI uses TLS [TLS12] with the application-layer protocol negotiation (ALPN) extension [TLS-ALPN].

HTTP/2 over TLS uses the "h2" protocol identifier. 

## manual tries
* [[curl]] - HTTP client
* [[netcat]] - plaintext TCP connection
* [[openssl]] - SSL/TLS-secured plaintext connection
* [[wireshark]] - network sniffer