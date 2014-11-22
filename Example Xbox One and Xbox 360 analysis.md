Some fun for the techies out there. I've written a tool to monitor my connection, measure ping and collect whois and geolocation data for all active connections during a game.

The below dumps are from recent games on Xbox One and Xbox 360, both games were very laggy, but still playable compared to some others. I've removed IP addresses which we are not allowed to post but you can see the IP address owner and location data. The location data is not always accurate, e.g. in the below you can see it reports an Akamai connection (HTTPS) with a location of Amsterdam but only 10ms ping, which is not possible from London, it implies a London internet POP. Akamai is content caching company and has connectivity all over the planet, and probably just register the company address in Amsterdam.

However, the location data is accurate enough to give an indication of how poor the matchmaking is for someone based in Europe. In the Xbox One example during one game I have active connections to UK, France, Spain, Italy and even have connections to Japan, China as well as the usual MS connections in the US.

You can also see from this output that it is difficult to detect dedicated servers for Xbox One, no one connection stands out with the most throughput on port 3074 or 3076. I would have expected the Demonware connection to be host since they are a video game hosting company, but the TX and RX traffic seems too low.

In contrast it is easy to spot the dedicated server for Xbox 360 (Choopa, Gameservers.com). One other interesting thing is the second line on Xbox one dump - every game seems to have a connection with high data throughput to an MS server in US, but its transmitted (TX) data only no received (RX) data (are they recording my games?)

Anyone interested in playing with the tool or measuring their own connection, the tool is available on GITHHUB at the following URL: https:// github.com/johhnybritain/ettercap-with-ping

The tool is based on ettercap, which can intercept network traffic on a LAN, and is enhanced with ping, whois and geoip2. Running the tool will add some latency to your network connection but given the level of lag in the game 1 or 2ms is not going to make much difference.

WARNING: This is only for those that know what they are doing, it could break your network and make your gaming experience worse. 

Xbox One Games:

LAGGY GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 80 RX: 1036 PING DST min/avg/max: 10.5/12.1/15.6 ms loss: 0%, Choopa, LLC, GameServers.com, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 168 RX: 0 PING SRC No Reply, BT Public Internet Service, BT-CENTRAL-PLUS IP pools, LEICESTER, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 72 RX: 0 PING SRC No Reply, NTL, WOLVERHAMPTON, WOKING, UNITED KINGDOM
    X.X.X.X:31577 - X.X.X.X:25219 U active  TX: 72 RX: 0 PING SRC No Reply, NTL, NTL, LEICESTER, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 171 RX: 0 PING SRC No Reply, Demonware Limited, Demonware Limited, DUBLIN, IRELAND

LAGGY GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 502584 RX: 388399 PING DST min/avg/max: 10.9/11.7/13.0 ms loss: 0%, Choopa, LLC, GameServers.com, LONDON, UNITED KINGDOM


LAGGY GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 1057261 RX: 772891 PING DST min/avg/max: 10.9/12.3/16.9 ms loss: 0%, Choopa, LLC, GameServers.com, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 3128 RX: 2456 PING SRC No Reply, BT Public Internet Service, BT-CENTRAL-PLUS IP pools, LEICESTER, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 30528 RX: 66936 PING SRC No Reply, NTL, WOLVERHAMPTON, WOKING, UNITED KINGDOM
    X.X.X.X:31577 - X.X.X.X:25219 U active  TX: 3064 RX: 2456 PING SRC No Reply, NTL, NTL, LEICESTER, UNITED KINGDOM
    X.X.X.X:9155  - X.X.X.X:25219 U active  TX: 3000 RX: 2456 PING SRC No Reply, NTL, WOLVERHAMPTON, WOKING, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 3000 RX: 2488 PING SRC No Reply, NTL, KNOWSLEY, WOKING, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 3000 RX: 2488 PING SRC No Reply, NTL, NTL, LEICESTER, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 1664 RX: 1408 PING SRC min/avg/max: 50.9/52.8/54.9 ms loss: 0%, TELEFONICA DE ESPANA, Red de servicios IP, MADRID, SPAIN
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 1592 RX: 1336 PING SRC min/avg/max: 41.3/43.2/49.2 ms loss: 0%, Vodafone GmbH, ARCOR AG, KOBLENZ, GERMANY

GOOD GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 1287669 RX: 964793 PING DST min/avg/max: 9.6/11.5/13.8 ms loss: 0%, Choopa, LLC, GameServers.com, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 4104 RX: 3296 PING SRC No Reply, BT Public Internet Service, BT-CENTRAL-PLUS IP pools, LEICESTER, UNITED KINGDOM

LAGGY GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 26287 RX: 72212 PING DST min/avg/max: 164.0/170.6/185.0 ms loss: 0%, Microsoft Corporation, Microsoft Corporation, REDMOND, UNITED STATES
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1324 PING DST min/avg/max: 24.4/27.2/31.7 ms loss: 0%, Telenet N.V., Telenet operaties N.V., MECHELEN, BELGIUM
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1356 PING DST No Reply, Ziggo B.V., Ziggo Consumers, DEN HAAG, NETHERLANDS
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1324 PING DST No Reply, PT, NL-PMG-ADSL ADSL15, AMERSFOORT, NETHERLANDS
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1690 PING DST No Reply, TalkTalk Communications Limited, Opal Telecom DSL, MANCHESTER, UNITED KINGDOM
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1122 PING DST No Reply, Bouygues Telecom S.A., BOUYGTEL-ISP-WIRELINE Pool for Broadband DSL customers, LONGUEVILLE, FRANCE
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 2268 PING DST min/avg/max: 66.4/67.5/70.2 ms loss: 0%, British Sky Broadcasting Limited, Easynet Ltd, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 2096 RX: 324 PING SRC No Reply, Ziggo B.V., Ziggo Consumers, GRONINGEN, NETHERLANDS
    X.X.X.X:53    - X.X.X.X:1256  U active  TX: 2801 RX: 513 PING DST No Reply
    X.X.X.X:32364 - X.X.X.X:80    T active  TX: 3835 RX: 1069951 PING DST min/avg/max: 11.0/11.6/12.3 ms loss: 0%, NTL, NTL, CRAWLEY, UNITED KINGDOM
    X.X.X.X:64654 - X.X.X.X:80    T active  TX: 2448 RX: 666006 PING DST min/avg/max: 10.3/12.6/16.6 ms loss: 0%, NTL, NTL, CRAWLEY, UNITED KINGDOM
    X.X.X.X:35664 - X.X.X.X:443   T active  TX: 831 RX: 3660 PING DST No Reply, Microsoft Corporation, Microsoft Limited, DUBLIN, IRELAND
    X.X.X.X:21317 - X.X.X.X:443   T active  TX: 991 RX: 5737 PING DST min/avg/max: 163.8/181.8/249.6 ms loss: 0%, Microsoft Corporation, Microsoft Corp, CHICAGO, UNITED STATES

LAGGY GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 26287 RX: 72212 PING DST min/avg/max: 164.0/170.6/185.0 ms loss: 0%, Microsoft Corporation, Microsoft Corporation, REDMOND, UNITED STATES
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1324 PING DST min/avg/max: 24.4/27.2/31.7 ms loss: 0%, Telenet N.V., Telenet operaties N.V., MECHELEN, BELGIUM
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1356 PING DST No Reply, Ziggo B.V., Ziggo Consumers, DEN HAAG, NETHERLANDS
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1324 PING DST No Reply, PT, NL-PMG-ADSL ADSL15, AMERSFOORT, NETHERLANDS
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1690 PING DST No Reply, TalkTalk Communications Limited, Opal Telecom DSL, MANCHESTER, UNITED KINGDOM
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1122 PING DST No Reply, Bouygues Telecom S.A., BOUYGTEL-ISP-WIRELINE Pool for Broadband DSL customers, LONGUEVILLE, FRANCE
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 2268 PING DST min/avg/max: 66.4/67.5/70.2 ms loss: 0%, British Sky Broadcasting Limited, Easynet Ltd, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 2096 RX: 324 PING SRC No Reply, Ziggo B.V., Ziggo Consumers, GRONINGEN, NETHERLANDS
    X.X.X.X:53    - X.X.X.X:1256  U active  TX: 2801 RX: 513 PING DST No Reply
    X.X.X.X:32364 - X.X.X.X:80    T active  TX: 3835 RX: 1069951 PING DST min/avg/max: 11.0/11.6/12.3 ms loss: 0%, NTL, NTL, CRAWLEY, UNITED KINGDOM
    X.X.X.X:64654 - X.X.X.X:80    T active  TX: 2448 RX: 666006 PING DST min/avg/max: 10.3/12.6/16.6 ms loss: 0%, NTL, NTL, CRAWLEY, UNITED KINGDOM
    X.X.X.X:35664 - X.X.X.X:443   T active  TX: 831 RX: 3660 PING DST No Reply, Microsoft Corporation, Microsoft Limited, DUBLIN, IRELAND
    X.X.X.X:21317 - X.X.X.X:443   T active  TX: 991 RX: 5737 PING DST min/avg/max: 163.8/181.8/249.6 ms loss: 0%, Microsoft Corporation, Microsoft Corp, CHICAGO, UNITED STATES

LAGGY GAME:

    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 356250 RX: 222851 PING SRC min/avg/max: 12.7/15.7/19.2 ms loss: 0%, Choopa, LLC, GameServers.com, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 3558 RX: 592 PING SRC min/avg/max: 34.1/38.0/42.3 ms loss: 0%, British Sky Broadcasting Limited, British Sky Broadcasting Limited, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 1810 RX: 1076 PING SRC No Reply, Orange S.A., IP2000-ADSL-BAS BSSTR553 Strasbourg Bloc 2, STRASBOURG, FRANCE

LAGGY GAME:

    X.X.X.X:443   - X.X.X.X:50958 T active  TX: 16570 RX: 4142 PING SRC No Reply, Microsoft Corporation, Microsoft Corporation, REDMOND, UNITED STATES
    X.X.X.X:57346 - X.X.X.X:3074  T active  TX: 33781 RX: 134090 PING DST No Reply, Demonware Limited, Demonware Limited, DUBLIN, IRELAND
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 115608 RX: 118302 PING DST min/avg/max: 28.7/30.3/31.6 ms loss: 0%, Societe Francaise du Radiotelephone S.A, Dynamic IP, BOULOGNE-BILLANCOURT, FRANCE
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 9809 RX: 154160 PING DST No Reply, BT Public Internet Service, BT-Central-Plus, LONDON, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 13667 RX: 10320 PING DST No Reply, BT Public Internet Service, BT Infrastructure Layer, LONDON, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 13833 RX: 125136 PING DST min/avg/max: 21.1/27.5/48.3 ms loss: 0%, British Sky Broadcasting Limited, Sky Broadband, LONDON, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 9684 RX: 8160 PING DST No Reply, Orange S.A., IP2000-ADSL-BAS BSROU653 Rouen Bloc 1, ROUEN, FRANCE
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 12149 RX: 9048 PING DST No Reply, Deutsche Telekom AG, Deutsche Telekom AG, BENSHEIM, GERMANY
    X.X.X.X:3076  - X.X.X.X:31001 U active  TX: 2248131 RX: 0 PING DST No Reply, Microsoft Corporation, Microsoft Corp, CHICAGO, UNITED STATES
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 1836 RX: 0 PING DST No Reply, ?, ?, ?, ?
    X.X.X.X:24470 - X.X.X.X:3076  U active  TX: 10427 RX: 7013 PING SRC No Reply, TalkTalk Communications Limited, TalkTalk B2C Dynamic Range, MANCHESTER, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:24470 U active  TX: 1050 RX: 0 PING DST No Reply, Indiana University, Indiana University, BLOOMINGTON, UNITED STATES
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 7284 RX: 6144 PING DST No Reply, BT Public Internet Service, BT-CENTRAL-PLUS IP pools, MAIDSTONE, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 7566 RX: 6528 PING DST No Reply, NTL, Virgin Media Limited, HOOK, UNITED KINGDOM
    X.X.X.X:51225 - X.X.X.X:443   T active  TX: 9677 RX: 7790 PING DST min/avg/max: 165.1/169.2/180.6 ms loss: 0%, Microsoft Corporation, Microsoft Corp, REDMOND, UNITED STATES
    X.X.X.X:51226 - X.X.X.X:443   T active  TX: 41724 RX: 16320 PING DST min/avg/max: 135.5/136.7/138.4 ms loss: 0%, Microsoft Corporation, General placeholder reference for all IPv4 addresses, SAO PAULO, BRAZIL
    X.X.X.X:51230 - X.X.X.X:443   T active  TX: 12455 RX: 8401 PING DST min/avg/max: 166.2/167.1/168.1 ms loss: 0%, Microsoft Corporation, Microsoft Corp, REDMOND, UNITED STATES
    X.X.X.X:51233 - X.X.X.X:443   T active  TX: 21327 RX: 22989 PING DST min/avg/max: 135.4/137.3/138.5 ms loss: 0%, Microsoft Corporation, General placeholder reference for all IPv4 addresses, SAO PAULO, BRAZIL
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 29 RX: 0 PING DST No Reply, ?, ?, ?, ?
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 29 RX: 0 PING DST No Reply, ?, ?, ?, ?
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 24 RX: 0 PING DST No Reply, R Cable y Telecomunicaciones Galicia, S.A., R Cable y Telecomunicaciones Galicia S.A., A CORUNA, SPAIN
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 30 RX: 0 PING DST No Reply, China TieTong Telecommunications Corporation, China TieTong Telecommunications Corporation, BEIJING, CHINA
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 30 RX: 0 PING DST No Reply, ?, ?, ?, ?
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 42 RX: 0 PING DST No Reply, ?, ?, ?, /

Xbox 360 Games:

LAGGY GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 80 RX: 1036 PING DST min/avg/max: 10.5/12.1/15.6 ms loss: 0%, Choopa, LLC, GameServers.com, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 168 RX: 0 PING SRC No Reply, BT Public Internet Service, BT-CENTRAL-PLUS IP pools, LEICESTER, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 72 RX: 0 PING SRC No Reply, NTL, WOLVERHAMPTON, WOKING, UNITED KINGDOM
    X.X.X.X:31577 - X.X.X.X:25219 U active  TX: 72 RX: 0 PING SRC No Reply, NTL, NTL, LEICESTER, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 171 RX: 0 PING SRC No Reply, Demonware Limited, Demonware Limited, DUBLIN, IRELAND

LAGGY GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 502584 RX: 388399 PING DST min/avg/max: 10.9/11.7/13.0 ms loss: 0%, Choopa, LLC, GameServers.com, LONDON, UNITED KINGDOM

LAGGY GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 1057261 RX: 772891 PING DST min/avg/max: 10.9/12.3/16.9 ms loss: 0%, Choopa, LLC, GameServers.com, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 3128 RX: 2456 PING SRC No Reply, BT Public Internet Service, BT-CENTRAL-PLUS IP pools, LEICESTER, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 30528 RX: 66936 PING SRC No Reply, NTL, WOLVERHAMPTON, WOKING, UNITED KINGDOM
    X.X.X.X:31577 - X.X.X.X:25219 U active  TX: 3064 RX: 2456 PING SRC No Reply, NTL, NTL, LEICESTER, UNITED KINGDOM
    X.X.X.X:9155  - X.X.X.X:25219 U active  TX: 3000 RX: 2456 PING SRC No Reply, NTL, WOLVERHAMPTON, WOKING, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 3000 RX: 2488 PING SRC No Reply, NTL, KNOWSLEY, WOKING, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 3000 RX: 2488 PING SRC No Reply, NTL, NTL, LEICESTER, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 1664 RX: 1408 PING SRC min/avg/max: 50.9/52.8/54.9 ms loss: 0%, TELEFONICA DE ESPANA, Red de servicios IP, MADRID, SPAIN
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 1592 RX: 1336 PING SRC min/avg/max: 41.3/43.2/49.2 ms loss: 0%, Vodafone GmbH, ARCOR AG, KOBLENZ, GERMANY

GOOD GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 1287669 RX: 964793 PING DST min/avg/max: 9.6/11.5/13.8 ms loss: 0%, Choopa, LLC, GameServers.com, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 4104 RX: 3296 PING SRC No Reply, BT Public Internet Service, BT-CENTRAL-PLUS IP pools, LEICESTER, UNITED KINGDOM

LAGGY GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 26287 RX: 72212 PING DST min/avg/max: 164.0/170.6/185.0 ms loss: 0%, Microsoft Corporation, Microsoft Corporation, REDMOND, UNITED STATES
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1324 PING DST min/avg/max: 24.4/27.2/31.7 ms loss: 0%, Telenet N.V., Telenet operaties N.V., MECHELEN, BELGIUM
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1356 PING DST No Reply, Ziggo B.V., Ziggo Consumers, DEN HAAG, NETHERLANDS
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1324 PING DST No Reply, PT, NL-PMG-ADSL ADSL15, AMERSFOORT, NETHERLANDS
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1690 PING DST No Reply, TalkTalk Communications Limited, Opal Telecom DSL, MANCHESTER, UNITED KINGDOM
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1122 PING DST No Reply, Bouygues Telecom S.A., BOUYGTEL-ISP-WIRELINE Pool for Broadband DSL customers, LONGUEVILLE, FRANCE
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 2268 PING DST min/avg/max: 66.4/67.5/70.2 ms loss: 0%, British Sky Broadcasting Limited, Easynet Ltd, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 2096 RX: 324 PING SRC No Reply, Ziggo B.V., Ziggo Consumers, GRONINGEN, NETHERLANDS
    X.X.X.X:53    - X.X.X.X:1256  U active  TX: 2801 RX: 513 PING DST No Reply
    X.X.X.X:32364 - X.X.X.X:80    T active  TX: 3835 RX: 1069951 PING DST min/avg/max: 11.0/11.6/12.3 ms loss: 0%, NTL, NTL, CRAWLEY, UNITED KINGDOM
    X.X.X.X:64654 - X.X.X.X:80    T active  TX: 2448 RX: 666006 PING DST min/avg/max: 10.3/12.6/16.6 ms loss: 0%, NTL, NTL, CRAWLEY, UNITED KINGDOM
    X.X.X.X:35664 - X.X.X.X:443   T active  TX: 831 RX: 3660 PING DST No Reply, Microsoft Corporation, Microsoft Limited, DUBLIN, IRELAND
    X.X.X.X:21317 - X.X.X.X:443   T active  TX: 991 RX: 5737 PING DST min/avg/max: 163.8/181.8/249.6 ms loss: 0%, Microsoft Corporation, Microsoft Corp, CHICAGO, UNITED STATES

LAGGY GAME:

    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 26287 RX: 72212 PING DST min/avg/max: 164.0/170.6/185.0 ms loss: 0%, Microsoft Corporation, Microsoft Corporation, REDMOND, UNITED STATES
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1324 PING DST min/avg/max: 24.4/27.2/31.7 ms loss: 0%, Telenet N.V., Telenet operaties N.V., MECHELEN, BELGIUM
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1356 PING DST No Reply, Ziggo B.V., Ziggo Consumers, DEN HAAG, NETHERLANDS
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1324 PING DST No Reply, PT, NL-PMG-ADSL ADSL15, AMERSFOORT, NETHERLANDS
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1690 PING DST No Reply, TalkTalk Communications Limited, Opal Telecom DSL, MANCHESTER, UNITED KINGDOM
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 1122 PING DST No Reply, Bouygues Telecom S.A., BOUYGTEL-ISP-WIRELINE Pool for Broadband DSL customers, LONGUEVILLE, FRANCE
    X.X.X.X:25219 - X.X.X.X:3074  U active  TX: 520 RX: 2268 PING DST min/avg/max: 66.4/67.5/70.2 ms loss: 0%, British Sky Broadcasting Limited, Easynet Ltd, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 2096 RX: 324 PING SRC No Reply, Ziggo B.V., Ziggo Consumers, GRONINGEN, NETHERLANDS
    X.X.X.X:53    - X.X.X.X:1256  U active  TX: 2801 RX: 513 PING DST No Reply
    X.X.X.X:32364 - X.X.X.X:80    T active  TX: 3835 RX: 1069951 PING DST min/avg/max: 11.0/11.6/12.3 ms loss: 0%, NTL, NTL, CRAWLEY, UNITED KINGDOM
    X.X.X.X:64654 - X.X.X.X:80    T active  TX: 2448 RX: 666006 PING DST min/avg/max: 10.3/12.6/16.6 ms loss: 0%, NTL, NTL, CRAWLEY, UNITED KINGDOM
    X.X.X.X:35664 - X.X.X.X:443   T active  TX: 831 RX: 3660 PING DST No Reply, Microsoft Corporation, Microsoft Limited, DUBLIN, IRELAND
    X.X.X.X:21317 - X.X.X.X:443   T active  TX: 991 RX: 5737 PING DST min/avg/max: 163.8/181.8/249.6 ms loss: 0%, Microsoft Corporation, Microsoft Corp, CHICAGO, UNITED STATES

LAGGY GAME:

    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 356250 RX: 222851 PING SRC min/avg/max: 12.7/15.7/19.2 ms loss: 0%, Choopa, LLC, GameServers.com, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 3558 RX: 592 PING SRC min/avg/max: 34.1/38.0/42.3 ms loss: 0%, British Sky Broadcasting Limited, British Sky Broadcasting Limited, LONDON, UNITED KINGDOM
    X.X.X.X:3074  - X.X.X.X:25219 U active  TX: 1810 RX: 1076 PING SRC No Reply, Orange S.A., IP2000-ADSL-BAS BSSTR553 Strasbourg Bloc 2, STRASBOURG, FRANCE

LAGGY GAME:

    X.X.X.X:443   - X.X.X.X:50958 T active  TX: 16570 RX: 4142 PING SRC No Reply, Microsoft Corporation, Microsoft Corporation, REDMOND, UNITED STATES
    X.X.X.X:57346 - X.X.X.X:3074  T active  TX: 33781 RX: 134090 PING DST No Reply, Demonware Limited, Demonware Limited, DUBLIN, IRELAND
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 115608 RX: 118302 PING DST min/avg/max: 28.7/30.3/31.6 ms loss: 0%, Societe Francaise du Radiotelephone S.A, Dynamic IP, BOULOGNE-BILLANCOURT, FRANCE
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 9809 RX: 154160 PING DST No Reply, BT Public Internet Service, BT-Central-Plus, LONDON, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 13667 RX: 10320 PING DST No Reply, BT Public Internet Service, BT Infrastructure Layer, LONDON, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 13833 RX: 125136 PING DST min/avg/max: 21.1/27.5/48.3 ms loss: 0%, British Sky Broadcasting Limited, Sky Broadband, LONDON, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 9684 RX: 8160 PING DST No Reply, Orange S.A., IP2000-ADSL-BAS BSROU653 Rouen Bloc 1, ROUEN, FRANCE
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 12149 RX: 9048 PING DST No Reply, Deutsche Telekom AG, Deutsche Telekom AG, BENSHEIM, GERMANY
    X.X.X.X:3076  - X.X.X.X:31001 U active  TX: 2248131 RX: 0 PING DST No Reply, Microsoft Corporation, Microsoft Corp, CHICAGO, UNITED STATES
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 1836 RX: 0 PING DST No Reply, ?, ?, ?, ?
    X.X.X.X:24470 - X.X.X.X:3076  U active  TX: 10427 RX: 7013 PING SRC No Reply, TalkTalk Communications Limited, TalkTalk B2C Dynamic Range, MANCHESTER, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:24470 U active  TX: 1050 RX: 0 PING DST No Reply, Indiana University, Indiana University, BLOOMINGTON, UNITED STATES
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 7284 RX: 6144 PING DST No Reply, BT Public Internet Service, BT-CENTRAL-PLUS IP pools, MAIDSTONE, UNITED KINGDOM
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 7566 RX: 6528 PING DST No Reply, NTL, Virgin Media Limited, HOOK, UNITED KINGDOM
    X.X.X.X:51225 - X.X.X.X:443   T active  TX: 9677 RX: 7790 PING DST min/avg/max: 165.1/169.2/180.6 ms loss: 0%, Microsoft Corporation, Microsoft Corp, REDMOND, UNITED STATES
    X.X.X.X:51226 - X.X.X.X:443   T active  TX: 41724 RX: 16320 PING DST min/avg/max: 135.5/136.7/138.4 ms loss: 0%, Microsoft Corporation, General placeholder reference for all IPv4 addresses, SAO PAULO, BRAZIL
    X.X.X.X:51230 - X.X.X.X:443   T active  TX: 12455 RX: 8401 PING DST min/avg/max: 166.2/167.1/168.1 ms loss: 0%, Microsoft Corporation, Microsoft Corp, REDMOND, UNITED STATES
    X.X.X.X:51233 - X.X.X.X:443   T active  TX: 21327 RX: 22989 PING DST min/avg/max: 135.4/137.3/138.5 ms loss: 0%, Microsoft Corporation, General placeholder reference for all IPv4 addresses, SAO PAULO, BRAZIL
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 29 RX: 0 PING DST No Reply, ?, ?, ?, ?
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 29 RX: 0 PING DST No Reply, ?, ?, ?, ?
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 24 RX: 0 PING DST No Reply, R Cable y Telecomunicaciones Galicia, S.A., R Cable y Telecomunicaciones Galicia S.A., A CORUNA, SPAIN
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 30 RX: 0 PING DST No Reply, China TieTong Telecommunications Corporation, China TieTong Telecommunications Corporation, BEIJING, CHINA
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 30 RX: 0 PING DST No Reply, ?, ?, ?, ?
    X.X.X.X:3076  - X.X.X.X:3076  U active  TX: 42 RX: 0 PING DST No Reply, ?, ?, ?, /
