1) Clone repository with git
2) Download database (https://www.mysql.com/), for example a community eddition
3) Install database
4) Create database with name "wesee"
5) Create user "wesee" with password "wesee"
6) Grant all permissions on "wesee" database
7) Run server with maven: vizsrv:spring-boot:run
8) Run pcap\pcap-interceptor\src\main\java\example\ws\cli\Main with argument of server service url. For example "http://localhost:8080/registerConnections"
9)Open browser on page "localhost:8080"

2-6 step parameters can be modified in vizsrv\src\main\resources\application.properties
