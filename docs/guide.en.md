# VAHTA 2.0 user guide

[Русский](guide.md) · [Download VAHTA](https://github.com/iheeae/VAHTA/releases)

- [Connect](#connect) · [Profiles](#profiles) · [What uses the VPN](#what-uses-the-vpn) · [Network is gone](#network-is-gone-kill-switch)
- [Your own server](#your-own-vpn-server) · [Share a server](#share-a-server) · [Browser](#browser) · [Sandbox](#sandbox)
- [Updates](#updates-and-rollback) · [Settings backup](#settings-backup) · [Removal](#remove-vahta) · [Troubleshooting](#troubleshooting)

## Connect

1. Download the ZIP from the latest release, extract it to a permanent folder and run `VAHTA.exe`. Windows will ask for administrator rights: the tunnel and the protection cannot be set up without them. If you want autostart or starting without that prompt, extract straight into `C:\Program Files\VAHTA`: VAHTA will not enable them from a folder that any program can write to.
2. On first start VAHTA downloads its cores. If that fails, use “Retry” on the “Home” page.
3. Copy your VPN link, open “Profiles” and press Ctrl+V. Right-click the profile and choose “Make active”.
4. Turn on “Tunnel” on the “Home” page. “Check address” shows the address that websites see.

Everything uses the VPN from the start, except for local network addresses and the exceptions you add yourself. The app language is under “Settings” → “Language”; VAHTA has to be restarted.

## Profiles

**Add.** “Add ▾”: from the clipboard, from a file, a QR code from a picture or the screen, or a subscription by URL. Links of all common protocols, WireGuard and AmneziaWG files, Clash nodes and SIP008 are accepted.

**Check.** “Check ▾” → “Latency” or “Speed”. Once a latency check has finished and at least one profile has answered, “Remove unresponsive profiles…” offers to clean up dead ones. Subscription profiles and those in use are kept. “Speed” downloads through the selected profiles (20 at a time at most, or the active one if none is selected); it does not measure upload.

**Group.** Right-click the profiles → “Groups”. A group works as one server with a selected exit. “Group switches automatically” moves to the next profile when the exit stops responding. “Pick the fastest” is a one-time check: the profile with the lowest latency becomes the exit. If the current exit is WireGuard or AmneziaWG and the tunnel is using it, turn the tunnel off first.

**Save to a file.** Select profiles → `⋯` → “Save to file…”. The file contains keys and passwords in plain text: use it to move profiles, not to store them.

**Server settings** open with a double click. The most useful ones:

- “Connect via” — a chain: this server is reached through another one.
- “Custom certificate (PEM)” — for a server with a self-signed certificate. “Get from server…” reads it for you, but compare the SHA-256 with the one on the server: otherwise you trust whoever answered. For QUIC, mKCP and a server reached through another one, take the certificate on the server itself and paste it as text.
- “Multiplexing” — several connections inside one. Turn it on only if the server supports it.

## What uses the VPN

The “Routes” page has two modes:

- “Everything through VPN” — only the apps and sites you marked go directly.
- “Selected only” — only the ones you marked use the VPN. While the app list is empty, everything uses it.

Apps are added to the “Apps” list, sites to “Site rules”: enter a domain and choose VPN, “Direct” or “Block”. A rule can have a port, a protocol, an app and its own server. If that server does not respond, the rule is closed: the traffic will not go directly.

The mode and the app list change at once, and the tunnel reconnects. Site rules take effect after “Apply”.

The `⋯` menu has “Save to file…” and “Load from file…” for moving routes to another computer, and “Save as route set…” for switching between different lists, for example for home and work.

Your own network names: “Settings” → “Custom names…”, one name per line: `nas.example.lan 192.168.1.10`. They work while the tunnel is on and do not apply to the browser and the sandbox.

## Network is gone: Kill Switch

Kill Switch takes effect with the first connection and from then on never lets protected traffic bypass the tunnel: not when the connection drops, not after a crash, not after a reboot. If the tunnel is off and the network does not work, it is doing its job. The “Protection” page shows whether its rules are in place.

What stays outside: in “Selected only”, every app and service you did not mark (while the app list is empty, everything goes through the VPN and everything is blocked without it); in any mode, TCP connections to the address of the VPN server itself, which knows your IP anyway.

In the “Everything through VPN” mode without the tunnel, regular Windows DNS is closed too, even for exceptions: an excluded app can reach an address it already knows but cannot look up a new one.

- **You need the VPN** — turn on “Tunnel”. If the protection is incomplete, the “Protection” page shows the reason and “Repair protection”.
- **You need the regular internet** — “Protection” → “System changes” → “Remove all…”. Your settings are kept.
- **The window does not open** — close VAHTA and, in an administrator terminal, in the program folder: `.\VAHTA.exe --unlock`.
- **VAHTA.exe is lost or damaged** — run `unlock.cmd` from the release archive. `unlock.ps1` must be next to it. You can keep both files elsewhere in advance: they need neither VAHTA nor the internet. The script only lifts the network block; it stops a leftover core only if it lies in the VAHTA folder next to `core`. It does not change settings: an enabled Kill Switch comes back when you start VAHTA.

The “Connections” list on the “Protection” page shows which app connects where. To close a connection of a regular app that uses the tunnel or a rule, right-click it.

## Your own VPN server

You need a VPS with a public address: Debian 12 or 13, Ubuntu 22.04 or 24.04, with root or sudo access.

1. “Server” → “Add server”: address, SSH port, login, password or key. On the first connection compare the fingerprint with your hosting console. VAHTA installs its own key and does not store the password.
2. “Install VPN” and confirm. VAHTA installs Xray, picks a cover site and creates a user. The VPN port must also be open in the hosting panel.
3. Next to the user choose “Add to my profiles”, make the profile active and connect.

Before turning on “Key-only login”, save the key: `⋯` → “Save password-protected key…”. Without the key, only the hosting console can get you back in.

## Share a server

| What the person needs | How to give it | What they can do |
| --- | --- | --- |
| Just a VPN | “New user” → “Copy links” or “QR for phone” | Use the internet through your server |
| Their own VPN on your server | A second address on the server → “Hand over address…” → code and password | Manage their own users on that address. They neither see nor change yours |
| The whole server | “Grant access” → code and password | Everything you can |

The code is entered on their side: “Add server” → “Access code from another device”. The password is shown once; send it separately from the code.

The server owner with root rights can technically see and change everything on it, including an address given away. The VPN core on the server is shared: if it stops, everyone loses the connection.

## Browser

A separate browser that goes online only through VAHTA and only to allowed sites.

1. Turn the tunnel on: the browser is downloaded only through it. “Browser” → “Install”.
2. Enter domains in “Allowed sites” and choose “Apply list”. Subdomains are included; an empty list blocks everything.
3. “Open browser”. If a page loads partially, look at “Did not open”: it lists the domains the page was missing.
4. “What sites see” (while the browser is open) measures this in the browser itself: the address, time zone, language and computer traits, and marks what does not match the exit country.

Without the tunnel the browser has no network. It does not open links to other programs (mail, Telegram, torrents) or files from disk: other programs or Windows itself would go online for them, bypassing it. The time zone follows the exit country, and so does the language until you choose another one; if the country is unknown, they are UTC and English. History, tabs, cache and form entries are erased on closing; site logins and downloads remain. Each exit country has its own logins: change the country and you sign in again, return and the previous login is still there. If the country is unknown, the logins of that session are not kept. Whatever could not be erased at once is erased before the next start. The browser does not hide you from the allowed sites themselves and does not promise anonymity.

## Sandbox

A separate Linux for programs: they do not see your files and go online only through the tunnel. Requires Windows 11 22H2 or newer, WSL 2.0.9 or newer (update it with `wsl --update`) and Windows Firewall turned on.

1. Turn the tunnel on and wait for the connection: the image is downloaded only through it.
2. “Sandbox” → “Install”. If Windows needs WSL, choose “Install WSL” and reboot.
3. “Start”, then install what you need from the list: Chromium, Claude, Codex or Docker. Everything else is installed from the terminal.
4. Files are exchanged through the “Shared folder”; inside it is `~/Exchange`.

While the sandbox is running, other WSL distributions have no network, and starting or stopping it closes them, so save your work there first. If the network does not come back by itself, use “Restore WSL network”.

**The sandbox is not meant for malware.** An administrator inside it can mount Windows drives. Use a separate virtual machine for dangerous software.

## Updates and rollback

“Settings” → “Check for updates”: VAHTA, cores, lists and add-ons in one window. You can close it before the update ends: the progress is shown in the menu on the left, and a click brings the window back. “What's new” and “Skip this version” are there too. Starting with 2.0, only the changed part of the program is downloaded when possible; otherwise it is the full archive.

If you do not like a new version, the same window offers a return to the previous one while its copy is intact. Cores are returned in “Settings” with “Revert” while the tunnel is off.

## Settings backup

“Settings” → “Save backup”. The file contains profiles, subscriptions, routes, settings and the keys to your servers, all encrypted with a password (10 characters or more). **A backup cannot be opened without the password**, so write it down. Cores, browser files and sandbox files are not included. If VAHTA warned that it could not read some records, they are missing from the backup too.

“Restore” asks whether to add the entries to the current ones or to replace everything.

You can keep the backup on your own server: “WebDAV…”, the folder address (HTTPS only), login and password, then “Upload” (up to 20 MB) and “Download backup”. Uploading is manual only. If the server holds a different copy, VAHTA asks before replacing it. It also asks when the server cannot swap a file in one step: an interrupted upload could damage the previous copy.

## Remove VAHTA

1. Save a settings backup and the files from the sandbox and the browser if you need them.
2. “Protection” → “System changes” → “Remove all traces…”. VAHTA shows the list, removes the protection, settings and add-ons, and checks that nothing is left.
3. Delete the program folder.

The “Shared folder” and the VPN on your server remain. VAHTA does not delete files that are not its own, even inside its folders: it stops and tells you what is left. The same without the window: `.\VAHTA.exe --uninstall` in an administrator terminal.

## Troubleshooting

- **Cores did not download.** VAHTA takes them from GitHub. Check whether it opens, the Windows date and time, and your antivirus.
- **The tunnel is on, sites do not open.** “Check address”, then “Latency” for the profile. If one site does not open, check its rule under “Routes”.
- **The tunnel is off, the network does not work.** This is [Kill Switch](#network-is-gone-kill-switch).
- **Antivirus removed a file.** Check its quarantine for the exact file and reason. Compare the SHA-256 of the archive with the release page: if it does not match, delete the archive and download it again. If it matches, restore only that file instead of excluding the whole folder. When in doubt, do not restore it and send the author the detection name.
- **The sandbox does not install.** Check the Windows version, virtualization in BIOS, the firewall and free disk space.
- **Report a problem.** “Log” → `⋯` → “Export core configuration…” creates a file without passwords and addresses. Never send anyone profiles, access codes or a settings backup.
