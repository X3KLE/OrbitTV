# OrbitTV

A cable box, rebuilt as an Android TV app. Everything works from a normal TV remote.

**Made by [X3KLE](https://github.com/X3KLE)** · about 22,000 lines of Kotlin, including 109 tests

![OrbitTV's channel guide](images/guide.png)

## What it does

- **A real channel guide** that you scroll like a cable box. Type a channel number to jump straight to it.
- **Live TV** with an info banner, favorites and quick options.
- **Picture-in-picture**, so you can watch two channels at once. You choose the corner and the size.
- **Multi-view**, with up to four channels on screen.
- **On demand** movies and shows, with "continue watching".
- **One search** across live TV and on demand.
- **A high-contrast guide** that's easier to read.

| Home | Live TV |
|---|---|
| ![Home screen](images/home.png) | ![Live TV with the info banner](images/live-tv-banner.png) |
| **Picture-in-picture** | **Any corner, any size** |
| ![A small second channel in the top corner](images/picture-in-picture.png) | ![A larger second channel in the bottom corner](images/picture-in-picture-large.png) |
| **On demand** | **Search** |
| ![On demand page](images/on-demand.png) | ![Search results with an on-screen keyboard](images/search.png) |
| **Sports** | **Favorites** |
| ![Sports tab](images/sports.png) | ![Favorite channels](images/favorites.png) |
| **High-contrast guide** | **Main menu** |
| ![Guide with a light, high-contrast grid](images/guide-high-contrast.png) | ![Main menu](images/menu.png) |
| **Settings** | **Picture-in-picture settings** |
| ![Settings grid](images/settings.png) | ![Choosing the picture-in-picture corner](images/settings-picture-in-picture.png) |

*All channels, shows and times on these screens are made up. OrbitTV is only a player: it doesn't come with any channels or TV service.*

## How it's built

- **Screens:** Jetpack Compose, with every screen designed for a remote instead of a touchscreen.
- **Video:** a small pool of players for the main picture, picture-in-picture and multi-view. Each one exists only while it's on screen.
- **Data:** a SQLite database for channels, guide listings, favorites, search and where you stopped watching.
- **Background work:** channel and guide updates wait until nothing is playing, unless the guide is about to run out.

## The hard parts

TV sticks have slow processors and little memory, and TV streams drop all the time. Most of the work went into hiding that.

**A guide that unpacks to over 500 MB.** One public TV guide holds 1.1 million listings for 13,000 channels, and the app needs about 160 of them. Reading it the normal way kept a processor core busy for a minute or two and made the picture stutter. I wrote a reader that scans the raw bytes, checks which channel each listing belongs to, and skips the ones nobody needs.

**A picture that never goes black.** Moving from live TV to the guide used to restart the video, which could mean seconds of black screen. Now there's one video view for the life of the app. It sits under every screen and simply moves and resizes.

**Streams that drop.** Some services close the connection about once a minute. The app reconnects underneath the player, so the picture keeps going from what's already loaded. If a channel keeps stalling, it switches to another feed and remembers which ones have been unreliable.

**Building a cushion.** Live TV arrives in real time, so there's normally nothing saved up for a bad moment. When the buffer runs low, OrbitTV plays 2% slower and keeps the voices at the right pitch until it has enough in hand.

**Matching channels.** Services name the same channel in many different ways. The app strips out country tags, quality labels and punctuation, then matches each one to the right number in the lineup.

## Testing

Tests cover the guide reader, channel matching, search and the database. Another set draws the app's real screens without a TV, which is also how the images on this page were made.

## Where it stands

The DVR screens are designed, but recording isn't built yet.

![The DVR screen design](images/dvr-design.png)

## Built with

Kotlin, Jetpack Compose, Media3 (ExoPlayer), Coroutines, WorkManager and SQLite for Android TV. Tested with Robolectric and Roborazzi.

---

Made by [X3KLE](https://github.com/X3KLE), with help from AI coding tools including Claude. The code is private; this page is a showcase. See [all my projects](https://github.com/X3KLE/X3KLE).
