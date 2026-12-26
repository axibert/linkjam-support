# LinkJam Privacy Policy

**Last updated:** December 22, 2026

## Responsible for data processing

Rankland, owner Alexander Joannou, Schulberg 4, 61348 Bad Homburg v.d.H., Germany, info@rankland.net

## Account

LinkJam has no accounts and no login. It contains no advertising and no third-party analytics or tracking code.

## Data on your device

Your music library, track analysis (tempo, beat grid, key, waveforms), stems, samples, recordings and settings stay on your device. LinkJam analyses tracks and separates stems on the device itself and does not upload audio files.

LinkJam asks for these permissions:

- Music library, to load tracks.
- Microphone, for audio input channels.
- Camera, to show yourself in your live stream or to use this device as a camera for another one of yours. LinkJam asks when you choose a camera.
- Bluetooth, to connect wireless MIDI controllers.
- Local network, for Ableton Link, Link Audio, sessions with devices nearby and video from another device of yours.

The app writes technical logs (sync timing, a list of the MIDI devices you connected and the template each one uses) to its own folder, which you can open in the Files app. These files leave your device only if you share them yourself or, for an extract of the MIDI device list, if Share Diagnostics is on (see below).

The app remembers on the device whether it has joined an online session as a guest. This leaves your device only as a count in the Usage report, if Share Diagnostics is on.

## Ableton Link and Link Audio

Tempo sync with Ableton Link and audio over Link Audio run in your local network, directly between devices. No server is involved.

## Live streaming

When you go live, your device sends the picture and sound of your stream directly to the service or server you choose, for example YouTube or Twitch. I receive none of it. What the service does with your stream is covered by its own privacy policy.

You can add the camera or the screen of a second device to the picture. You pair the two devices once with a code. The video then travels encrypted from one device to the other in your local network. No server is involved.

## Online sessions

An online session connects your device with one other device over the internet.

To open or join a room, the app contacts a signaling server that I run on Cloudflare. It creates a six-character room code and passes the connection handshake between the two devices (connection offers and network candidates, which contain the IP addresses of both devices). It does not store these messages. To keep anyone from flooding the server with requests, it counts how often rooms are opened and connections are made from one internet connection. For this it stores a checksum of the IP address until midnight (UTC), made with a random value that is created anew every day and deleted together with the counts. The IP address itself is kept in memory only, to count connections per minute. The legal basis is my legitimate interest in protecting the service from abuse (Art. 6(1)(f) GDPR). A room with fewer than two devices is closed after 30 minutes.

Audio and session data then travel directly between the two devices and are encrypted end to end (WebRTC data channels with DTLS). To find a direct path, each device asks Cloudflare's STUN server for its public IP address. If a direct connection is not possible, a Cloudflare TURN relay forwards the encrypted packets without being able to read them.

Your partner receives the audio of your decks, title, artist, artwork, waveform and beat grid of the tracks you load, samples of shared sampler pads, and the DJ name and colour you choose. None of this is stored on a server.

By default your partner may browse your library. Your partner then sees playlists and track lists with title, artist and artwork, can preview a track (LinkJam sends the audio of that track encrypted through the session, without transferring the file) and can load tracks onto your decks, which LinkJam loads on your device from your library. You can turn this off at any time in the online session window with “Partner can browse my library and load my decks”.

When you share the room code with Share Code, the text contains a link to linkjam.app/join/ with the code. On a device with LinkJam the link opens the app directly, without the server. Without LinkJam, linkjam.app redirects to the App Store and stores nothing.

## Controller template updates

When LinkJam starts, it asks a server that I run on Cloudflare for corrected controller templates and downloads newer ones. The request contains no identifier. Like every internet request, it shows Cloudflare your IP address and the usual technical header with app and system version, which are needed to deliver the answer. The server stores none of it.

This is on by default. You can turn it off under Settings, Controller, MIDI Settings, Update Controller Templates. LinkJam then keeps using the templates it already has.

## Share Diagnostics

Share Diagnostics is off by default. Once per installation, LinkJam asks at launch whether you want to share technical reports, only after the start window is closed and while no deck is playing. Share turns Share Diagnostics on, Not Now leaves it off. LinkJam does not ask again, and the switch stays in the settings (Settings, Privacy, Share Diagnostics). Your answer stays on your device; in an online session each device asks for itself.

If you turn it on, you consent to LinkJam sending technical reports to a server that I run on Cloudflare. I use them to correct controller templates, to find crashes, audio problems and plugins that fail to load, to make track analysis and stem separation faster, to reduce the processing load on different devices, to decide which system versions and devices LinkJam supports, and to see which features are used. You can withdraw your consent at any time by turning the switch off. The app then stops collecting and sending, and deletes what it had collected for reports and not yet sent.

Each report contains the app version, build number and platform (iPad, iPhone or Mac), plus one of the following:

| Report | Content | How often |
|---|---|---|
| Controllers | For each MIDI device you connected: port name, manufacturer, model, on a Mac the USB vendor and product ID, the template and its version and whether it was chosen automatically or by you, your own reassignments of controls, mappings you learned (MIDI channel, note or CC number, function, deck) and controls the template does not know, with a count | At most once a day, only when something changed |
| Versions | System version, device model (for example iPad13,1), app language | Once per app version |
| Audio output | Type of output (built-in, wired, USB, HDMI, Bluetooth, AirPlay or other), its name only for built-in, wired, USB and HDMI outputs, number of channels, sample rate, buffer size, how often it was used that day | At most once a day |
| Crashes and hangs | From Apple's MetricKit: type (crash, hang, CPU), device model, system version, build, exception type and code, signal, reason for termination without file paths, name of the exception without its message, duration or CPU time, and the call stack as binary name, UUID and offset | When the system delivers them |
| Feature use | For each day, numbers only: how often you trigger features on screen or with a controller (setting, playing and deleting hot cues, saved loops, loops and auto loop, loop length, beat jump, roll, slicer, sync, key lock, slip, recording, sampler pads, mute and solo per stem, reverb and delay, keys on your partner's deck), how often you load tracks from the library (split into Apple Music and file), how often you open views such as Settings, the library or the plugin browser, how often you switch stems on, start sessions (split into host and guest), open an invite link, load instruments and effects and connect MIDI devices, how often you buy something (per product: Pro for iPad and iPhone, for the Mac, for all devices or as an add-on for the other one), how often the trial week starts and the purchase view appears and whether a purchase happened on a device that had joined a session as a guest, whether a MIDI controller was used, the highest number of decks playing at once, and the minutes the app was in the foreground, decks were playing, a session was running and the device was in portrait or landscape | After the day has ended |
| Plugins | For each day and Audio Unit plugin (effect, instrument, MIDI effect): type, the plugin's four-character codes, manufacturer and name as the system lists them, version, how often it was loaded and how long loading took (median and longest), how often loading failed, with the error code | After the day has ended |
| Analysis | Summarised per day: how many tracks were analysed for tempo and beat grid and how many were separated into stems, how long that took, in seconds and relative to the track length (median, 95th percentile, longest), how long the first result took, by which path (loading onto a deck, library analysis) and on which processor (Neural Engine or fallback on the CPU), and how often and why it failed | After the day has ended |
| Performance | Device model, system version and, for each day and number of decks playing, the app's processor load (median, 95th percentile, highest), read every ten seconds while the audio engine runs | After the day has ended |

LinkJam does not send tracks, titles, file names, recordings, library contents, lengths of individual tracks, plugin presets or settings, session partners, names of Bluetooth or AirPlay devices, or MIDI devices from the network (their names are often those of a computer or a person). Feature use, plugin, analysis and performance figures carry only the day, never a time. No report contains an identifier of your device, your installation or you.

The server stores the reports without your IP address and without request headers, with the time of receipt rounded to the full hour. Cloudflare sees the IP address while delivering the request. Logging is turned off for this server. Reports are deleted 12 months after receipt.

## Controller reports

If a controller does not work correctly, you can test it under Settings, Controller, MIDI Settings, Check Controller and send me the result with Send Report. LinkJam sends this one report and only when you tap the button, even if Share Diagnostics is off. It contains the app version, build number and platform, the name, manufacturer and model of the controller, on a Mac the USB vendor and product ID, the type of connection, the template and its version, your reassignments and learned mappings, which controls responded, the MIDI messages the template does not know, and your own text if you write one. For Bluetooth and network connections the name, manufacturer and model are left out. LinkJam removes email addresses from the text before sending. Please do not write anything personal in it.

The report goes to the same server as the Share Diagnostics reports, without an identifier of your device or you, without your IP address and with the time of receipt rounded to the full hour. It is deleted 12 months after receipt. Because nothing in it points to you, I cannot find a single report again later.

## Purchases

Pro purchases go through Apple in the App Store. I receive no payment details, no name and no Apple ID. LinkJam checks your purchases with Apple's StoreKit on the device and keeps the latest state there, so Pro also works offline. Restoring purchases and redeeming codes also go through Apple. Apple's privacy policy applies to the payment.

## Service provider and transfer to the USA

All servers mentioned above (signaling, TURN relay, controller templates, diagnostics, the website linkjam.app) run on Cloudflare, Inc., 101 Townsend St., San Francisco, CA 94107, USA, which processes the data on my behalf under its Data Processing Addendum. Data may be processed in the USA. Cloudflare is certified under the EU-U.S. Data Privacy Framework, and transfers rely on the European Commission's adequacy decision for this framework of July 10, 2023.

## Legal basis

- Share Diagnostics: your consent (Art. 6(1)(a) GDPR). Withdrawing it does not affect reports sent before.
- Controller reports: your consent, which you give by tapping Send Report (Art. 6(1)(a) GDPR).
- Online sessions: providing the function you start (Art. 6(1)(b) GDPR).
- Purchases: performing the purchase (Art. 6(1)(b) GDPR).
- Controller template updates: my legitimate interest in correct controller templates for everyone who uses LinkJam (Art. 6(1)(f) GDPR). You can object at any time by turning the update off.

## Your rights

Under the GDPR you have the right to access, rectification, erasure, restriction of processing, data portability and objection, and the right to lodge a complaint with a supervisory authority, for example the Hessian Commissioner for Data Protection and Freedom of Information (Hessischer Beauftragter für Datenschutz und Informationsfreiheit). Reports contain no identifier, so I cannot tell which of them came from you and cannot look them up or delete them individually (Art. 11 GDPR). To stop further reports, turn off Share Diagnostics.

## Contact

For privacy questions: info@rankland.net
