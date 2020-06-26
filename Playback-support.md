# Playback support

While almost all players implement basic features of the [Media API](https://developer.android.com/guide/topics/media-apps/media-apps-overview) (and thus, make it possible to record bookmarks), playing back a previously recorded audio bookmark is sometimes impossible, for one of two reasons:

1. The `MediaMetadata` object provided by the `MediaController.Callback.onPlaybackStateChanged()` callback does not provide any media ID (using `MediaMetadata.getString(MediaMetadata.METADATA_KEY_MEDIA_ID)`). This is too bad, because such a media ID is usually a globally unique identifier that can be used to start playback of an audio track, using `MediaController.TransportControls.playFromMediaId()`.
2. With a media ID missing, you can still try to use the `MediaController.TransportControls.playFromSearch(String query, Bundle extras)`. However, it's undocumented what exactly should be given to this function (just the name of the track? track + album? Separated by what?).

# Supported apps
| App name | Package | Supports play from media ID | Supports play from meta-data | Last tested on |
|----------|---------|-----------------------------|------------------------------|----------------|
| PocketCasts | au.com.shiftyjelly.pocketcasts | Yes |    ??                      | 2020-06-25     |
|          |         |                             |                              |                |
|          |         |                             |                              |                |

# Unsupported apps

# Apps still to be tested
...