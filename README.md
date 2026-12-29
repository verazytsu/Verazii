# Verazii

A local-first Spotify companion for synchronized lyrics, Discord Rich Presence, and Spicetify management.

## Download for Windows

**[⬇️ Download the latest Verazii installer](https://github.com/verazytsu/Verazii/releases/latest)**

Open the latest release and download the Windows installer under **Assets**.

> **Recommendation:** If you're choosing between the newer **0.4.1 (beta)** and **0.4.0**, try **0.4.1 (beta)** first. It includes the newer build, but it is a beta and may contain bugs. If you prefer the older release, **0.4.0** remains available on the [Releases page](https://github.com/verazytsu/Verazii/releases).

### Install

1. Download the latest `Verazii-Setup-*.exe` file from the [Releases page](https://github.com/verazytsu/Verazii/releases/latest).
2. Run the installer and follow the setup prompts.
3. Launch Verazii.
4. Open **Spotify Tools** in Verazii to run the guided Spicetify setup if it is not already installed.

### Requirements

- Windows 10 or Windows 11 (64-bit).
- Spotify desktop application installed directly from Spotify's website (not the Microsoft Store version; see [Troubleshooting](#troubleshooting)).
- Discord desktop application for Discord Rich Presence.

## ⚠️ Important: Spicetify and Spotify accounts

Verazii's current Spotify customization features use **Spicetify**, which modifies parts of the Spotify desktop client.

**If you have a Spotify Premium subscription, the conservative recommendation is not to run Spicetify on the Spotify account you use for Premium. Use a separate/alternative Spotify account with Verazii's Spicetify features instead.** This is a precaution, not a claim that Spotify will definitely restrict an account; using a separate account does not guarantee zero risk.

Spicetify extensions can add useful client-side features and customizations, but they **do not provide a Spotify Premium subscription or legitimately unlock paid Premium benefits**. Your account's subscription still determines which Spotify features are available.

A future Verazii version is planned for Premium users that will provide the relevant Verazii features **without requiring Spicetify**.

## Set up Discord Rich Presence

Verazii needs a Discord Application ID to publish Rich Presence through your Discord account. You can create your own free application in the Discord Developer Portal:

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and sign in with your Discord account.
2. Click **New Application**, give it a name (for example, `Verazii Presence`), agree to the terms, and create it.
3. Select the application you just created.
4. On the **General Information** page, find **Application ID** and click **Copy**. This is the ID Verazii needs.
5. Open Verazii and go to **Discord** settings.
6. Paste the Application ID into the **Discord Application ID** field and save/apply the setting.
7. Make sure the Discord desktop app is running, then start or resume Spotify playback.

**Important:** Copy the **Application ID**, not the Public Key, Client Secret, or Client ID from another service. Never share your Client Secret or Discord account token. Verazii only needs the Application ID for this setup.

If presence does not appear, confirm that Discord's desktop app is open, the ID was copied correctly, and the Rich Presence setting is enabled in Verazii. It can take a short moment for the activity to appear.

## Features

- Spotify playback integration and synchronized lyrics.
- Discord Rich Presence with configurable Discord Application ID.
- Rich Presence update throttling to respect Discord's update limits.
- One-click Spicetify setup: official CLI installation, Spotify backup and apply, official Marketplace installation, and the Verazii playback bridge.
- Installed Spicetify extensions and themes detection.
- Marketplace access.
- Spotify and Verazii theme settings.
- Floating mini-player.

## Spicetify setup

Verazii includes a guided setup for Spicetify. The setup uses the official Spicetify CLI and Marketplace and installs the Verazii playback bridge needed for Spotify integration. You can review installed extensions and themes inside Verazii.

## Troubleshooting

### Spicetify cannot find Spotify or setup fails

**Use the standard Spotify desktop installer downloaded directly from Spotify's website. The Microsoft Store version is not supported by the current Verazii/Spicetify setup.**

1. If you installed Spotify from the Microsoft Store, uninstall that version first.
2. Open Spotify's [official Windows download page](https://www.spotify.com/us/download/windows/).
3. On that page, choose **Download directly from Spotify** (not the Microsoft Store option) and run the downloaded installer.
4. Open Spotify, sign in, and let it finish starting up. Then close Spotify and retry the guided setup in Verazii.

See the [Spicetify FAQ](https://spicetify.app/docs/faq) for its guidance on identifying and replacing the Microsoft Store version.

### Other common issues

- If Spotify or Discord is not detected, make sure their desktop applications are installed and running.
- If Rich Presence does not appear, check the Discord Application ID in Verazii's Discord settings and confirm Discord is running.
- If Spicetify setup fails, close Spotify completely and retry the setup from Verazii's Spotify Tools section.

## Credits

Made by **verazytsu on Discord**.
