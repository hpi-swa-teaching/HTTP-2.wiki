Installation Apache
===================

Linux
-----
1. `sudo apt install apache2`
2. `sudo service apache2 start` or `sudo systemctl start apache2`

Windows
-------
1. install XAMPP (https://www.apachefriends.org/download.html)
2. start Control Panel
3. Apache `Start`

Configuration HTTP/2
======================
- find `httpd.conf`
- uncomment line `LoadModule http2_module modules/mod_http2.so`
- add line `Protocols h2c h2 http/1.1` after all module initializations

Testing
=======

With Curl
---------
`curl --http2-prior-knowledge -v localhost`

In Squeak
---------
```
session := H2Session establishConnectionTo: 'localhost'.
request := session newRequestFor: '/'.
promise := session send: request.
```

explore promise object
--> value
--> data asString