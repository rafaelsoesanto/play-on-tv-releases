# Play on TV

Find a video on your Android phone and send it to your Android TV. The TV plays it on its own, so
you can lock the phone, use it for something else or leave the house with it.

> [!NOTE]
> This is a personal project, and all of its code was written by [Claude](https://claude.ai) in Claude Code.
> Use it at your own risk.

<p>
  <img src="screenshots/tv-home.png" width="49%" alt="The TV's home screen, with Resume for the last video and more to watch below">
  <img src="screenshots/tv-controls.png" width="49%" alt="The player's controls on the TV">
</p>
<p>
  <img src="screenshots/tv-player.png" width="49%" alt="A film playing on the TV with subtitles">
  <img src="screenshots/tv-next-episode.png" width="49%" alt="The countdown to the next episode">
</p>
<p>
  <img src="screenshots/phone-browser.png" width="24%" alt="The phone's browser after finding a video">
  <img src="screenshots/phone-send.png" width="24%" alt="Choosing the TV to send it to">
  <img src="screenshots/phone-remote.png" width="24%" alt="The phone as a remote, with the queue">
  <img src="screenshots/phone-home.png" width="24%" alt="The app's home screen on the phone">
</p>

## Install

Download **[PlayOnTV.apk](https://github.com/rafaelsoesanto/play-on-tv-releases/releases/latest/download/PlayOnTV.apk)**
(under 2 MB, Android 7 or newer). The TV and the phone use the same file.

1. Install it on both, and connect them to the same Wi-Fi.
2. Open it once on the TV.
3. On the phone, type a website or a search in the app and open a page with a video.
4. Tap **Play on TV** when it says *Video found*. The first time, type the code the TV shows.

From other apps, use **Share → Play on TV**, or choose it as the external player in apps like Aniyomi.

After that, the app checks for a new version once a day and offers to install it.

## On the TV

- The Watchlist remembers where you stopped. It works with the TV remote alone, without the phone.
- Shows go on to the next episode, and **Skip intro** appears when the website gives the times.
- Videos you queue from the phone play one after another.
- Subtitles come from the video, the website or OpenSubtitles (free account needed).
- It picks the best quality unless you choose another. You can also change the speed and the audio track.
- Two videos can play at once, side by side or with one in a corner, if the TV can handle it.

## On the phone

- The browser blocks ads and pop-ups, and forgets cookies and history when you close it.
- The remote controls playback, volume, subtitles and the queue.
- **Watch here** plays the video on the phone instead.

## Good to know

- Netflix, Disney+ and other services with copy protection don't work.
- The TV only accepts videos from devices you've paired with it.
- Some links stop working after a while, mostly ones sent from video apps. The Watchlist marks these with
  *link may expire*. If one no longer plays, send it again from the phone.
- A video paused in the background is unloaded after 5 minutes, and continues from the same spot.
- If videos don't start while you're in another TV app, allow **Display over other apps** in the app's
  settings on the TV. Some TVs don't have that setting. You can turn it on from a computer instead:

  ```
  adb shell appops set com.tvcast.app SYSTEM_ALERT_WINDOW allow
  ```

---
<sub>The screenshots show *Big Buck Bunny*, *Sintel*, *Elephants Dream* and *Tears of Steel* (© Blender Foundation, CC BY).
Only use the app for videos you have the right to watch.</sub>
