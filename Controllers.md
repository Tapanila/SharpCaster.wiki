Controllers are an abstraction over channels. One controller normally combines multiple channels and hides the implementation logic that there are multiple channels.

- **BaseController** (Only meant to be inherited, provides basic logic shared between all controllers)
- **BaseMediaController** (Only meant to be inherited, provides basic logic shared between all media controllers)
- **PlexController** (Use this to control Plex chromecast application)
- **SharCasterDemoContoller** (Use this to start SharpCaster application and control it)
- **WebController** (Use this to cast web pages to chromecast)
- **YouTubeContoller** (Use this to start youtube session on chromecast)

# Default application ids
- Plex (9AC194DC)
- SharpCaster Demo (B3419EF5)
- Web (5CB45E5A)
- YouTube (233637DE)