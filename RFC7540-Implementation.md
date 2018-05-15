Standard Definition geht er ab Punkt 3 los 1 und 2 sind grobe Beschreibungen.

| RFC heading | Status | Implementation |
| ----------- | :----: | -------------- |
| 3.1. HTTP/2 Version Identification        |   | bisher nur h2c
| 3.2. Starting HTTP/2 for "http" URIs      |   | Nicht Implementiert
| 3.2.1. HTTP2-Settings Header Field        |   | Implementiert // mit PriorKnowledge nicht verwendet -> implementiert, aber nie eingesetzt.
| 3.3. Starting HTTP/2 for "https" URIs	    | ✔️ | Nicht Implementiert     
| 3.4. Starting HTTP/2 with Prior Knowledge | ✔️ | Check / geht auch// ist Standard 
| 3.5. HTTP/2 Connection Preface            | ✔️ | H2Connection >> class connectionPreface |
|----|-----|----|