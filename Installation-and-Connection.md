# Installation and connection

## Install

1. Download the `.streamDeckPlugin` installer from
   [GitHub Releases](https://github.com/dahjin/kenku-fm-stream-deck/releases).
   For unreleased changes, download the artifact from a successful
   [Actions run](https://github.com/dahjin/kenku-fm-stream-deck/actions/workflows/build.yml).
2. Open the `.streamDeckPlugin` file and approve installation in Stream Deck.
3. Confirm **Kenku FM** appears in the Stream Deck action list.

Stream Deck 6.4 or newer is required.

## Start Kenku FM Remote

1. Open the compatible
   [dahjin/kenku-fm](https://github.com/dahjin/kenku-fm) application.
2. Open **Settings > Remote**.
3. Keep the default address `127.0.0.1` and port `3333`, unless another local
   configuration is required.
4. Select **Start Remote**.

## Configure a button

Drag a Kenku FM action onto a Stream Deck key. In its property inspector, enter
the Remote address and port, then select the desired library item or command.
Version 2 selectors populate from the running Kenku FM library, so start Remote
before configuring the button.

The Remote server has no authentication. Keep it bound to `127.0.0.1` unless
every device that can reach the selected network interface is trusted.
