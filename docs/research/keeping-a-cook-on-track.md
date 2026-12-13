# Keeping a cook on track while Rosa is open

Research for the meal timeline. On the day, the cook follows a recipe's timeline: each step sits at a time of day, worked back from the ready time by the steps' durations. Rosa has no server. It runs in a browser tab or as an app installed to the home screen, on a phone or a laptop in the kitchen.

This page answers one question: what can such a web app do to keep the cook on track while it is open? It covers keeping the screen awake, alerting the cook when a step is due, what happens to the page's clocks while it is out of sight, and why nothing can alert the cook while Rosa is closed.

It was written in December 2026. The current browsers then were Chrome 159, Edge 158, Firefox 162 and Safari 27.2 ([MDN browser-compat-data 8.1.13](https://github.com/mdn/browser-compat-data/releases/tag/v8.1.13), released 10 December 2026). Version numbers below come from that data unless another source is named. Links to WebKit, Chromium and Firefox source are pinned to the commits that were current on 13 December 2026. I had no phone to test on. Behaviour on devices comes from specs, vendor docs and source code, not from a run on a device.

## Summary

These are facts and options, not decisions.

- **The screen can be kept on everywhere Rosa runs.** The Screen Wake Lock API works in Chrome and Edge 84+, Firefox 126+ and Safari 16.4+. In an app installed to an iPhone or iPad home screen it works from iOS 18.4. The browser drops the lock whenever the page is hidden: another tab, another app, or the screen locked by hand. The page must ask again when it is shown. Safari needs a tap for the first request in each page load. After that, Safari grants later requests in the same page load without a tap. Firefox drops the lock when the battery is at 5% or less and not charging.
- **Rosa can play a sound when a step is due, without a fresh tap, if one earlier tap unlocked sound.** Chrome and Firefox let audio start at any time once the user has tapped the page since it loaded. Chrome also allows it in an installed app. Safari needs the audio to start inside a tap. Once an `AudioContext` has started in a tap, Safari lets it play again later without one. So one "start following" tap can unlock sound for the rest of the cooking.
- **On an iPhone the Silent switch mutes Web Audio by default.** Setting `navigator.audioSession.type = "playback"` (Safari 16.4+) keeps the sound with the switch on, but it pauses any music or podcast the cook is playing.
- **Vibration works only on Android, in Chrome and other Chromium browsers.** Safari has never had it and WebKit opposes it. Firefox removed it on desktop and silently ignores it on Android.
- **Rosa can show a system notification while it is open.** This works in Chrome, Edge and Firefox on desktop and Android, and in Safari on the Mac. On an iPhone or iPad it works only in an app installed to the home screen, from iOS 16.4. In a Safari tab on iOS the API does not exist. Permission must be asked from a tap. On Android and iOS the notification must go through the service worker (`registration.showNotification()`), which Rosa already registers.
- **While Rosa is visible, its timers fire on time.** While it is hidden they slow down or stop:
  - Chrome checks a hidden page's timers once a second. A chain of timers in a page hidden for over 5 minutes is checked once a minute.
  - Firefox enforces at least 1 second on desktop and 15 minutes on Android, and may unload the tab.
  - Safari on the Mac suspends a background tab after 4 minutes, unless the page is playing audio, has notification permission or updates its title.
  - On an iPhone, iOS suspends Safari or the home-screen app soon after it leaves the screen or the phone locks. Nothing runs until the cook comes back.
  - Chrome can freeze or discard a hidden tab.
- **So Rosa must catch up when it is shown again.** On `visibilitychange` (and `pageshow`), it can work out from the wall clock (`Date.now()`) which steps came due while it was away. `performance.now()` is no good for this: it stops while the device sleeps on every system except Windows.
- **Alerts while Rosa is closed need Web Push, sent from a server.** Notification Triggers, which would have shown a notification at a set time with no server, ended after Chrome origin trials in 2020. It never shipped. Periodic Background Sync cannot fire at a set time either.

### What this means for following a timeline on the day

- **One tap to start.** The control that starts following the timeline is the one moment Rosa can be sure of a fresh tap. In that tap it can take the wake lock, create the `AudioContext` and, if Rosa wants notifications, ask for permission. Safari needs the tap for all three. WebKit says asking for notification permission uses up the tap, so that should come last ([WebKit](https://webkit.org/blog/13862/the-user-activation-api/)).
- **Following works while Rosa stays on screen.** With the wake lock held, a phone propped up in the kitchen keeps showing the timeline, and Rosa can sound an alert, vibrate (Android) or notify on time. The wake lock's `release` event tells Rosa when the screen may sleep again, so it can say so.
- **The cook leaving Rosa is normal, and Rosa can't alert them then.** On a phone, a hidden page gets no reliable timers at all. When the cook comes back, Rosa should show what came due while they were away, such as "Potatoes in: due 18:25, 14 minutes ago", rather than replay every missed alert.
- **A laptop tab in the background can still alert, with limits.** In Chrome and Firefox a single timer still fires within about a second while the tab is hidden, and a notification can appear. Safari on the Mac suspends a hidden tab after 4 minutes unless the page has notification permission, plays audio or updates its title.
- **Progress must survive a reload.** A discarded tab, or an iPhone app the system has closed, reloads from scratch. The ready time and which steps are done must be stored, not just held in memory. This bears on where the ready time and progress on the day live.
- **On an iPhone the alert may be silent.** Rosa can switch the audio session to `playback`, at the cost of pausing the cook's music, or tell the cook that the Silent switch mutes alerts. An iPhone can't vibrate from a web page.

## 1. Keeping the screen awake

### 1.1 Support

| Browser                               | Screen Wake Lock | Source                                                                                                                                                                |
| ------------------------------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Chrome and Edge, desktop and Android  | 84+              | [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/WakeLock.json), [Chrome](https://developer.chrome.com/docs/capabilities/web-apis/wake-lock)         |
| Samsung Internet                      | 14.0+            | [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/WakeLock.json)                                                                                      |
| Firefox, desktop and Android          | 126+             | [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/WakeLock.json)                                                                                      |
| Safari on macOS                       | 16.4+            | [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/WakeLock.json), [WebKit](https://webkit.org/blog/13966/webkit-features-in-safari-16-4/)             |
| Safari on iOS, in a tab               | 16.4+            | as above                                                                                                                                                              |
| Home-screen app on iOS and iPadOS     | 18.4+            | [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/WakeLock.json), [WebKit bug 254545, comment 65](https://bugs.webkit.org/show_bug.cgi?id=254545#c65) |
| Other browsers on iOS (WebKit inside) | 18.4+            | [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/WakeLock.json) ("WebView on iOS")                                                                   |

- From iOS 16.4 to 18.3 the API existed in home-screen apps but did nothing there ([BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/WakeLock.json)). Apple's Jen Simmons wrote on 31 March 2025 that it "now works in Home Screen Web Apps on iOS and iPadOS 18.4" ([WebKit bug 254545, comment 65](https://bugs.webkit.org/show_bug.cgi?id=254545#c65)). A regression reported on iOS 26.1 was withdrawn the same day, as a fault in the reporter's own code (comments 69–70).
- WebKit's announcement for Safari 16.4 named "a cooking site" as a use for the API ([WebKit](https://webkit.org/blog/13966/webkit-features-in-safari-16-4/)). Chrome's guide gives "a recipe app that keeps the screen on while you bake a cake or cook dinner" ([Chrome](https://developer.chrome.com/docs/capabilities/web-apis/wake-lock)).
- The spec is a [W3C Working Draft of 24 November 2026](https://www.w3.org/TR/screen-wake-lock/). The `screen-wake-lock` Permissions Policy only matters for iframes, so not for Rosa.

### 1.2 When a request fails

The spec rejects `navigator.wakeLock.request("screen")` if the document is not fully active, is hidden, is blocked by Permissions Policy, or the browser denies it ([spec](https://www.w3.org/TR/screen-wake-lock/)). The browsers differ on what else they check.

- **Chrome** grants every screen wake lock to a visible page. Its permission code returns "allow" for `WAKE_LOCK_SCREEN` with no other check ([wake_lock_permission_context.cc, line 33](https://chromium.googlesource.com/chromium/src/+/8115a79852c8b8e34eb11576368af48fe6e8fb36/components/permissions/contexts/wake_lock_permission_context.cc#33)). It needs no tap. It only records, for its usage statistics, requests made without one ([wake_lock.cc, lines 132–138](https://chromium.googlesource.com/chromium/src/+/8115a79852c8b8e34eb11576368af48fe6e8fb36/third_party/blink/renderer/modules/wake_lock/wake_lock.cc#132)). Chrome's guide says the browser "can refuse the request for various reasons (for example, because the battery charge level is too low)" ([Chrome](https://developer.chrome.com/docs/capabilities/web-apis/wake-lock)). I found no such check in Chromium's permission code.
- **Firefox** needs no tap either ([WakeLockJS.cpp, lines 58–84](https://github.com/mozilla-firefox/firefox/blob/4a6d5e67e2d8dc7efb009e2213ef8391d84ff784/dom/power/WakeLockJS.cpp#L58-L84)). At 5% battery or less and not charging, it resolves the request but does not actually hold the lock ([lines 36 and 88–97](https://github.com/mozilla-firefox/firefox/blob/4a6d5e67e2d8dc7efb009e2213ef8391d84ff784/dom/power/WakeLockJS.cpp#L88-L97)).
- **Safari** needs a tap for the first request. If the page has no recent tap ("transient activation") and has not been granted before, it rejects with `NotAllowedError: Permission was denied`. Once one request has succeeded with a tap, later requests from the same page succeed without one ([WakeLock.cpp, lines 75–86](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebCore/Modules/screen-wake-lock/WakeLock.cpp#L75-L86)). This "previously authorized" flag lives on `navigator.wakeLock`, so a reload needs a new tap.
  - Before April 2023, Safari also refused the re-request on return from the home screen. That was [WebKit bug 255363](https://bugs.webkit.org/show_bug.cgi?id=255363), fixed in WebKit on 25 April 2023. I couldn't confirm the first Safari release that shipped the fix. Current WebKit has it.
  - WebKit's User Activation post lists `navigator.wakeLock.request()` among APIs that need a tap ([WebKit](https://webkit.org/blog/13862/the-user-activation-api/)).
- When a request fails for a hidden reason, the spec says the page still sees a success, "indistinguishable from a successful lock acquisition to avoid user fingerprinting" ([spec](https://www.w3.org/TR/screen-wake-lock/)). So a held lock is not a promise that the screen stays on.

### 1.3 When the lock is released

- **Page hidden.** When the document becomes hidden, the browser releases all its screen locks ([spec](https://www.w3.org/TR/screen-wake-lock/); WebKit: [WakeLockManager.cpp, lines 104–111](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebCore/Modules/screen-wake-lock/WakeLockManager.cpp#L104-L111)). That covers switching tab or app, minimising the window, and locking the phone with its button. The lock must also not apply after the user switches the screen off by hand.
- **The browser decides.** "A user agent may release a wake lock at any time." The spec's examples are abnormal operation, "Battery is considered low and discharging", "The user turns on some kind of device power conservation mode", and an OS set to dim the screen when the user is away ([spec](https://www.w3.org/TR/screen-wake-lock/)).
- **Battery saver and Low Power Mode.** Firefox releases locks at 5% battery or less, unless charging ([WakeLockJS.cpp, lines 239–247](https://github.com/mozilla-firefox/firefox/blob/4a6d5e67e2d8dc7efb009e2213ef8391d84ff784/dom/power/WakeLockJS.cpp#L239-L247)). I found no battery or power-mode rule in WebKit's or Chromium's wake lock code. I found no Apple or Google statement on whether iOS Low Power Mode or Android Battery Saver overrides a held lock. Untested.
- **Losing the page.** A document that stops being fully active loses its locks ([spec](https://www.w3.org/TR/screen-wake-lock/)).

Each release fires a `release` event on the `WakeLockSentinel` (all browsers above, [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/WakeLockSentinel.json)).

### 1.4 Taking it back

Released locks are not restored. The page must ask again. Chrome's guide listens for `visibilitychange` and requests a new lock when the page is visible again ([Chrome](https://developer.chrome.com/docs/capabilities/web-apis/wake-lock)):

```js
document.addEventListener('visibilitychange', async () => {
  if (wakeLock !== null && document.visibilityState === 'visible') {
    wakeLock = await navigator.wakeLock.request('screen');
  }
});
```

This works without a tap in Chrome and Firefox. It also works in Safari, provided an earlier request in the same page load was made in a tap (1.2).

## 2. Alerts while Rosa is open

### 2.1 Sound without a fresh tap

**The rule in each engine.** The Web Audio spec lets a browser refuse to start an `AudioContext` until the page "has sticky activation", meaning the user has tapped or typed in it at some point ([Web Audio API 1.1, Editor's Draft of 17 November 2026](https://webaudio.github.io/web-audio-api/)). A tap gives "transient activation" for a few seconds and "sticky activation" for the life of the page ([HTML](https://html.spec.whatwg.org/multipage/interaction.html#tracking-user-activation)).

| Engine          | What lets audio start                                                                                                                          | Source                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Chrome and Edge | Any earlier tap in the page (sticky activation). Also an installed app, or high media engagement on desktop                                    | [Chrome](https://developer.chrome.com/blog/autoplay), [autoplay_policy.cc, lines 88–125](https://chromium.googlesource.com/chromium/src/+/8115a79852c8b8e34eb11576368af48fe6e8fb36/third_party/blink/renderer/core/html/media/autoplay_policy.cc#88), [audio_context.cc, line 1603](https://chromium.googlesource.com/chromium/src/+/8115a79852c8b8e34eb11576368af48fe6e8fb36/third_party/blink/renderer/modules/webaudio/audio_context.cc#1603) |
| Firefox         | Any earlier tap in the page (sticky activation), by default                                                                                    | [MDN](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay) (`media.autoplay.block-webaudio`)                                                                                                                                                                                                                                                                                                                                      |
| Safari          | A tap within the last few seconds (transient activation). After an `AudioContext` has started once, that context can start again without a tap | [AudioContext.cpp, lines 98–106 and 775–791](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebCore/Modules/webaudio/AudioContext.cpp#L775-L791)                                                                                                                                                                                                                                                          |

- **Chrome.** An `AudioContext` made before any tap starts "suspended". The page must call `resume()` after a tap, or call `start()` on a node ([Chrome](https://developer.chrome.com/blog/autoplay)). Chromium allows audio when the frame "has sticky user activation". So a context created or resumed minutes after the cook's last tap still starts.
- **Safari.** WebKit checks `hasTransientActivation()` when an `AudioContext` first begins playing. It then removes the restriction from that context for good ([AudioContext.cpp](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebCore/Modules/webaudio/AudioContext.cpp#L98-L106)). `<audio>` elements work the same way, one element at a time. Once one plays in a tap, that element's restrictions are lifted ([HTMLMediaElement.cpp, lines 4735–4736 and 9577–9602](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebCore/html/HTMLMediaElement.cpp#L9577-L9602)). WebKit's advice since 2017 is to "assume any use of `<video>` or `<audio>` requires a user gesture click to play" ([WebKit](https://webkit.org/blog/7734/auto-play-policy-changes-for-macos/)).
- **So the "unlock" that works everywhere** is to create one `AudioContext` (or call `resume()` on it) inside a tap handler, keep it for the whole session, and play every alert through it. With an `<audio>` element instead, reuse the same element.
- **No reliable way to ask first.** `navigator.getAutoplayPolicy()` reports whether audio may start, but only Firefox 112+ has it ([BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/Navigator.json)). Elsewhere, check `audioContext.state` after `resume()`.

**Interruptions.** The system can halt audio, for example when another app takes the speaker or a call comes in. The context's `state` becomes `"interrupted"`. When the interruption ends, the spec returns it to `"running"` by itself ([Web Audio, section 2.7](https://webaudio.github.io/web-audio-api/)). Safari has the `"interrupted"` state from 9 and Chrome from 136. Firefox does not have it ([BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/BaseAudioContext.json)). WebKit interrupts a page's audio when the app goes to the background, unless the page's audio session type is `playback` or `play-and-record` ([AudioContext.cpp, lines 897–906 and 1051–1066](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebCore/Modules/webaudio/AudioContext.cpp#L1051-L1066)). Rosa can listen for `statechange` and check `state` on `visibilitychange`. I couldn't confirm from a source how reliably iOS brings the context back after the app returns, so a "turn sound back on" control is a sensible fallback.

**The iPhone Silent switch.** By default, Web Audio on iOS uses the system's "ambient" audio category. Apple's docs say of that category: "Screen locking and the Silent switch … silence your audio" ([Apple, ambient](https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/ambient)).

- Two WebKit bug threads agree. Youenn Fablet, an editor of the Audio Session spec, wrote that the `transient` type maps to the ambient category, so the Silent switch mutes it ([WebKit bug 264473](https://bugs.webkit.org/show_bug.cgi?id=264473)). Jean-Yves Avenard wrote that the default type is ambient and that `playback` stops the muting ([WebKit bug 237322, comment 6](https://bugs.webkit.org/show_bug.cgi?id=237322#c6)).
- The `playback` category "continues with the Silent switch set to silent". By default it is "nonmixable", so it interrupts other audio, such as the cook's music or podcast ([Apple, playback](https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/playback)).
- The page chooses with `navigator.audioSession.type`, in Safari 16.4+ on macOS and iOS. Chrome does not have it, and Firefox only in preview builds ([BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/AudioSession.json)). The spec calls `transient` "a notification ping" and `playback` "music playback, podcasts" ([Audio Session, Editor's Draft of 13 November 2024](https://w3c.github.io/audio-session/)). On iOS only `playback` gets past the Silent switch.

### 2.2 Vibration

| Browser                 | `navigator.vibrate()`                                          |
| ----------------------- | -------------------------------------------------------------- |
| Chrome on Android       | 32+. Needs an earlier tap (since Chrome 60) and a visible page |
| Samsung Internet        | 2.0+, same rules as Chrome                                     |
| Firefox on Android      | Returns `true` but does not vibrate (since 79)                 |
| Firefox on desktop      | Removed in 129                                                 |
| Safari, macOS and iOS   | Never supported                                                |
| Desktop Chrome and Edge | The method exists; laptops have no vibration motor             |

Sources: [BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/Navigator.json), [Vibration API implementation report](https://w3c.github.io/vibration/reports/implementation.html).

- The spec returns `false` unless the page has sticky activation, and does nothing while the page is hidden. It stops any running vibration when the page becomes hidden ([Vibration API](https://w3c.github.io/vibration/)). So, like sound, an earlier tap is enough.
- WebKit's formal position is "Oppose" ([WebKit standards-positions #267](https://github.com/WebKit/standards-positions/issues/267), via the [implementation report](https://w3c.github.io/vibration/reports/implementation.html)). Firefox disabled it on Android over abuse concerns ([Firefox bug 1653318](https://bugzil.la/1653318)) and removed it on desktop in 129 ([Firefox bug 1900037](https://bugzil.la/1900037)). There is no web API that vibrates an iPhone.

### 2.3 Notifications while Rosa is open

A page can show a system notification with no server. It needs the user's permission, and on some platforms it must go through a service worker.

| Where                               | `new Notification()` | `registration.showNotification()` | Notes                                                              |
| ----------------------------------- | -------------------- | --------------------------------- | ------------------------------------------------------------------ |
| Chrome and Edge, desktop            | Chrome 20+           | Chrome 42+                        | Not in Incognito                                                   |
| Chrome on Android, Samsung Internet | Throws `TypeError`   | 42+ (Samsung 4.0+)                | Must use the service worker                                        |
| Firefox, desktop and Android        | 22+                  | 44+                               |                                                                    |
| Safari on macOS                     | 7+                   | 16+ (macOS Ventura and later)     |                                                                    |
| Safari on iOS, in a tab             | Not available        | Not available                     | `Notification` is undefined                                        |
| Home-screen app on iOS and iPadOS   | Not available        | 16.4+                             | Manifest `display` must not be the default; Rosa's is `standalone` |
| Other browsers on iOS               | Not available        | Not available                     |                                                                    |

Sources: [BCD, Notification](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/Notification.json), [BCD, ServiceWorkerRegistration](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/ServiceWorkerRegistration.json).

- **Permission.** Firefox 72+ only allows `Notification.requestPermission()` in response to a user gesture ([BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/Notification.json)). WebKit consumes a tap for it ([WebKit](https://webkit.org/blog/13862/the-user-activation-api/)). On iOS the request must come "in response to direct user interaction — such as tapping on a 'subscribe' button" ([WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). So ask from a tap everywhere.
- **No push needed.** Called from a page, WebKit's `showNotification()` checks only that the registration has an active worker and that permission is granted ([ServiceWorkerRegistration.cpp, lines 288–308](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebCore/workers/service/ServiceWorkerRegistration.cpp#L288-L308)). Apple's posts only describe notifications that arrive by push. I found no Apple statement for or against a home-screen app showing one from the page, and I could not test it.
- **Rosa already has what this needs.** It registers Angular's service worker (`provideServiceWorker('ngsw-worker.js')` in `src/app/app.config.ts`), and its manifest sets `"display": "standalone"`.
- **Caveats on iOS.**
  - Taps on notifications do not always reach the service worker's `notificationclick` handler ([WebKit bug 268797](https://bugs.webkit.org/show_bug.cgi?id=268797), open).
  - I could not confirm whether iOS shows the banner while the home-screen app itself is on screen.
  - `window.Notification` is deliberately absent in Safari tabs on iOS ([WebKit bug 247315](https://bugs.webkit.org/show_bug.cgi?id=247315), WONTFIX).
- **Where notifications help most.** On a phone, a page that is off screen is suspended (section 3), so it can't fire a notification at the right time. Notifications matter most on a laptop, where a background tab still runs. On the Mac, WebKit also lets a page with notification permission run in the background (3.2).

## 3. Clocks while the page is away

### 3.1 When a page counts as hidden

A page becomes hidden when its tab is in the background, its window is minimised or fully covered, or "the device's screen is off" ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)). On a phone that includes switching to another app and locking the phone. While a page is visible, its timers are not throttled ([Chrome](https://developer.chrome.com/blog/timer-throttling-in-chrome-88); WebKit: [Page.cpp, lines 3441–3458](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebCore/page/Page.cpp#L3441-L3458)).

### 3.2 What each browser does to a hidden page

| Browser                            | Timers in a hidden page                                                                                   | Can it stop the page altogether?                                                                      |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Chrome and Edge                    | Checked once a second. Once a minute for chains of 5+ timers after 5 minutes hidden and 30 seconds silent | Yes: frozen or discarded at the browser's discretion; frozen with Energy Saver on if CPU-heavy (133+) |
| Firefox desktop                    | At least 1 second; budget-based throttling                                                                | Not covered by the sources                                                                            |
| Firefox Android                    | At least 15 minutes                                                                                       | Yes: "may unload them entirely"                                                                       |
| Safari on macOS                    | Aligned to 1 second                                                                                       | Yes: background tab suspended after 4 minutes, unless exempt                                          |
| Safari and home-screen apps on iOS | Not documented                                                                                            | Yes: iOS suspends the app when it leaves the screen                                                   |

**Chrome.** The rules come from [Chrome's post on Chrome 88](https://developer.chrome.com/blog/timer-throttling-in-chrome-88):

- Timers in a visible page, or one that "has made noises in the past 30 seconds", run on time. A silent audio track does not count as noise.
- Otherwise timers are checked once a second while any of these holds: the chain count is below 5, the page has been hidden for under 5 minutes, or WebRTC is in use.
- When none holds, the page has been silent for 30 seconds and WebRTC is off, timers are checked once a minute ("intensive throttling", Chrome 88+).
- A timer set inside another timer's callback is "chained", and each iteration of a `setInterval` is part of a chain. A `setTimeout` set from an event handler starts no chain. So a single timer for the next step's due time, set when the timeline changes or the page is shown, still fires within about a second, however long the tab has been hidden.

Chrome may also freeze a page, which stops "JavaScript timers and fetch callbacks", or discard it ([Page Lifecycle API](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)). Since Chrome 133, with Energy Saver on, it freezes tabs that have been "hidden and silent for more than five minutes" and use a lot of CPU ([Chrome](https://developer.chrome.com/blog/freezing-on-energy-saver)).

**Firefox.** At least 1 second for inactive tabs on desktop, at least 15 minutes on Android, and Android "may unload them entirely". Firefox does not throttle a tab that has an `AudioContext` ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout#timeouts_in_inactive_tabs)). MDN also describes budget-based throttling shared by Chrome and Firefox ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)).

**Safari on macOS.**

- WebKit aligns timers in hidden pages to 1 second ([DOMTimer.h, line 54](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebCore/page/DOMTimer.h#L54), [UnifiedWebPreferences.yaml, lines 3112–3122](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WTF/Scripts/Preferences/UnifiedWebPreferences.yaml#L3112-L3122)).
- It suspends a background tab's web process after 4 minutes. The commit that cut this from 8 minutes landed in February 2026 ([WebKit bug 307039](https://bugs.webkit.org/show_bug.cgi?id=307039), [commit 306947@main](https://commits.webkit.org/306947@main), [WebProcessPool.cpp, lines 3390–3397](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebKit/UIProcess/WebProcessPool.cpp#L3390-L3397)). The delay is built for macOS only ([PlatformEnableCocoa.h, lines 1216–1218](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WTF/wtf/PlatformEnableCocoa.h#L1216-L1218)). I couldn't confirm which Safari release first shipped the 4-minute value.
- WebKit keeps a page running in the background while it plays audio ([WebPageProxy.cpp, lines 4372–4377](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebKit/UIProcess/WebPageProxy.cpp#L4372-L4377)). It also keeps running a page that has been granted notification permission or has shown a notification ([lines 18968–18971 and 19498–19511](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebKit/UIProcess/WebPageProxy.cpp#L19498-L19511)), and a page that changes its title without user action, on the Mac ([lines 12447–12461](https://github.com/WebKit/WebKit/blob/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41/Source/WebKit/UIProcess/WebPageProxy.cpp#L12447-L12461)). These are WebKit's rules. I did not test what Safari itself adds on top.

**iPhone and iPad.**

- When the user leaves an app, UIKit "moves the associated scene to the background state and eventually to the suspended state", and "can disconnect a background or suspended scene at any time to reclaim its resources" ([Apple](https://developer.apple.com/documentation/uikit/managing-your-app-s-life-cycle)). That covers Safari and home-screen web apps alike.
- I found no WebKit or Apple document that says how long a hidden page keeps running on iOS. Plan on timers not running at all while Rosa is off screen or the phone is locked, and on Rosa sometimes being reloaded when the cook comes back.

### 3.3 What a page sees when it comes back

- **`visibilitychange`** fires on `document` when the page is shown again, with `document.visibilityState === 'visible'`. All current browsers support it fully: Chrome 62+, Firefox 56+, Safari 14.1+, iOS 14.5+ ([BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/Document.json)).
- **`pageshow`** with `event.persisted` fires when a page comes back from the back/forward cache ([Page Lifecycle API](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)).
- **`resume`** fires when Chrome unfreezes a page (Chrome 68+). Firefox and Safari don't have it ([BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/Document.json)).
- **`document.wasDiscarded`** is true after Chrome on desktop reloads a discarded tab (Chrome 68+). Android support was still being tracked ([Page Lifecycle API](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)).
- **A page that was killed** comes back as a fresh load. All it has is what it stored.

### 3.4 Which clock to catch up from

- **Use `Date.now()`.** The High Resolution Time spec says the monotonic clock behind `performance.now()` "should be used for measurement, rather than user-visible times. For any time communication with the user, use the wall clock" ([High Resolution Time](https://w3c.github.io/hr-time/)). A step's time on the timeline is a time of day, so the wall clock is the natural reference.
- **`performance.now()` stops during sleep.** It does not keep counting while the device sleeps, except in browsers on Windows ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Performance/now#ticking_during_sleep); open spec issue [w3c/hr-time#115](https://github.com/w3c/hr-time/issues/115)). A page that measured elapsed time with it would fall behind after the phone slept.
- **The wall clock can move.** It "sometimes needs to be adjusted", for example by a time sync ([High Resolution Time](https://w3c.github.io/hr-time/)). Working out what is due from `Date.now()` each time the page is shown copes with that. Counting down from a stored start time does not.

A catch-up that fits these facts: whenever the page is shown or loads, read `Date.now()`, find every step whose time has passed and that isn't marked done, and set one `setTimeout` for the next due step. Don't rely on a ticking `setInterval` to fire alerts. Timer callbacks that came due while the page was frozen may run late, all at once, when it is shown, so the catch-up should decide what to alert, not those callbacks.

## 4. Alerts while Rosa is closed

### 4.1 Only Web Push can do it, and it needs a server

- Push messages are sent by an "application server", defined as "server-side components of a web application". The application server asks the browser's push service to deliver to the subscription's endpoint. The service worker is then started, "even if that web application is not currently active" ([Push API](https://w3c.github.io/push-api/)).
- On iOS and iPadOS, Web Push came in 16.4 for home-screen apps only, through Apple's Push Notification service ([WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). Declarative Web Push (iOS and iPadOS 18.4) removes the need for a service worker. It still delivers a message sent to a push subscription ([WebKit](https://webkit.org/blog/16535/meet-declarative-web-push/)).
- To ring at a step's due time, something must send the push at that time. Rosa has no server, so this is out of reach. The map already lists it as out of scope.

### 4.2 What became of Notification Triggers

- Notification Triggers would have added a `showTrigger` option taking a `TimestampTrigger`, "to schedule notifications without using push messages" ([Chrome Platform Status](https://chromestatus.com/feature/5133150283890688)).
- It ran as a Chrome origin trial in Chrome 80–83. A second trial for Chrome 86–88 was approved in September 2020 ([blink-dev](https://groups.google.com/a/chromium.org/g/blink-dev/c/xOTmlUxPj7A)).
- Chrome's docs now say its development "has ended", because "It wasn't clear that we could provide consistent and reliable experiences across platforms" ([Chrome](https://developer.chrome.com/docs/web-platform/notification-triggers)).
- The code is still in Chromium, behind the `NotificationTriggers` flag with status `experimental`. That means off unless the user turns on experimental web platform features ([runtime_enabled_features.json5, line 5239](https://chromium.googlesource.com/chromium/src/+/8115a79852c8b8e34eb11576368af48fe6e8fb36/third_party/blink/renderer/platform/runtime_enabled_features.json5#5239), [timestamp_trigger.idl](https://chromium.googlesource.com/chromium/src/+/8115a79852c8b8e34eb11576368af48fe6e8fb36/third_party/blink/renderer/modules/notifications/timestamp_trigger.idl)).
- Firefox and Safari gave "No signal" ([Chrome Platform Status](https://chromestatus.com/feature/5133150283890688)). browser-compat-data has no entry for it.

### 4.3 Nothing else fills the gap

- **Periodic Background Sync** is in Chrome and Edge 80+ and Samsung Internet 13+, not Firefox or Safari ([BCD](https://github.com/mdn/browser-compat-data/blob/v8.1.13/api/ServiceWorkerRegistration.json)). The browser picks when it runs. Chrome's Notification Triggers page says its cadence "isn't sufficient" for this use ([Chrome](https://developer.chrome.com/docs/web-platform/notification-triggers)).
- **A server-less web page has no way to wake itself at a set time.** None of the APIs above can do it, and I found no other.

## Sources

Specs:

- [Screen Wake Lock API, W3C Working Draft of 24 November 2026](https://www.w3.org/TR/screen-wake-lock/)
- [Web Audio API 1.1, Editor's Draft of 17 November 2026](https://webaudio.github.io/web-audio-api/)
- [Audio Session, Editor's Draft of 13 November 2024](https://w3c.github.io/audio-session/)
- [Vibration API](https://w3c.github.io/vibration/) and its [implementation report](https://w3c.github.io/vibration/reports/implementation.html)
- [Push API](https://w3c.github.io/push-api/)
- [High Resolution Time](https://w3c.github.io/hr-time/)
- [HTML, user activation](https://html.spec.whatwg.org/multipage/interaction.html#tracking-user-activation)

Compatibility data: [MDN browser-compat-data 8.1.13](https://github.com/mdn/browser-compat-data/releases/tag/v8.1.13).

Vendor docs and posts:

- Chrome: [Autoplay policy](https://developer.chrome.com/blog/autoplay), [Timer throttling in Chrome 88](https://developer.chrome.com/blog/timer-throttling-in-chrome-88), [Page Lifecycle API](https://developer.chrome.com/docs/web-platform/page-lifecycle-api), [Freezing on Energy Saver](https://developer.chrome.com/blog/freezing-on-energy-saver), [Screen Wake Lock](https://developer.chrome.com/docs/capabilities/web-apis/wake-lock), [Notification Triggers](https://developer.chrome.com/docs/web-platform/notification-triggers)
- WebKit: [Safari 16.4 features](https://webkit.org/blog/13966/webkit-features-in-safari-16-4/), [Web Push for web apps on iOS and iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/), [The User Activation API](https://webkit.org/blog/13862/the-user-activation-api/), [Meet Declarative Web Push](https://webkit.org/blog/16535/meet-declarative-web-push/), [Auto-play policy changes for macOS](https://webkit.org/blog/7734/auto-play-policy-changes-for-macos/)
- Apple: [AVAudioSession ambient category](https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/ambient), [playback category](https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/playback), [Managing your app's life cycle](https://developer.apple.com/documentation/uikit/managing-your-app-s-life-cycle)
- MDN: [setTimeout delays](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout#reasons_for_longer_delays_than_specified), [Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API), [performance.now()](https://developer.mozilla.org/en-US/docs/Web/API/Performance/now), [Autoplay guide](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay)

Source code, pinned: [WebKit f82d8dc](https://github.com/WebKit/WebKit/tree/f82d8dc463d52ca5ca5cd5aae796fe9aff122b41), [Chromium 8115a79](https://chromium.googlesource.com/chromium/src/+/8115a79852c8b8e34eb11576368af48fe6e8fb36), [Firefox 4a6d5e6](https://github.com/mozilla-firefox/firefox/tree/4a6d5e67e2d8dc7efb009e2213ef8391d84ff784).
