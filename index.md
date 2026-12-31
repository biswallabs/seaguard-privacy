---
title: SeaGuard Firewall Privacy Policy
---

# SeaGuard Firewall Privacy Policy

_Last updated: December 31, 2026_


## Summary

SeaGuard Firewall is developed by Biswal Labs. SeaGuard Firewall is a local firewall for Android. It runs entirely on your device. We have no servers, no accounts, no analytics, no advertising and we do not collect, sell or share your personal data.

## How SeaGuard Firewall uses the VPN permission

SeaGuard Firewall uses Android’s VPN service (VpnService) only to apply the per-app network rules you choose. Traffic of apps you block is dropped on your device. A blocked app can still look up the address behind a website name (DNS), because Android does this itself through your normal network; the app cannot connect to that address. Traffic of other apps is not routed through SeaGuard Firewall, except while the Focus Timer (for a set time or until you turn it off), the “Block all” shortcut or a schedule that blocks all apps is active, when every app is blocked until it ends or you turn it off. While you set a speed limit (Speed Control), the traffic of the other apps, except the apps you keep at full speed, is passed through SeaGuard Firewall on your device so it can be held to the speed you chose; SeaGuard Firewall sends it on, unchanged, straight to where the app was sending it. SeaGuard Firewall does not connect to any remote VPN or proxy server and does not inspect or store the content of your traffic.

## Data stored on your device

App Lock uses Android’s own fingerprint, face or screen-lock check. SeaGuard Firewall only learns whether the check passed; it never sees or stores your fingerprint, face data or screen-lock code. Your firewall rules, schedules, settings (including whether App Lock is on) and a short log of connections that SeaGuard Firewall blocked (app name, destination IP address, port, protocol and whether it was on Wi-Fi or mobile data; up to 300 entries kept for at most 7 days), your Allowlist choices and any running timers (temporary allow or block, Focus Timer), a count of blocked tries for each of the last 7 days (and, for today only, for each app), your favorite apps, a small copy of each app’s icon (so lists open quickly), your Speed Control settings and the date you first opened SeaGuard Firewall (Settings shows its month and year) are stored only on your device. The roaming guard reads the country of your SIM and of the mobile network (not your phone number or location) to tell whether you are abroad; this is not stored or sent anywhere. The Technical information page shows the state of the phone and the firewall, including its last 20 events (only a time and a short note such as “protection started” or “update failed”; no app names or addresses), and is only shared if you choose Copy or Send. If SeaGuard Firewall closes by mistake (a crash), it keeps a short note about the error on your device (the time and the place in the app’s code where it happened; no app names, addresses or other personal data). On Android 11 and newer, the next time you open SeaGuard Firewall it may show “SeaGuard stopped last time”; that note, with the app version and your phone’s model and Android version, is only shared if you choose Send report, which opens your email app so you can see everything before you send it. You can clear the log in the Logs tab, and you can reset all rules in Settings. Uninstalling SeaGuard Firewall removes all of this data. SeaGuard Firewall does not upload it anywhere.

## Data usage

If you open Data Usage and allow Android’s “Usage access”, SeaGuard Firewall reads the data totals Android keeps for each app (how many bytes each app used on Wi-Fi and mobile data) to show them to you. These numbers are read on your device and are never uploaded, and SeaGuard Firewall does not store them for each app. In countries whose midnight is not at a full hour of world time (for example India), it keeps the phone’s total for the hour of each midnight on your device for 40 days, so that the numbers of a day are right. You can withdraw the permission at any time in Android settings. If you set a daily, weekly or monthly data limit, SeaGuard Firewall compares the totals with it on your device, notifies you at 80% and 100%, and, only if you chose it, blocks the apps you picked until the limit resets. It also uses the split Android keeps between data used while an app is open and while it is closed to suggest apps that use data in the background. All of this happens on your device. To check for a new version, the app asks the Google Play app on your phone; SeaGuard Firewall itself sends nothing.

## Backup and export

Backup & Restore and Export CSV create text or a file only when you tap them and hand it to Android’s share sheet or file picker; you choose where it goes. SeaGuard Firewall itself sends nothing. A backup contains your block rules, schedules, favorite apps, the app lists you made (for example for the roaming guard, screen-on apps and data limits), your firewall preferences, and your Smart sidebar, notification and look settings (such as theme, language and text size), and the date you first opened SeaGuard Firewall. It never contains App Lock settings, the blocked-connection log or any usage history. A CSV export contains the blocked-connection log (time, app, destination IP, port, protocol, Wi-Fi or mobile data).

## Permissions

- **VPN (BIND_VPN_SERVICE):** to apply your firewall rules.
- **See installed apps (QUERY_ALL_PACKAGES):** to list your apps so you can set a rule for each one.
- **Notifications:** to show the firewall status, the pause button, new-app alerts, timer reminders, data-limit warnings and, only if you turn it on, a daily summary.
- **Foreground service:** to keep the firewall running.
- **Start at boot:** to bring protection back after a restart if it was on before, or to tell you that it stayed off. You can turn off Start On Boot in Settings.
- **Network state:** to apply Wi-Fi and mobile-data rules.
- **Usage access (PACKAGE_USAGE_STATS):** optional, to show per-app data use, check your data limits, suggest apps that use data in the background and, if you turn them on, fill the extra lines in the status notification.
- **Display over other apps (SYSTEM_ALERT_WINDOW):** optional, only if you turn on the Smart sidebar, to draw SeaGuard Firewall’s own sidebar at the edge of the screen. SeaGuard Firewall does not see, read or record what other apps show.
- **Fingerprint (USE_BIOMETRIC and USE_FINGERPRINT):** only if you turn on App Lock, to ask Android to check your fingerprint or face.
- **Internet:** used only by the Speed Control: while a speed limit is on, SeaGuard Firewall passes the other apps’ own traffic on to where it was going. SeaGuard Firewall sends nothing of its own and uploads nothing.
- **Vibrate:** for haptic feedback.

## Children

SeaGuard Firewall is not directed to children under 13 and does not knowingly collect any personal information.

## Changes and contact

If this policy changes, the new version will be published in the app and on the store listing. Developer: Biswal Labs. Questions: support@seaguardfirewall.com
