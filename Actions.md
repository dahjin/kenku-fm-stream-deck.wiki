# Actions

## Play Playlist

Select a playlist or a specific track from the Kenku FM library. Press the key
to begin playback. The action retains compatibility with the original version
1 playlist route.

## Control Playlist

Send a playlist playback command such as play or pause, next, previous, shuffle,
repeat, mute, or volume. Version 2 also supports stopping playlist playback.

## Play Soundboard

Select a soundboard or an individual sound. Playing a soundboard asks Kenku FM
to choose one of its sounds; selecting a sound triggers that exact item. The
action retains compatibility with the original version 1 soundboard route.

## Activate Scene

Select a scene and one of its tabs, then activate its saved music, ambience, and
random group mix. The action can also stop the currently active scene. Requires
Kenku FM 1.9 or newer.

## Toggle Playlist Tag

Select a playlist and tag. Pressing the key adds or removes that tag from the
playlist's active filter. Kenku FM uses AND matching when several tags are
selected, so every resulting track must have all selected tags. Requires Kenku
FM 1.9 or newer.

## Toggle Sound Group

Select a random sound group. Pressing the key starts or stops the group. Kenku
FM plays one member at a time, waits for its configured random delay, and then
selects another member. Requires Kenku FM 1.9 or newer.

## Live state

With a version 2 server, the plugin subscribes to `/v2/events`. Button titles,
selection lists, and active states update when Kenku FM playback or its library
changes. Unknown later event fields are ignored for forward compatibility.
