# Donut Manager 3.9 validation

Base: supplied 3.8 ZIP. Only the Bedrock part of `src/menu-extra.js` and one Bedrock-only command guard in `src/manager.js` changed; browser code, Java menu code, Java callbacks, VPN routing and authentication code remain unchanged.

- Node regression suite: **112 passed, 0 failed** (105 existing cases with close lifecycle expectation updated, 7 new synthetic Bedrock cases).
- New cases cover initial cursor, chest container mapping, UI window cursor updates, server-initiated close acknowledgement, client close acknowledgement and stale menus, rejected item requests, and response handling across menus without fabricating a post-click cursor state.
- JavaScript and Bash syntax checks passed; Python VPN broker checks passed.
- New default-version Bedrock item-take and container-close codec round-trip checks run on the VPS during the upgrade. The actual dependencies and native RakNet are not installed in this build environment; package-registry DNS was unavailable. The codec checks are not claimed as executed here. The upgrade rolls back source if its checks fail.
- No live DonutSMP clicks, browser end-to-end test, overnight stability test, or server-side settings compatibility test was performed. The server must supply valid item stack IDs and compatible menus. An unanswered close or request or a nonempty/unknown cursor may still require reconnecting the Bedrock session on an authorized server. No changes to restrictions or security checks.
