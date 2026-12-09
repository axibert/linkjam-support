# LinkJam Privacy Policy

**Last updated:** December 9, 2026

## Responsible for data processing

Rankland, owner Alexander Joannou, Schulberg 4, 61348 Bad Homburg v.d.H., Germany, info@rankland.net

## Account

LinkJam has no accounts and no login. It contains no advertising and no third-party analytics or tracking code.

## Data on your device

Your music library, track analysis (tempo, beat grid, key, waveforms), stems, samples, recordings and settings stay on your device. LinkJam analyses tracks and separates stems on the device itself and does not upload audio files.

LinkJam asks for these permissions:

- Music library, to load tracks.
- Microphone, for audio input channels.
- Bluetooth, to connect wireless MIDI controllers.
- Local network, for Ableton Link, Link Audio and sessions with devices nearby.

The app writes technical logs (sync timing, a list of the MIDI devices you connected and the template each one uses) to its own folder, which you can open in the Files app. These files leave your device only if you share them yourself or, for an extract of the MIDI device list, if Share Diagnostics is on (see below).

## Ableton Link and Link Audio

Tempo sync with Ableton Link and audio over Link Audio run in your local network, directly between devices. No server is involved.

## Online sessions

An online session connects your device with one other device over the internet.

To open or join a room, the app contacts a signaling server that I run on Cloudflare. It creates a six-character room code and passes the connection handshake between the two devices (connection offers and network candidates, which contain the IP addresses of both devices). It does not store these messages. A room with fewer than two devices is closed after 30 minutes.

Audio and session data then travel directly between the two devices and are encrypted end to end (WebRTC data channels with DTLS). To find a direct path, each device asks Cloudflare's STUN server for its public IP address. If a direct connection is not possible, a Cloudflare TURN relay forwards the encrypted packets without being able to read them.

Your partner receives the audio of your decks, title, artist, artwork, waveform and beat grid of the tracks you load, samples of shared sampler pads, the DJ name and colour you choose, and, while your partner browses it, the playlists and track lists of your library. None of this is stored on a server.

## Controller template updates

When LinkJam starts, it asks a server that I run on Cloudflare for corrected controller templates and downloads newer ones. The request contains no identifier. Like every internet request, it shows Cloudflare your IP address and the usual technical header with app and system version, which are needed to deliver the answer. The server stores none of it.

This is on by default. You can turn it off under Settings, MIDI, MIDI Settings, Update Controller Templates. LinkJam then keeps using the templates it already has.

## Share Diagnostics

Share Diagnostics is off by default. If you turn it on (Settings, General, Share Diagnostics), you consent to LinkJam sending technical reports to a server that I run on Cloudflare. I use them to correct controller templates, to fix crashes and audio problems, to decide which system versions and devices LinkJam supports, and to see which features are used. You can withdraw your consent at any time by turning the switch off. The app then stops collecting and sending, and deletes what it had collected for reports and not yet sent.

Each report contains the app version, build number and platform (iPad, iPhone or Mac), plus one of the following:

| Report | Content | How often |
|---|---|---|
| Controllers | For each MIDI device you connected: port name, manufacturer, model, on a Mac the USB vendor and product ID, the template and its version and whether it was chosen automatically or by you, your own reassignments of controls, mappings you learned (MIDI channel, note or CC number, function, deck) and controls the template does not know, with a count | At most once a day, only when something changed |
| Versions | System version, device model (for example iPad13,1), app language | Once per app version |
| Audio output | Type of output (built-in, wired, USB, HDMI, Bluetooth, AirPlay or other), its name only for built-in, wired, USB and HDMI outputs, number of channels, sample rate, buffer size, how often it was used that day | At most once a day |
| Crashes and hangs | From Apple's MetricKit: type (crash, hang, CPU), device model, system version, build, exception type and code, signal, reason for termination without file paths, name of the exception without its message, duration or CPU time, and the call stack as binary name, UUID and offset | When the system delivers them |
| Feature use | For each day, counts only: stems switched on, sampler pads played, sessions started, instruments loaded, effects loaded, MIDI devices connected | After the day has ended |

LinkJam does not send tracks, file names, recordings, library contents, session partners, names of Bluetooth or AirPlay devices, or MIDI devices from the network (their names are often those of a computer or a person). No report contains an identifier of your device, your installation or you.

The server stores the reports without your IP address and without request headers, with the time of receipt rounded to the full hour. Cloudflare sees the IP address while delivering the request. Logging is turned off for this server. Reports are deleted 12 months after receipt.

## Service provider and transfer to the USA

All servers mentioned above (signaling, TURN relay, controller templates, diagnostics) run on Cloudflare, Inc., 101 Townsend St., San Francisco, CA 94107, USA, which processes the data on my behalf under its Data Processing Addendum. Data may be processed in the USA. Cloudflare is certified under the EU-U.S. Data Privacy Framework, and transfers rely on the European Commission's adequacy decision for this framework of July 10, 2023.

## Legal basis

- Share Diagnostics: your consent (Art. 6(1)(a) GDPR). Withdrawing it does not affect reports sent before.
- Online sessions: providing the function you start (Art. 6(1)(b) GDPR).
- Controller template updates: my legitimate interest in correct controller templates for everyone who uses LinkJam (Art. 6(1)(f) GDPR). You can object at any time by turning the update off.

## Your rights

Under the GDPR you have the right to access, rectification, erasure, restriction of processing, data portability and objection, and the right to lodge a complaint with a supervisory authority, for example the Hessian Commissioner for Data Protection and Freedom of Information (Hessischer Beauftragter für Datenschutz und Informationsfreiheit). Reports contain no identifier, so I cannot tell which of them came from you and cannot look them up or delete them individually (Art. 11 GDPR). To stop further reports, turn off Share Diagnostics.

## Contact

For privacy questions: info@rankland.net
