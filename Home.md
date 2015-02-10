Ettercap with added ping and geolocation lookup for active connections. Uses pwhois for whois and geolocation data, and can use free GeoLite2-City database from maxminddb (http://dev.maxmind.com/geoip/geoip2/geolite2/), for additional location data.

Developed to intercept traffic for online gaming from consoles like xbox one and xbox 360, and ping peer connected divices to determine network latency that could affect lag in onling games.

Added command line options:

-g --geoip2 to enable maxminddb and specify location of GeoLite2-City.mmdb file, default is /usr/local/lib/GeoLite2-City.mmdb

-x --ping to specify the number of ping packets to send, default is 5

-X --interval to specify the ping timeout in microseconds, default is 500000 (0.5 seconds)

-Z --port <port> to specify the port to use for traceroute

-y --traceroute <cmd> to specify the command to execute to run traceroute, using %d in place of port and %s in place of target host

Added text UI commands:

(xX) lists active connections, pings any remote hosts, and finds geolocation info using whois and maxminddb (if maxminddb enabled)

(aA) lists active connections and finds geolocation info using whois and maxminddb database (if maxminddb  enabled)

Dependencies:

Needs MaxMind C API (http://dev.maxmind.com/geoip/geoip2/downloadable/) - if maxminddb is enabled

Needs MaxMind GeoLite2-City.mmdb database (http://dev.maxmind.com/geoip/geoip2/geolite2/) - if maxminddb is enabled

Example Usage:

[Example Xbox One and Xbox 360 analysis](https://github.com/johhnybritain/ettercap-with-ping/wiki/Example-Xbox-One-and-Xbox-360-analysis)

Using ettercap ARP poisoning to intercept all xbox live traffic.

ettercap -Tq -f "(ether src 30:59:b7:48:cf:3b) or (ether src e4:f4:c6:8b:5a:9c)" -w ettercap.pcap -i eth0 -M arp:remote /192.168.1.100/ /192.168.1.1/ -P autoadd -Z 3389 -y 'lft -d %d %s'

XBOX IP: 192.168.1.100 XBOX MAC: 30:59:b7:48:cf:3b Internet Router IP: 192.168.1.1 Internet Router MAC: e4:f4:c6:8b:5a:9c

Specify MAC address filters to avoid duplicate packets being captured for both ingress and egress.

The output is in the following format: Source IP:Port - Destination IP:Port Protocol Status, Transmitted Bytes, Received Bytes, Ping response, WHOIS AS-Org-Name, Org-Name, City, Country

Active connection list - During Xbox One Call of Duty Advanced Warfare game:

     192.168.1.19:3076  - 209.170.124.117:3074  U active  TX: 1838 RX: 24 PING DST min/avg/max: 169.9/171.3/172.9 ms loss: 0%, TeliaSonera International Carrier, Demonware Limited, DUBLIN, IRELAND
     192.168.1.19:3076  -   104.40.155.49:31000 U active  TX: 987539 RX: 0 PING DST No Reply, Microsoft Corporation, Microsoft Corporation, NULL, NULL
     192.168.1.19:3076  -    2.216.45.131:3076  U active  TX: 5293 RX: 2384 PING DST min/avg/max: 39.5/45.0/61.3 ms loss: 0%, British Sky Broadcasting Limited, Sky Broadband, LONDON, UNITED KINGDOM
     192.168.1.19:3076  -    93.209.92.40:3076  U active  TX: 4403 RX: 5686 PING DST No Reply, Deutsche Telekom AG, Deutsche Telekom AG, BERLIN, GERMANY
     192.168.1.19:3076  -  151.66.151.250:3076  U active  TX: 4419 RX: 0 PING DST No Reply, WIND Telecomunicazioni S.p.A., WIND Telecomunicazioni S.p.A, COLOGNO MONZESE, ITALY
     192.168.1.19:3076  -    82.22.79.164:3076  U active  TX: 4502 RX: 0 PING DST No Reply, NTL, NTL, NORWICH, UNITED KINGDOM
     192.168.1.19:3076  -   176.26.193.37:3076  U active  TX: 5439 RX: 2432 PING DST min/avg/max: 27.9/29.4/31.4 ms loss: 0%, British Sky Broadcasting Limited, Sky Broadband, LONDON, UNITED KINGDOM
     192.168.1.19:3076  -   109.217.59.44:3076  U active  TX: 5407 RX: 2432 PING DST No Reply, Orange S.A., IP2000-ADSL-BAS BSNCY652 Nancy Bloc 1, NANCY, FRANCE
     192.168.1.19:3076  -  188.104.213.20:3076  U active  TX: 5317 RX: 2560 PING DST min/avg/max: 50.8/52.3/54.8 ms loss: 0%, Vodafone GmbH, ARCOR AG, SULZBACH, GERMANY
     192.168.1.19:3076  -    42.86.253.76:3076  U active  TX: 882 RX: 0 PING DST No Reply, CHINA169-Backbone CNCGROUP China169 Backbone, UNICOM Liaoning Province Network, SHENYANG, CHINA
     192.168.1.19:3076  -  10.188.236.191:3076  U active  TX: 900 RX: 0 PING DST No Reply, ?, ?, ?, ?
     192.168.1.19:3076  -  112.253.207.41:3076  U active  TX: 894 RX: 0 PING DST No Reply, CHINA169-Backbone CNCGROUP China169 Backbone, China Unicom Shandong province network, JINAN, CHINA
     192.168.1.19:50700 -   23.74.123.156:443   T active  TX: 107716 RX: 1869474 PING DST min/avg/max: 10.4/11.6/12.7 ms loss: 0%, Akamai International B.V., Akamai International, BV, AMSTERDAM, NETHERLANDS
     192.168.1.19:3076  -   133.5.109.150:3551  U active  TX: 810 RX: 0 PING DST No Reply, Kyushu University, Japan Network Information Center, TOKYO, JAPAN
     192.168.1.19:3076  -  227.70.120.148:31000 U active  TX: 12 RX: 0 PING DST No Reply, ?, ?, ?, ?
     192.168.1.19:50729 - 134.170.178.181:443   T active  TX: 3197 RX: 4951 PING DST min/avg/max: 157.8/158.3/158.9 ms loss: 0%, Microsoft Corporation, Microsoft Corp, REDMOND, UNITED STATES
      62.57.16.40:3076  -    192.168.1.19:3076  U active  TX: 646 RX: 691 PING SRC min/avg/max: 56.7/122.2/377.4 ms loss: 0%, Cableuropa - ONO, ONO, LLEIDA, SPAIN
     192.168.1.19:50730 - 134.170.178.181:443   T active  TX: 12001 RX: 16117 PING DST min/avg/max: 158.0/159.2/160.0 ms loss: 0%, Microsoft Corporation, Microsoft Corp, REDMOND, UNITED STATES
     192.168.1.19:50727 -   131.253.28.54:443   T active  TX: 3018 RX: 1258 PING DST min/avg/max: 159.6/160.8/161.8 ms loss: 0%, Microsoft Corporation, Microsoft Corp, REDMOND, UNITED STATES
     exec: lft -d 3389 137.135.178.35
     Tracing ....****.*......*****.********.T
     TTL LFT trace to 137.135.178.35:3389/tcp
     1  192.168.1.1 0.9ms
     2  10.240.96.1 8.3ms
     3  bmly-core-2b-xe-030-0.network.virginmedia.net (213.105.193.113) 10.1ms
     **  [neglected] no reply packets received from TTLs 4 through 6
     7  tcl5-ic-2-ae0-0.network.virginmedia.net (212.250.15.210) 19.8ms
     8  m322-mp2.cvx3-a.ltn.dial.ntli.net (213.104.85.66) 19.5ms
     9  ae7-0.lon04-96cbe-1b.ntwk.msn.net (191.234.81.158) 22.6ms
     10  ae4-0.nyc-96cbe-1a.ntwk.msn.net (204.152.141.191) 88.8ms
     11  191.234.84.140 97.8ms
     12  191.234.81.224 96.1ms
     13  ae14-0.was02-96cbe-1a.ntwk.msn.net (191.234.82.33) 96.5ms
     **  [neglected] no reply packets received from TTL 14
     15  ae31-0.ch1-96c-1b.ntwk.msn.net (191.234.82.115) 125.7ms
     **  [neglected] no reply packets received from TTLs 16 through 20
     21  100.73.132.20 114.1ms
     **  [neglected] no reply packets received from TTLs 22 through 28
     29  [target open] 137.135.178.35:3389 113.3ms

