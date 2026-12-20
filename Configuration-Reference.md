To not have your changes overwritten on updates, you can create a copy of `LAHEE.json` named
`LAHEE.local.json` and make your changes there.

## Config

* WebPort: the TCP port LAHEE runs under. If changed, emulator config or hexedits need to be adjusted.
* AutoSessionOnSingleUser: if only one user exists, LAHEE completely ignores authentication, and always logs the only
  existing user in, regardless of session tokens.
* LoadAsSingleSet: when true, all achievement sets will be merged to a single set.
* DisableLeaderboards: Disables all leaderboards from being tracked and from being shown in emulators.
* BadgeDirectory/DataDirectory/UserDirectory: Paths to folders LAHEE stores various files.
* PresenceHistoryLimit: The maximum number of presence (gameplay status) entries LAHEE should save. -1 for no limit.
  Might be cool to look back on the past, but set to a low number if you don't care or your save data becomes too big.
* AutoOpenBrowser: Opens your default browser with the web UI when LAHEE is started.
* RAFetch: Settings for downloading/fetching data from the official site, see [Adding achievements (from real site) -
  via LAHEE console](https://github.com/akechi-haruka/LAHEE/wiki/Adding-or-Importing-achievements#add-via-lahee-console)
    * AutoUpdateCodeNotes: Automatically updates code notes for the achievement code viewer when needed.
    * CheckSetRevisions: Checks and notifies for any data mismatch against the official server (new achievements, etc.)
  * SetRevisionCheckIncludeUnofficial: Whether to include "unofficial" achievements in the revision check.
* OBSWebsocketUrl: URL to your OBS instance for sending commands. Must not use authentication.
* LoadUnofficialAsOfficial: Send all unofficial achievements as official to the emulator. Is needed in a few emulators
  to work around them not sending Unofficial unlocks.

## Capture Triggers

To define events (like screenshots or messages to OBS), define entries in appsettings.json under "Capture" as follows:

`{
"Trigger": string,
"Parameter": string,
"Delay": number
}`

Delay is the amount of milliseconds since the achievement trigger when this event should happen. Events can happen multiple times as well, i.e. you can make a screenshot at 0ms and another one at 2000ms.

### Trigger: `Screenshot`
Parameters: "Desktop" or "Window"

Take a screenshot from either the entire desktop or the currently active Window. Screenshots are saved in the Capture directory next to LAHEE.

### Trigger: `OBSWebsocket`
Parameters: The messageType to be sent to obs-websocket. See OBS' websocket's documentation for more information.

Sends a message to OBS, mostly used with parameter "SaveReplayBuffer".