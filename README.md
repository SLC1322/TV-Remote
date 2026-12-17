# TV Remote

A phone remote for the living-room LG TV (webOS). It is one web page that runs in Safari or Chrome.
It works only when the phone is on the home Wi-Fi.

**Open it:** https://slc1322.github.io/TV-Remote/

## First time on each phone

1. Turn the TV on.
2. Open the remote, tap **Help**, and tap the TV's security-page link. Accept the warning (the TV signs its own certificate).
3. Come back, tap **Connect**, and press **Accept** on the TV with the TV's own remote.
4. If the browser asks to connect to devices on your local network, tap **Allow**.
5. Add the page to the home screen (Safari: Share > Add to Home Screen. Chrome: menu > Add to Home screen).

Power **on** is not possible from a web page. Use the TV's remote to turn the TV on.

## Safe to edit

Colors, the title, the TV's IP address and the app buttons are in the block marked **SAFE TO EDIT** at the top of `index.html`.

## Prank branch: `popup-prank`

This branch adds joke pop-up ads that get more frequent as the remote is used.

- **Start the prank:** Settings → Pages → Branch → `popup-prank` → Save.
- **End the prank:** Settings → Pages → Branch → `main` → Save.
- **Secret off switch:** hold the title ("Living room TV") for 3 seconds. Ads go off on that phone only. Hold again to turn them back on (the schedule restarts).
- **Tune it:** the `ads` settings in the SAFE TO EDIT block of `index.html`.
