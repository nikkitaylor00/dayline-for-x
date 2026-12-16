# Dayline for X

[**Download Dayline for Chrome (.zip)**](https://github.com/nikkitaylor00/dayline-for-x/releases/latest/download/Dayline-for-X.zip) · [Installation guide](#install) · [Dayline website](https://appsnack.lol/dayline)

[![Dayline for X showing 3,508 Views in the feed alongside the Controls and Analytics menus](dayline-hero.png)](https://appsnack.lol/dayline)

## See views in your feed

Dayline adds the time, date and view count above the action buttons when X provides the count. [Try the interactive demo](https://appsnack.lol/dayline#demo).

| Without Dayline | With Dayline |
| --- | --- |
| ![Sample post without the view count](dayline-off.png) | ![The same post with 3,508 Views](dayline-on.png) |

## Features

- Restore loaded view counts and local dates in the feed, plus compact reply counters.
- Save people and topics in Favorites (the profile save button appears only on other people’s profiles); choose a Spotlight color or open a favorites search.
- Snooze topics for 24 hours, 3 days, 7 days, 30 days, or until resumed. Covers preserve post heights. Saved snooze counts survive Chrome restarts.
- Open X analytics directly and see a local snapshot of its Overview summary in the Analytics tab. Snapshots update only when you visit the dashboard, identify the account and capture time, and use X’s selected date range and filters. You can clear the snapshot or disable saving. Private dashboard figures never leave local extension storage. X controls dashboard access; no X API calls or background fetching of analytics. English card labels are currently supported.
- No ad blocking, sponsored-trend hiding, or ad counters. Ads are left alone.

## Install

1. [Download the extension ZIP](https://github.com/nikkitaylor00/dayline-for-x/releases/latest/download/Dayline-for-X.zip) for desktop Chrome 123 or newer.
2. Extract the ZIP. Move **Dayline for X** somewhere permanent, such as Documents. Chrome loads the files from that location.
3. Paste `chrome://extensions` into Chrome’s address bar and turn on **Developer mode**.
4. Click **Load unpacked** and choose **Dayline Extension** inside the extracted folder.
5. Pin **Dayline for X** from Chrome’s Extensions menu and refresh X.

## Updates

Starting in 1.1, Dayline checks the latest stable GitHub release once a day. Turn this off or check manually in **Controls → Updates**. The check contacts GitHub’s public API without cookies, credentials or X data. GitHub receives normal network information such as your IP address.

When a new version is available, the toolbar shows a badge. Open Dayline and download the new ZIP. Chrome requires a manual reload for unpacked extensions.

To update, replace the contents of the same extension folder, click **Reload** on the Dayline card and refresh X.

## Inside Dayline

<img src="preview-dark.png" width="310" alt="Dayline controls in dark mode"> <img src="preview-analytics-light.png" width="310" alt="Analytics quick view with sample data">

This is separate from Clearfeed: different extension identity, settings, local storage, DOM markers and message names. Clearfeed is not modified. If both are enabled, turn overlapping display features off in one extension to avoid duplication. Your old settings are not imported or changed.

## Local processing

Dayline runs on x.com and www.x.com with storage and alarms permissions. It reads existing rendered post data; it does not call X APIs, open posts automatically, read cookies, or send account actions. Missing view counts stay blank. Snooze uses local keyword matching and may match a word in another context. X can change the page or withhold counts. Local display changes cannot guarantee against detection or enforcement.


## License

Free to use under the [Dayline license](LICENSE). This repository hosts downloads and setup instructions.
