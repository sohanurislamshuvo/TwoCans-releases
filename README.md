# TwoCans

[![Latest version](https://img.shields.io/github/v/release/sohanurislamshuvo/TwoCans-releases?label=latest&color=b35c00)](../../releases/latest)
[![Publish](https://github.com/sohanurislamshuvo/TwoCans-releases/actions/workflows/publish.yml/badge.svg)](../../actions/workflows/publish.yml)

A walkie-talkie and calling app for phones that are near each other. It needs no
internet, no SIM card and no account. Phones talk to each other directly, over
Bluetooth, the same Wi-Fi, or one phone's hotspot.

**[⬇️ Download the latest version](../../releases/latest)**

This repo only holds the app downloads. The source code lives elsewhere.

## What it does

- **Hold to talk.** Pick a person or a group, hold the button, and they hear you.
- **Call.** Ring someone and talk freely, both at once.
- **Groups.** Up to four people, for talking or for a group call.
- **Reaches further through other phones.** If a friend is too far away, the phones in
  between pass your voice along. They cannot listen to it.
- **Works where there is no network.** Hiking, a basement, a festival, a blackout.

<table>
  <tr>
    <td align="center" valign="top" width="25%"><img src="screens/1-go-on-air.png" width="165" alt="The off-air screen with a Go on air button"><br><b>1. Go on air</b><br>One switch. Nothing else to set up.</td>
    <td align="center" valign="top" width="25%"><img src="screens/2-nearby.png" width="165" alt="The nearby list showing a phone with its number and a Pair button"><br><b>2. See who is nearby</b><br>Tap <b>Pair</b> on a person.</td>
    <td align="center" valign="top" width="25%"><img src="screens/3-pair-request.png" width="165" alt="A pair request that shows the other phone's number, with Accept and Decline"><br><b>3. They accept</b><br>One tap, once per person.</td>
    <td align="center" valign="top" width="25%"><img src="screens/4-hold-to-talk.png" width="165" alt="A person is picked and the talk button is ready"><br><b>4. Hold to talk</b><br>Pick the person, hold the button.</td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><img src="screens/5-incoming-call.png" width="165" alt="An incoming call with Decline and Answer"><br><b>5. Or call</b><br>Their phone rings.</td>
    <td align="center" valign="top" width="25%"><img src="screens/6-in-call.png" width="165" alt="A running call with a timer, Mute and End call"><br><b>6. Talk freely</b><br>Both can talk at once.</td>
    <td align="center" valign="top" width="25%"><img src="screens/7-group.png" width="165" alt="A group picked for talking"><br><b>7. Groups</b><br>Up to four people.</td>
    <td align="center" valign="top" width="25%"><img src="screens/8-update.png" width="165" alt="A window that says a new version is out, with Later and Update"><br><b>8. Updates itself</b><br>One tap when a new version is out.</td>
  </tr>
</table>

## Installing

1. Open the link above on your Android phone and download the `.apk` file.
2. Tap the downloaded file.
3. Android will warn you that it doesn't normally install apps from your browser.
   Choose **Settings**, turn on **Allow from this source**, then go back and tap
   **Install**. You only have to do this once.
4. Android may also say **"Play Protect hasn't seen this app before"**, because TwoCans
   is not in the Play Store. Tap **More details**, then **Install without scanning**, or
   let Google scan it. Either is fine.
5. Open TwoCans, type your name, and allow the microphone, notifications and nearby
   devices when it asks.

The other person needs the app too. Both of you tap **Go on air**, and you see each
other in the list.

**Updating later:** TwoCans tells you when a new version is out. Tap **Update**, and it
downloads and installs it right there; your pairings are kept. You can also download the
new version here and install it straight over the old one. Do not remove the app first: a
fresh install is a new phone to everyone else, and you would have to pair with each person
again. (Version 0.1.0 does not look for updates yet; install the newest one from here once.)

## Requirements

- Android 10 or newer
- Bluetooth switched on, or both phones on the same Wi-Fi or hotspot
- Bluetooth only reaches a short way. Wi-Fi or a hotspot reaches further.

## Privacy

- **No internet, no server, no account.** Talking and calls go only to the phones near
  you. There is nobody in between who could keep a copy.
- **The one thing that uses the internet** is the update check: once a day the app asks
  GitHub for the newest version number. It sends nothing about you, your calls or the
  people you talk to. You can switch it off in the app.
- **Only the person you talk to can hear you.** Your voice is encrypted for exactly
  that person. In a group it is encrypted for each member separately. A phone that
  passes it along, or someone who records the radio, cannot open it.
- **Every phone has its own number.** It is 16 digits, shown on the phone's own screen
  and next to its name on other phones. Anyone can pick any name, but a phone cannot
  pick its number, and making a second phone with the same number is out of reach.
  When you pair, check that the number on the request is the number on your friend's
  screen. Pair when you are together.
- **Nothing is recorded.** The app keeps your name, your phone's key and the list of
  people and groups you paired with. It keeps no voice and no history.
- **Off air means off.** While on air, phones nearby can see your name and number.
  Switch off air and nothing is sent.

## How a version gets here

Every version is tested, built and signed by GitHub Actions, and checked once more right
here before it is published: it must be signed with the TwoCans key, and say it is the
version it claims to be. The SHA-256 of each file is written under its release.

## Good to know

- This is an early version and has not been tried on many phones yet. If something
  does not work on yours, please say so under **Issues** on this page, with your phone
  model and Android version.
- If the app stops listening after a while with the screen off, your phone's battery
  saver is closing it. The app has a button that opens the right setting.
- Someone nearby can disturb Bluetooth or Wi-Fi so that talking fails. They cannot
  listen in.
