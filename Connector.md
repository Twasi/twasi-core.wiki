# Twasi-Twitch-Connector
Until now we connected to the Twitch IRC via sockets directly from Twasi-Core. Although this works and is very simple, it has massive problems when it comes down to scaling.

For example every time someone restarts the bot (for example because of a bug or deployment), the bot needs to disconnect from each and every socket and reconnect. That is not a problem for approx. 100 users, since it only takes about one minute (that's one minute downtime every restart, although). But imagine if it were 1000 users. 10 minutes is a lot!

## Introducing Twasi-Twitch-Connector

- \[Me\]: Hey Twasi, please reduce the loading time from 10 minutes to 10 seconds. Ohh and when you're on it, please also not make starting time dependent on number of users. 
- \[Twasi-Twitch-Connector\]: Ok!

By separating the connection to Twitch IRC, we gain several advantages:
- We can restart Twasi-Core without bothering about reconnecting etc. since the connector stays connected.
- Even if we restart and a messages comes in at that exact moment, it gets queued and will still be handled! Wow!