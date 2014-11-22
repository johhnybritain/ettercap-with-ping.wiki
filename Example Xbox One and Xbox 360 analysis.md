Some fun for the techies out there. I've written a tool to monitor my connection, measure ping and collect whois and geolocation data for all active connections during a game.

The below dumps are from recent games on Xbox One and Xbox 360, both games were very laggy, but still playable compared to some others. I've removed IP addresses which we are not allowed to post but you can see the IP address owner and location data. The location data is not always accurate, e.g. in the below you can see it reports an Akamai connection (HTTPS) with a location of Amsterdam but only 10ms ping, which is not possible from London, it implies a London internet POP. Akamai is content caching company and has connectivity all over the planet, and probably just register the company address in Amsterdam.

However, the location data is accurate enough to give an indication of how poor the matchmaking is for someone based in Europe. In the Xbox One example during one game I have active connections to UK, France, Spain, Italy and even have connections to Japan, China as well as the usual MS connections in the US.

You can also see from this output that it is difficult to detect dedicated servers for Xbox One, no one connection stands out with the most throughput on port 3074 or 3076. I would have expected the Demonware connection to be host since they are a video game hosting company, but the TX and RX traffic seems to low.

In contrast it is easy to spot the dedicated server for Xbox 360 (Choopa, Gameservers.com). One other interesting thing is the second line on Xbox one dump - every game seems to have a connection with high data throughput to an MS server in US, but its transmitted (TX) data only no received (R) data (are they recording my games?)

Anyone interested in playing with the tool or measuring their own connection, the tool is available on GITHHUB at the following URL: https:// github.com/johhnybritain/ettercap-with-ping

The tool is based on ettercap, which can intercept network traffic on a LAN, and is enhanced with ping, whois and geoip2. Running the tool will add some latency to your network connection but given the level of lag in the game 1 or 2ms is not going to make much difference.

Xbox One Game:

    X.X.X.X:3076  - X.X.X.X:3074  U active  TX: 1838 RX: 24 PING DST min/avg/max: 169.9/171.3/172.9 ms loss: 0%, TeliaSonera International Carrier, Demonware Limited, DUBLIN, IRELAND
    X.X.X.X:3076  - X.X.X.X:31000 U active  TX: 987539 RX: 0 PING DST No Reply, Microsoft Corporation, Microsoft Corporation, NULL, NULL
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 5293 RX: 2384 PING DST min/avg/max: 39.5/45.0/61.3 ms loss: 0%, British Sky Broadcasting Limited, Sky Broadband, LONDON, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 4403 RX: 5686 PING DST No Reply, Deutsche Telekom AG, Deutsche Telekom AG, BERLIN, GERMANY
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 4419 RX: 0 PING DST No Reply, WIND Telecomunicazioni S.p.A., WIND Telecomunicazioni S.p.A, COLOGNO MONZESE, ITALY
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 4502 RX: 0 PING DST No Reply, NTL, NTL, NORWICH, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 5439 RX: 2432 PING DST min/avg/max: 27.9/29.4/31.4 ms loss: 0%, British Sky Broadcasting Limited, Sky Broadband, LONDON, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 5407 RX: 2432 PING DST No Reply, Orange S.A., IP2000-ADSL-BAS BSNCY652 Nancy Bloc 1, NANCY, FRANCE
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 5317 RX: 2560 PING DST min/avg/max: 50.8/52.3/54.8 ms loss: 0%, Vodafone GmbH, ARCOR AG, SULZBACH, GERMANY
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 882 RX: 0 PING DST No Reply, CHINA169-Backbone CNCGROUP China169 Backbone, UNICOM Liaoning Province Network, SHENYANG, CHINA
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 900 RX: 0 PING DST No Reply, ?, ?, ?, ?
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 894 RX: 0 PING DST No Reply, CHINA169-Backbone CNCGROUP China169 Backbone, China Unicom Shandong province network, JINAN, CHINA
    X.X.X.X:50700 - X.X.X.X:443   T active  TX: 107716 RX: 1869474 PING DST min/avg/max: 10.4/11.6/12.7 ms loss: 0%, Akamai International B.V., Akamai International, BV, AMSTERDAM, NETHERLANDS
    X.X.X.X:3076  - X.X.X.X:3551  U active  TX: 810 RX: 0 PING DST No Reply, Kyushu University, Japan Network Information Center, TOKYO, JAPAN
    X.X.X.X:3076  - X.X.X.X:31000 U active  TX: 12 RX: 0 PING DST No Reply, ?, ?, ?, ?
    X.X.X.X:50729 - X.X.X.X:443   T active  TX: 3197 RX: 4951 PING DST min/avg/max: 157.8/158.3/158.9 ms loss: 0%, Microsoft Corporation, Microsoft Corp, REDMOND, UNITED STATES
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 646 RX: 691 PING SRC min/avg/max: 56.7/122.2/377.4 ms loss: 0%, Cableuropa - ONO, ONO, LLEIDA, SPAIN
    X.X.X.X:50730 - X.X.X.X:443   T active  TX: 12001 RX: 16117 PING DST min/avg/max: 158.0/159.2/160.0 ms loss: 0%, Microsoft Corporation, Microsoft Corp, REDMOND, UNITED STATES
    X.X.X.X:50727 - X.X.X.X:443   T active  TX: 3018 RX: 1258 PING DST min/avg/max: 159.6/160.8/161.8 ms loss: 0%, Microsoft Corporation, Microsoft Corp, REDMOND, UNITED STATES

Xbox 360 Game:


    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 1057261 RX: 772891 PING DST min/avg/max: 10.9/12.3/16.9 ms loss: 0%, Choopa, LLC, GameServers.com, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 3128 RX: 2456 PING SRC No Reply, BT Public Internet Service, BT-CENTRAL-PLUS IP pools, LEICESTER, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 30528 RX: 66936 PING SRC No Reply, NTL, WOLVERHAMPTON, WOKING, UNITED KINGDOM
    X.X.X.X:31577 - X.X.X.X:25219 U active  TX: 3064 RX: 2456 PING SRC No Reply, NTL, NTL, LEICESTER, UNITED KINGDOM
    X.X.X.X:9155  - X.X.X.X:25219 U active  TX: 3000 RX: 2456 PING SRC No Reply, NTL, WOLVERHAMPTON, WOKING, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 3000 RX: 2488 PING SRC No Reply, NTL, KNOWSLEY, WOKING, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 3000 RX: 2488 PING SRC No Reply, NTL, NTL, LEICESTER, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 1664 RX: 1408 PING SRC min/avg/max: 50.9/52.8/54.9 ms loss: 0%, TELEFONICA DE ESPANA, Red de servicios IP, MADRID, SPAIN
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 1592 RX: 1336 PING SRC min/avg/max: 41.3/43.2/49.2 ms loss: 0%, Vodafone GmbH, ARCOR AG, KOBLENZ, GERMANY
