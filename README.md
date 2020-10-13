## Background and Overview
* CLIPD is a web application that will allow users to search for a PUBG gamertag and get back a list of Twitch videos that will show the moment in time during the stream that they killed by a streamer or when a streamer killed them. To get this to work, I will use the PUBG API to fetch the user by gamertag. Then I will get all the matches that the player has played in the past two weeks. For each of those matches, I will grab the telemetry events(which PUBG collects for each match, and these events holds every event that occurs in a match) where the searched user was killed or got a kill. Then with that information, for each telemetry event, I will call the TWITCH API to see if the killer or the victim has a Twitch account with the same gamertag and also if they have PUBG VODS(video-on-demands). If so, I will check if the telemetry events timestamp falls between the created_at and published_at dates of a PUBG VOD. If that rings true, then that means that telemetry event occurred on stream. I will then grab that video and show the user that video at the telemetry event timestamp.


## MVPs
* In CLIPD, users will be able to search for by PUBG gamertags
* In CLIPD, users will be able to watch themselves kill a streamer or a streamer kill them

## Architecture and Technology
* Vanilla JS
* Twitch API
* PUBG API
* SCSS

## Timeline
* 10/12/2020 - Be able to get the PUBG player, their matches, telemetry events, get PUBG videos if they exist
* 10/13/2020 - Fix CORS issues
* 10/14/2020 - Add UI loading screen for when fetching the videos
* 10/15/2020 - Add match stats for each video like the killer, victim, weapon
* 10/16/2020 - Finish styling