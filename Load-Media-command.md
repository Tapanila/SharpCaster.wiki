Load media command got multiple parameters is complex. So here is documentation of all parameters.

[Supported media types](https://developers.google.com/cast/docs/media)

Here is a list of them and what they do (Bolded are required)
- **mediaUrl** 
(This is the URL where media is located, Chromecast device will open this URL on itself, so can't be localhost or etc)
- contentType (This is the MIME type of your content, default is for smooth streaming)
- metadata (Can either be Generic, Movie, Music, Photo or TV metadata. Use this to show Title, description, and information on the default Chromecast receiver application)
- streamType (This tells the chromecast is this stream live or not, defaults buffered)
- duration (Duration of the currently playing stream in seconds, defaults 0)
- customData (This is to specify custom application data structure)
- Tracks (This is to add extra audio/subtitle tracks)
- activeTrackIds (This tells chromecast which tracks should be active, for example, which subtitle tracks should be used)
- autoPlay (Should the chromecast start playing after load, default is true)
- currentTime (The point of time where chromecast starts playing video, default at 0)