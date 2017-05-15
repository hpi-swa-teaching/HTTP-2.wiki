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

## manual tries
* [[curl]] - HTTP client
* [[netcat]] - plaintext TCP connection
* [[openssl]] - SSL/TLS-secured plaintext connection
* [[wireshark]] - network sniffer