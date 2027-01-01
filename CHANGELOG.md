# The Neon Arc — changelog

An Android TV client that searches TMDB, plays from third-party streaming embeds, and blocks
their ads, pop-ups and redirects at the network layer. Each release is a signed APK built with
`./gradlew :app:packageForRelease` and installed over the one before it.

Dates are the day the build was cut.

---

## 1.12 — 2027-01-01

**Choose how many sources are tried.**

- **Settings → Sources → Sources to try when you press play**: 1, 3, 6, 10, 15 or all. The player
  stops there and says the title is not available. Six stays the default, as before. Fewer gives up
  sooner on a missing title, more looks further. The player's source list still has every source.
- Android TV only: the phone, Mac, iPhone and Windows apps are not part of this release.

---

## 1.11 — 2026-12-20

**Up next waits for OK, and the next episode starts when this one ends.**

- **No more countdown on Up next.** The card appears as the credits begin when IntroDB knows
  where they start, otherwise three minutes before the end. OK plays the next episode, ▼ hides
  the card, and when the episode ends the next one starts on its own (after three episodes in a
  row with no key pressed, "Are you still watching?" comes first, as before).
- **No more episodes cut three minutes short.** Taking Up next by hand used to be saved as where
  the show's credits start, so taking it the moment it appeared made that TV count down from
  3:05 left on every episode. Nothing is learned that way any more, and old saved points are
  ignored.
- **Holding OK on a series in History** opens its episode list again without playing the episode
  it lands on.
- Android TV only: the phone, Mac, iPhone and Windows apps stay on 1.9.

---

## 1.10 — 2026-12-19

**Cast to the TV: AirPlay and DLNA receivers.**

- **A new Cast tab** switches on an AirPlay receiver (iPhone, iPad and Mac: mirroring, video and
  music) and a DLNA receiver (Android cast apps, Windows "Cast to device"). Nothing listens until
  you switch one on.
- **Casts open in the app's own look**: the film player's controls for video, a music screen with
  cover and track, and a large code when AirPlay asks for one.
- **Settings → Cast**: keep receivers running in the background (and starting with the TV), open
  on cast, the name on the network, and the AirPlay options (code, take over, video quality,
  music, mirroring resolution and frame rate, H.265, overscan).
- The AirPlay receiver is OpenAir (android-airplay-server and UxPlay), GPL-3.0, so the app is now
  GPL-3.0.
- Android TV only: the phone, Mac, iPhone and Windows apps stay on 1.9.

---

## 1.9 — 2026-12-13

**Subtitle sync works in any subtitle language, and corrects frame-rate drift.**

- **Subtitles in a language the film isn't spoken in now sync too** (Czech or Slovak on an
  English film, for example), on the TV and the Android phone. It listens in the spoken language, lines that language's
  subtitles up with the speech, then carries the timing over to yours. Before, it listened in
  the subtitle language and found nothing, and languages without a speech model, such as
  Slovak, were never synced.
- **Frame-rate differences:** besides 23.976 ↔ 25 fps, sync now corrects 24 ↔ 25 and the small
  23.976 ↔ 24 mismatch (about 7 s over a two-hour film). For the small one, it checks the
  timing again about 20 minutes in ("Checking subtitle timing") and corrects it only if it
  has drifted.
- No changes on the Mac, iPhone or Windows; they move to 1.9 to stay in step.

## 1.8 — 2026-12-12

**Skip intro, recap and credits; the next episode starts as the credits begin.**

- **Skip intro, Skip recap, Skip credits** on every client, from IntroDB's community timestamps
  (introdb.app) for episodes and films. A white button bottom right offers each while it plays:
  OK skips on the TV, S on the Mac, Enter on Windows; ▼ hides it. Skip credits lands on a scene
  after them when there is one. On the TV, a show's intro you skip by hand is still learned for
  episodes IntroDB doesn't know.
- **Up next counts down 5 seconds and starts the next episode as the credits begin**, when the
  episode's credits are known, instead of after them. Without, it still counts 10 seconds at the
  very end. The Mac and Windows apps also start the next episode at the credits.
- **"Resume or start over?"** Opening something you stopped part-way holds it paused and asks.
  New on the Mac, iPhone and Windows (Return / Space resumes, S starts over); the TV had it.
- **Subtitles line themselves up** on the TV: it listens to the dialogue and matches it to the
  subtitle text, so a track from another release falls into place by itself after about a
  minute. Moving them by hand stops it. The speech model (31–51 MB) downloads on first use.
- **First-time setup:** the guided sign-up browser is gone; keys are entered by you (or sent from
  a phone) and checked as before. A key sent from the phone that passes now moves on by itself.

Contains data from IntroDB (introdb.app), available under the ODbL.

---

## 1.7 — 2026-12-10

**A Categories tab everywhere, and subtitle timing that is easier to get right.**

- **Categories on Mac, iPhone and Windows** — the TV's Categories page (Movies or Series,
  Popular / Top rated / Newest, genres plus Anime, Korean, K-dramas, Indian, Spanish and French)
  is now a tab on every client. Kids profiles see the family categories only.
- **Subtitles can move up to ten minutes** either way (was 30 seconds on the TV, 60 elsewhere),
  for a track cut from another release.
- **Sooner and later, not plus and minus.** The timing reads "1.5 s later", "2 min sooner" or
  "in sync". On the TV, ◀ shows lines sooner and ▶ later; on the Mac G and H, on Windows `,` and
  `.`, and the subtitle menus have Sooner / Later, 5 s steps and Back in sync.
- **Hold to go faster**: a held key moves a quarter second at a time, then 1 s, then 5 s.

---

## 1.6 — 2026-12-10

**Updates arrive inside the app.**

- **Every client checks for new versions by itself** — the TV, phone, Mac, iPhone and Windows
  apps look at this project's GitHub releases shortly after they open (at most twice a day) and
  offer a new version once, with its notes. **Later** waits for the next one.
- **Settings → Updates** shows the version you have, checks now, installs, and can turn the
  automatic check off.
- **Installing is one step.** On Android TV and phones the app downloads the APK and opens the
  system installer; the first time it asks to allow The Neon Arc to install apps, then carries on
  by itself. The Mac app swaps itself in and reopens; Windows runs the new installer silently and
  reopens (the portable copy replaces its own .exe). The iPhone app opens the release page.
- After an update the app says "Updated to version 1.6". On newer Android versions the app may
  stay closed after updating: open it again from the home screen.

From 1.6 on, the files in each release must keep their names (`TheNeonArc-X.Y.apk`,
`TheNeonArc-Phone-X.Y.apk`, `TheNeonArc-X.Y-mac.zip`, `TheNeonArc-X.Y-win-x64-setup.exe`,
`TheNeonArc-X.Y-win-portable.exe`): the apps find their file by name.

---

## 1.5 — 2026-12-08

**Five more sources, and the player changes that took to get them.**

- **EmbedBandit** (1080p, multi-language), **VidCore** (4K), **VidLux** (4K), **Viduki**
  (1080p, films) and **EmbedMaster** now appear in the source list. They had been hidden since
  the first TV check in December; rechecked on the TV, they play.
- **Sources that hand their page to their own player work again.** Some embeds redirect to a
  player address that carries no title id, and the app was treating that as an ad trying to
  take the screen. It now tells the two apart by the shape of the redirect, which is what
  brought EmbedMaster back.
- **A blocked player library no longer kills a source.** Several embeds load their video player
  from a shared code CDN rather than shipping their own; those were being blocked, so the page
  sat there and never asked for a stream. Viduki came back from this, including past the VPN
  check that used to stop it.
- **More play buttons are pressed for you.** A source that waits on a click to start now works
  whether it uses video.js, Plyr, Fluid Player or its own button, not only the two the app knew.
- **Addresses that had moved** are corrected (VidAPI, Frembed, VidBolt), and **RiveStream has
  been dropped** — its domains no longer exist.
- The twelve sources that still produce nothing on this TV stay hidden, each with a note saying
  what was seen, and can be turned back on in one line if a site starts working.
- **The phone, Mac and iPhone clients get the same source list** and the same two player fixes,
  and move to 1.5 with the TV app so the versions line up. The INFO panel stays TV-only —
  it exists for the remote's INFO key, which the other clients do not have.
- **There is now a Windows client**, in `windows/`: an Electron app with the same catalogue,
  the same blocking and the same player behaviour, as an installer and a portable .exe. The
  portable copy keeps its profiles beside itself, so it can run from a USB stick without
  writing to the PC. Its source list and its play-button fix are generated from the TV app's
  own files at build time, so the two cannot drift apart.

## 1.4 — 2026-12-08

**New: an INFO panel on the Home feed.**

- Press **INFO** (or **MENU**) on the card you are browsing and a panel opens over the feed with
  everything the one-line detail under the row has no room for: poster, title, tagline, kind,
  year, rating and its vote count, running time or season and episode counts, certification,
  genres, the full synopsis, cast, creators, and the newest episode that has aired.
- For anything you have started, it says where you are — "You are on S1:E5 — 20 min left".
- The synopsis and credits scroll with ▲ / ▼ when they run past the screen.
- **BACK** or **INFO** closes it, and focus returns to the same card you opened it from. The
  D-pad cannot escape the panel while it is up.
- It never opens on its own: browsing stays as fast as it was. The first open of a title costs
  one TMDB call; opening it again is instant for the rest of the session.
- The trigger is advertised on the live row's detail line ("INFO for details") without taking
  any of the feed's height.

## 1.3 — 2026-12-08

**Fixed: changing the audio language killed the sound.**

- Picking a different audio language left the picture running silent and then stalled on an
  endless "Buffering…". Two separate causes, both fixed:
  - Some sources serve HLS segments under innocent file extensions (alternate-language audio
    as `…/track_telugu/00094.js`, video as `…/720/0.jpg`). The blocker classified them by
    extension, decided they were a script and an image, and blocked both. It now reads the
    request's `Origin` header instead, which is the honest signal for a data fetch.
  - With the blocking fixed, some sources then came up silent on a normal play: the background
    source check had set the player's volume to 0, and players that save volume per site
    restored that 0 on the next real visit. The check now only mutes, never touches volume, and
    a real page is unsilenced on every volume change.
- Verified on the TV across four source-and-language combinations.

## 1.2 — 2026-12-05

- **QR code for the phone route.** Setup's API-key steps and the licence screen now show a QR
  code of the address to open on a phone on the same Wi-Fi, as well as writing the address out.

## 1.1 — 2026-12-05

**Start-up, the player, compatibility and licensing.**

- **Cold start 0.79 s → 0.52 s**, from a baseline profile shipped with the app.
- **First player open 1.0–1.5 s → 0.53–0.66 s**: hls.js and the blocking shim are read once per
  process off the main thread, and the browser engine is started from Home after the remote has
  been still for a couple of seconds.
- **Sharper art on 4K panels**: larger posters and backdrops are fetched when the screen asks
  for them.
- **Crashes closed**: a trailer whose renderer was killed for memory took the whole app down; a
  missing or updating Android System WebView threw instead of saying so.
- **Android 16**: BACK with the player menu open closed the player instead of the menu.
- **Checked** at 720p, 1080p and 4K, on Android 7 and up, and on Fire TV's WebView; every
  remote key is mapped, gamepad and media keys included.
- **Licences.** Each TV needs a key before anything opens; the licence screen shows the TV's own
  code and takes a key typed or pasted from a phone. Keys are signed, checked on the TV with no
  server, and bound to one TV by default, with an optional end date.
- **Signed with a release key.** 1.0 was signed with the debug key, so a TV running 1.0 must
  uninstall it once before 1.1 will install.

## 1.0 — 2026-12-01

First build on the TV: the Home feed, search, categories, a title page, per-profile watch
history and Continue watching, the blocking player with source fallback, subtitles, and
first-time setup for the API keys.
