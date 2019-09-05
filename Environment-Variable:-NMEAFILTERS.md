NMEAFILTERS is an environment variable and/or Application.userProperties() that contains a set of NMEA sentence prefixes that will be white listed or black listed. One or more filters may be given provided that they are separated by semicolon ( `;` ).

Here are some examples:

 - `$` - Accept all NMEA messages
 - `!$` - Reject all NMEA messages
 - `$GP;!$` - Accept only GPS messages, reject all other messages
 - `$GN;!$` - Accept only GNSS messages, reject all other messages
 - `$GL;!$` - Accept only GLONASS messages, reject all other messages
 - `$BD;!$` - Accept only Beidou messages, reject all other messages
 - `$GN;$GL;!$` - Accept both GNSS and GLONASS messages, reject all other messages
 - `!$GP;$` - Reject all GPS messages, accept all other messages
 - `!$BD;$` - Reject all Beidou messages, accept all other messages

You will need to restart ArcPad to pick up changes to the NMEAFILTERS environment variable. `Application.userProperties("NMEAFILTERS")` can be modified whilst ArcPad is running. The best indicator of NMEAFILTERS is to observe what happens to the GPS Skyplot. It should include satellites from the constellations that you've white listed.