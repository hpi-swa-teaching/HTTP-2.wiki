Wie auf anderen Seiten beschrieben, sollte ein Packet mit dem Upgrade: h2c header reichen, um durch die Antwort zu erfahren, ob eine Seite HTTP2 unterstützt. Dies geht jedoch nur mit Seiten die nur http und nicht https unterstützen. Diese sind jedoch kaum auffindbar und selbst unter (https://httpbin.org/) findet sich kein TestCase dazu. Die https Unterstützung wird durch den derzeitigen Zustand der OpenSSL Library für Squeak verhindert(https://github.com/OpenSmalltalk/opensmalltalk-vm/blob/Cog/platforms/unix/plugins/SqueakSSL/sqUnixOpenSSL.c), dieses müsste das ALPN Protokoll unterstützen. Das ALPN Protokoll wird von der eigentlichen Implementation von OpenSSL bereits seit Januar 2015 unterstützt. 

Um nun eine Antwort zu bekommen ob der Server http2 untersützt benutzen wir die WebClient Klasse in Squeak. Diese ermöglicht es eigene Header an eine bestimmte URL oder IP zu senden. In Kombination mit den bereits auf anderen Pages beschriebenen Headern kommt es dabei zu folgender Methode, die die korrekte Antwort von Hans' xampp Server liefert: 

testConnection
	| url response |
	url := (FillInTheBlank request: 'Enter an URL.').
	response := WebClient httpRequest: 'GET' url: 'http://', url
		headers: 'Connection: Upgrade, HTTP2-Settings',Character cr,Character lf,'Upgrade: h2c', 	Character cr, Character lf, 'HTTP2-Settings: AAMAAABkAAQAAP__'
		content: nil response: [:resp|Transcript show: resp.].
	^ response contents beginsWith: 'HTTP/1.1 101 Switching Protocols'