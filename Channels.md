# Channels
Handles cast messages for a specific sender and namespace (it is a point to point communications channel). [More information](https://developers.google.com/cast/docs/reference/receiver/cast.receiver.CastChannel)

Normally you do not talk directly with channels since you use Controllers.

This SDK by default enables all 4 basic channels and they are bolded on the listing below.

## Channels that are in the project
- **Connection channel** (Responsible for opening initial connection to Chromecast)
- **Heartbeat channel** (Response to Pong message with Ping every 5 seconds, if not chromecast closes socket)
- **Receiver channel** (Receives ChromecastStatus, volume, starting and stopping application)
- **Media channel** (Receives MediaStatus, Responsible for all media controls)
- Plex Channel (Same as media channel but in Plex namespace)
- Web Channel (Custom channel that talks to app with id 5CB45E5A and allows loading web pages into chromecast)
- YouTube channel (Custom channel that allows starting youtube session on Chromecast)
# Channel namespaces
- Connection channel (urn:x-cast:com.google.cast.tp.connection)
- Heartbeat channel (urn:x-cast:com.google.cast.tp.heartbeat)
- Receiver Channel (urn:x-cast:com.google.cast.receiver)
- Media Channel (urn:x-cast:com.google.cast.media)
- Plex Channel (urn:x-cast:plex)
- Web Channel (urn:x-cast:com.url.cast)
- YouTube Channel (urn:x-cast:com.google.youtube.mdx)
# Custom channels
If you need a custom channel to support operations for your specific application need just implement ChromecastChannel class, best example of very simple implementation would be WebChannel