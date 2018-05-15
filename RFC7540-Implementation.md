Standard Definition geht er ab Punkt 3 los 1 und 2 sind grobe Beschreibungen.

| RFC heading | Status | Implementation |
| ----------- | :----: | -------------- |
| 3.1. HTTP/2 Version Identification        |   | bisher nur h2c
| 3.2. Starting HTTP/2 for "http" URIs      |   | Nicht Implementiert
| 3.2.1. HTTP2-Settings Header Field        |   | Implementiert // mit PriorKnowledge nicht verwendet -> implementiert, aber nie eingesetzt.
| 3.3. Starting HTTP/2 for "https" URIs	    | ✔️ | Nicht Implementiert     
| 3.4. Starting HTTP/2 with Prior Knowledge | ✔️ | Check / geht auch// ist Standard 
| 3.5. HTTP/2 Connection Preface            | ✔️ | H2Connection >> class connectionPreface |
| 4.1. Frame Format                         | ✔️ | Frame >> alle Getter und Setter sind auf Instanzseite, als ByteArray auf Klassenseite durch flagPosition, typePosition, startofPayload, standardsizeetc.					
| 4.2. Frame Size                           | ✔️ |					H2Connection >>MaxStandardsize ist implementiert, sowie die Möglichkeit zur Änderung, jedoch existiert bisher kein sender dafür
| 4.3. Header Compression and Decompression | ✔️ | 		in HPACK festgelegt, dies scheint vollständig implementiert zu sein; Kompression ist in H2Headerfield abgelegt.
| 5. Streams and Multiplexing ||
|      5.1. Stream States ||
|           5.1.1. Stream Identifiers       | ✔️ | Implementiert, v.a. in H2Connection
|           5.1.2. Stream Concurrency       | ✔️ | Implementiert in H2Connection>>openStreamForActiveConnection
|      5.2. Flow Control ||
|           5.2.1. Flow-Control Principles  | ✔️ | Implementiert in H2Connection
|           5.2.2. Appropriate Use of Flow Control | ✔️ | n/a
|      5.3. Stream Priority |  | Priority nicht implementiert (H2ReceivingState>>receivePriorityFrame: "just ignore priority frames as we are currently not supporting Priorities")
|           5.3.1. Stream Dependencies
|           5.3.2. Dependency Weighting
|           5.3.3. Reprioritization
|           5.3.4. Prioritization State Management
|           5.3.5. Default Priorities
|      5.4. Error Handling
|           5.4.1. Connection Error Handling | ✔️ | Implementiert in H2Connection>>closeConnection
|           5.4.2. Stream Error Handling     |   | Fehlt?
|           5.4.3. Connection Termination    | ✔️ | n/a bzw. trivial implementiert?
|      5.5. Extending HTTP/2                 | ✔️ | n/a bzw. trivial implementiert?
|   6. Frame Definitions                     | ✔️ | H2Frame >>	Codes sind als TypeDictionary abgelegt; zudem existiert zu jedem vom Standard vorgeschlagenen Frame eine Childklasse
|      6.1. DATA                             | ✔️ | Implementiert, über die Implementierung von Padding muss noch nachgedacht werden.
|      6.2. HEADERS                          | ✔️ | Implementiert, Frage: wo wird das HeaderblockFragment ausgelesen?
|      6.3. PRIORITY                         | ✔️ | Implementiert
|      6.4. RST_STREAM                       | ✔️ | Implementiert -> close ist im ReceivingState für Streams implementiert 
|      6.5. SETTINGS
|           6.5.1. SETTINGS Format           | ✔️ | in construct payload realisiert
|           6.5.2. Defined SETTINGS Parameters| ✔️ | implementiert, noch zu prüfen: Umsetzung in Stream
|           6.5.3. Settings Synchronization  | ✔️ | implementiert vom ControlStream
|      6.6. PUSH_PROMISE                     | ✔️ | Implementiert, vlt als subclass von HeaderFrame ?
|      6.7. PING                             | ✔️ | Implementiert 
|      6.8. GOAWAY                           | ✔️ | Implementiert, Abarbeitung zu prüfen
|      6.9. WINDOW_UPDATE
|           6.9.1. The Flow-Control Window   | ✔️ | Imlementiert und wird auch durch gereicht an die Streams
|           6.9.2. Initial Flow-Control Window Size | ✔️ | ist da 
|          6.9.3. Reducing the Stream Window Size | ✔️ | wird über Settings gemacht
|      6.10. CONTINUATION                    | ✔️ | Is da 
|   7. Error Codes                           | ✔️ | Vorhanden Aber Nicht Benutzt
|   8. HTTP Message Exchanges
|      8.1. HTTP Request/Response Exchange   | ✔️ | impl. H2(Receiving/Sending)State
|           8.1.1. Upgrading from HTTP/2     | ✔️ | implementiert (keine Funktionalität)
|           8.1.2. HTTP Header Fields        | ✔️ | implementiert (H2Header)
|           8.1.3. Examples                  |   | n/a
|           8.1.4. Request Reliability Mechanisms in HTTP/2|   | nicht implementiert
|      8.2. Server Push	                     |   |nicht implementiert
|           8.2.1. Push Requests
|           8.2.2. Push Responses
|      8.3. The CONNECT Method	             |  |?nicht implementiert/relevant?
|   9. Additional HTTP Requirements/Considerations
|      9.1. Connection Management            |  |NICHT IMPLEMENTIERT: Es ist möglich, mehrere Verbindungen zu einem Host/Port aufzunehmen
|           9.1.1. Connection Reuse
|           9.1.2. The 421 (Misdirected Request) Status Code |   | nicht implementiert?
|      9.2. Use of TLS Features				     |   | n/a
|           9.2.1. TLS 1.2 Features
|           9.2.2. TLS 1.2 Cipher Suites
|   10. Security Considerations
|      10.1. Server Authority
|      10.2. Cross-Protocol Attacks
|      10.3. Intermediary Encapsulation Attacks
|      10.4. Cacheability of Pushed Responses
|      10.5. Denial-of-Service Considerations
|           10.5.1. Limits on Header Block Size
|           10.5.2. CONNECT Issues
|      10.6. Use of Compression
|      10.7. Use of Padding
|      10.8. Privacy Considerations
|   11. IANA Considerations
|      11.1. Registration of HTTP/2 Identification Strings
|      11.2. Frame Type Registry
|      11.3. Settings Registry
|      11.4. Error Code Registry
|      11.5. HTTP2-Settings Header Field Registration
|      11.6. PRI Method Registration
|      11.7. The 421 (Misdirected Request) HTTP Status Code
|      11.8. The h2c Upgrade Token