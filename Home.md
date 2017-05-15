# Implementierung eines HTTP2-Clients in Squeak
## aktuelle Implementierungen:
* Network Protocols -> ProtocolClient + HTTPSocket
* WebClientCore: alles

Instructions to get a controllable connection
* get a Socket Stream
  * SocketStream openConnectionToHost: hostIP port: portNumber    OR
  * SocketStream openConnectionToHostNamed: hostName port: portNumber
* 

manual tries with [[curl]]