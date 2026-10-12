# Troubleshooting

## Selectors are empty

Start Kenku FM Remote before opening the action's property inspector. Confirm
the address and port match **Settings > Remote**, then reopen the property
inspector. Version 2 selectors require Kenku FM 1.9 or newer.

## The plugin cannot connect

1. Confirm Kenku FM is running and Remote says it is started.
2. Open `http://127.0.0.1:3333/v2` in a browser on the same computer. A version
   2 server returns its version and capabilities.
3. Check that another program is not using port `3333`.
4. If you changed the address or port in Kenku FM, make the same change in the
   button's property inspector.

## Legacy actions work but scenes or tags do not

The three original actions can fall back to `/v1`. Scene, tag, sound group,
playlist stop, and library selector features require a `/v2` server from Kenku
FM 1.9 or newer.

## A button shows an old title or state

With `/v2`, the plugin reconnects to the event stream after interruptions. If a
button remains stale, verify the Remote server is reachable, temporarily remove
and re-add the action, and check whether the corresponding library item was
deleted or recreated with a new ID.

## An installer is missing from Releases

Branch builds are stored under the **Artifacts** section of
[GitHub Actions](https://github.com/dahjin/kenku-fm-stream-deck/actions/workflows/build.yml).
The Releases page is populated only by a version tag that matches both version
files.

Report reproducible plugin problems at
[dahjin/kenku-fm-stream-deck/issues](https://github.com/dahjin/kenku-fm-stream-deck/issues).
