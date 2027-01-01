# EMGplayer

![EMGplayer cover](images/cover.png)

## Purchase

Choose a store to purchase an authorized copy.

| Store | Purchase |
| --- | --- |
| Ko-fi | [![Buy on Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20on%20Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/s/68338e3f2d) |
| Gumroad | [![Buy on Gumroad](https://img.shields.io/badge/Gumroad-Buy%20on%20Gumroad-36A9AE?logo=gumroad&logoColor=white)](https://emiliosg11.gumroad.com/l/emgplayer) |

The purchase includes the complete EMGplayer source code for the licensed
buyer. The included license allows personal and commercial use and white-label
customization in projects the buyer owns or develops for clients. It does not
allow selling EMGplayer itself as a separate product. A developer may sell
their own website, application, or service that integrates EMGplayer, and may
deliver that project to a company or client. If the project handoff requires
source-code access, the developer may provide the EMGplayer source as part of
that same project. This is not a resale of EMGplayer: the company or client
may use the source only to operate, maintain, and modify that delivered
project, and may not extract, resell, relicense, or redistribute EMGplayer as
a separate product.

The license includes one year of limited email support and eligibility for the
next three major EMGplayer updates. No release schedule is promised. Review the
full license supplied with the product before use.

### A player shaped by years of experimenting with video on the web

For the last two years I haven't released updates for my other player projects,
**[Luxmty](https://github.com/EmilioSG11/video.js-luxmty-player-skin)** and **[Cosmos](https://github.com/EmilioSG11/videojs-cosmos-skin)**. I'm back with
**[EMGplayer](https://github.com/EmilioSG11/EMGplayer)**, a new project and a substantial rebuild
of the player experience I wanted to make next.

EMGplayer is built on Video.js 8, but the work goes well beyond changing a
stylesheet. The interface, controls, menus, playlist, mobile interactions,
icons, and supporting plugins have been brought together into a player that
can be adapted to a project rather than left looking like a default install.

Take a look at the player: [EMGplayer live demo](https://emiliosg11.github.io/emg-player.io/).

> **EMGplayer is a commercial product.** An authorized purchase includes the
> complete EMGplayer source code for the license holder, for personal or
> commercial projects and white-label deployments, under the license supplied
> with the product.

## The player

EMGplayer brings playback, navigation, settings, and video information into a
single responsive interface. The control bar is configurable: controls can be
enabled, removed, and reordered, so an implementation can keep the buttons it
needs and leave out the rest.

The included control-bar options cover:

- Play, pause, replay, volume, fullscreen, and Picture-in-Picture.
- Forward and backward skip buttons, with configurable placement in the
  control bar or as on-video overlay controls.
- Previous and next playlist navigation.
- Current time, remaining time, divider, duration, live status, and seek-to-live
  controls.
- Progress bar and current-chapter display.
- Playback speed, chapter navigation, audio descriptions, captions, subtitles,
  audio tracks, and the settings menu.
- Optional player logo, frame capture, and download buttons.

Time readouts can be shown around the progress bar and adjusted separately for
desktop and mobile layouts. The control bar can be rearranged without changing
the player code. Buttons, text, icons, tooltips, and touch effects have
additional configuration options.

## Timeline, chapters, and previews

The timeline is more than a seek bar. It can show chapter markers, the current
chapter, and thumbnail previews while the viewer browses through a video.
Preview images can come from WebVTT storyboard files and sprite sheets; chapter
thumbnails can be provided separately.

Included timeline and navigation features:

- Smooth seeking and configurable scrubbing behavior for desktop and touch
  devices.
- Optional time displays along the progress bar, with separate desktop and
  mobile visibility settings.
- WebVTT chapter markers and chapter navigation in the player settings.
- A current-chapter label that can be placed with the progress bar or in the
  control bar.
- Storyboard previews while seeking, including mobile fullscreen support.
- Chapter thumbnail support and scripts for generating storyboard and chapter
  images.
- Skip Intro buttons that appear during a configured intro range.

Storyboards and chapter images are optional; they are only needed for projects
that want timeline previews or chapter artwork.

## Playback and media

The player uses Video.js 8 and its HTML5 playback stack, with the included
Video.js HTTP Streaming integration for adaptive streaming. It also includes
YouTube playback integration. Actual playback capabilities depend on the
source, browser, device, and the services used to deliver the media.

Available playback features include:

- HTML5 media playback and YouTube integration.
- HLS and DASH playback through the Video.js streaming stack, where supported
  by the media and browser.
- Adaptive quality selection and a manual quality menu, with resolution labels
  when available.
- Playback speed controls with configurable values and display choices,
  including a slider with preset buttons or a list.
- Subtitle, caption, audio-track, and audio-description selection.
- Live playback UI, live indicators, and a seek-to-live action.
- Resume playback that saves and restores positions in the current browser for
  supported sources.
- Configurable preload, playback, buffering, and quality-change behavior.

## Playlist and video information

The built-in playlist UI adapts to the available space and can use horizontal
or vertical layouts. Playlist entries can include sources, a thumbnail,
description, author, tracks, chapters, preview assets, and other per-video
details.

The playlist supports:

- Previous and next video navigation.
- Configurable autoplay delay and behavior when selecting an item.
- Responsive layouts and aspect-ratio-aware cards.
- Optional descriptions, author names, video IDs, and live indicators.
- Resume frames for videos with saved playback positions.
- Title-bar updates using the selected video's name, description, and author.
- Per-item intro ranges and preview/chapter assets.

The player can also be configured for direct playback without the playlist.
See the setup guide for the two configuration paths.

## Settings, sharing, and context menu

The settings menu groups playback choices in one place. Its sections can be
reordered and include:

- Autoplay.
- Audio descriptions.
- Video quality.
- Subtitles and captions.
- Audio tracks.
- Playback speed, shown as a slider or list.
- Sleep timer.
- Chapters.
- Sharing.

The context menu can include player controls, video information, keyboard
shortcuts, social links, a logo, and custom footer or attribution content.
Buttons and menu sections can be hidden or configured. Sharing options include
social networks and a copy-link action.

## Designed for touch and different screens

The layout responds to player size and supports configurable responsive
breakpoints. The project includes mobile-specific controls and behavior rather
than just scaling down the desktop layout:

- Touch-friendly controls and optional ripple and play/seek animations.
- Double-tap seeking and on-video overlay controls.
- Pinch-to-zoom for mobile fullscreen playback.
- Optional landscape orientation when entering fullscreen through the player.
- Configurable mobile time controls and scrubbing behavior.
- A custom context menu for touch, with optional long-press behavior and
  temporary playback-speed interaction.
- Fullscreen layout adjustments and seek previews on supported mobile devices.

## Branding, appearance, and localization

EMGplayer includes a custom skin and an SVG icon sprite. The icon map can be
changed, and the SVG source icons can be replaced or extended as part of the
build. The player can also be adapted to a site's identity:

- A logo over the video and a separate logo in the control bar.
- Logo image, link, size, position, opacity, and fullscreen sizing options.
- Configurable title bar with title, description, and author.
- Custom control ordering, icon mappings, labels, and interface behavior.
- Context-menu branding, company details, social links, and attribution.
- Translation resources in the `lang/` directory.

White-label use is included in the license for the buyer's own projects and
client work. Selling a finished project or service that includes EMGplayer is
allowed; selling EMGplayer itself as a separate product is not. If the client
receives source code with the finished project, that access is limited to that
project and does not transfer EMGplayer ownership or allow reuse in unrelated
projects. The full terms are supplied with the product.

## Extra tools and integrations

- **Frame capture:** save the current video frame as an image.
- **Download control:** provide a download button for the media source.
- **Sleep timer:** stop playback after a selected duration, with configurable
  fade and time-extension behavior.
- **Autoplay prompt:** show a prompt when muted playback is needed.
- **Error display:** customized messages, images, and retry action for common
  playback errors.
- **Poster time:** display time information over the poster where configured.
- **VAST advertising:** optional VAST video ads with preroll, midroll, postroll,
  ad pods, skip offsets, and advertiser details. The integration is disabled by
  default and does not execute VPAID JavaScript creatives.
- **Video.js IMA plugin:** included for integrating Google IMA advertising.
- **Keyboard shortcuts and time accessibility:** included plugins for keyboard
  interaction and accessible time navigation.

## Full feature catalog

This is the full inventory of player-facing features and plugins included in
EMGplayer. Some items are optional or depend on the browser, media
source, and configuration.

### Player layout and controls

| Feature | Included behavior |
| --- | --- |
| Responsive player | Fluid and fill layouts, configurable responsive breakpoints, and layout updates on resize, orientation change, and fullscreen changes. |
| Configurable control bar | Select and reorder built-in and custom controls, including playback, playlist navigation, time, live, chapters, tracks, settings, logos, capture, and download. |
| Time controls | Current time, remaining time, duration, and time divider; configure whether times appear by the progress bar, on desktop, or on mobile. |
| Seeking and skip controls | Smooth seeking, configurable forward/backward intervals, skip buttons in the control bar or over the video, and accumulated seek indicators. |
| Overlay controls | On-video previous, backward, play/pause, forward, and next controls; configurable desktop overlay and mobile double-tap seeking. |
| Core playback actions | Play, pause, replay, mute, volume, fullscreen, and Picture-in-Picture controls. |
| Live controls | Video.js live UI, live status, live labels, and a seek-to-live control for supported streams. |
| Button presentation | Configurable control text, tooltip decoration, SVG icons, mobile ripple effects, and play/seek animations. |
| Loading state | Custom SVG loading spinner. |

### Playback, tracks, and quality

| Feature | Included behavior |
| --- | --- |
| Playback sources | HTML5 playback and YouTube tech integration, including YouTube privacy-enhanced mode and inline playback options. |
| Streaming | Video.js HTTP Streaming (VHS) support for HLS and DASH where the source and browser support it. |
| Adaptive quality | Configurable adaptive-bitrate behavior, initial rendition selection, and smooth or fast quality switching. |
| Quality menus | Manual quality-level menu, an Auto selection, resolution labels, and configurable placement of Auto in the list. |
| Source selector | Switch between supplied source entries and retain the current playback position when changing sources where possible. |
| Playback speed | Configurable playback-rate choices; the settings menu can show a list or a slider with adjustment buttons and preset pills. |
| Captions and subtitles | Caption/subtitle track selection, track toggling, text-track settings, and configurable subtitle visibility while dialogs are open. |
| Audio tracks | Audio-track selection and audio-description selection in the control bar and settings menu. |
| Keyboard operation | Shortcuts for play/pause, seeking, volume, mute, subtitles, fullscreen, start/end, timeline percentage seeking, playlist previous/next, and Picture-in-Picture. Shortcuts can be enabled or disabled in the context menu. |
| Accessible time controls | Screen-reader labels for current time, duration, remaining time, and progress, including live-stream descriptions. |

### Playlist and video navigation

| Feature | Included behavior |
| --- | --- |
| Playlist layouts | Responsive horizontal or vertical playlist layouts, including mobile layout selection and aspect-ratio-aware cards. |
| Playlist cards | Thumbnail, title, description, author, video ID, current-playback progress, quality badge, duration, and live status where available. |
| Playlist visibility | Expand/collapse the playlist and adapt the player layout to the selected layout. |
| Item selection | Configure whether selecting a playlist entry starts playback immediately. |
| Previous/next | Navigate from the player controls, video overlay, or keyboard shortcuts. |
| Up Next | Show the upcoming video's title, image, description, and countdown, with options to watch now, cancel, or close the prompt. |
| Playlist autoplay | Configure the delay before advancing; the player also handles the final-item replay state. |
| Resume playback | Save and restore playback position per source in the current browser for supported media. Playlist cards can show a resume frame. |
| Skip Intro | Configure intro ranges on a playlist item or source, use a direct-playback fallback, and show the button only while the playhead is in the range. |
| YouTube entries | Identify YouTube items in the playlist with a YouTube badge. |

### Progress bar, chapters, and previews

| Feature | Included behavior |
| --- | --- |
| Chapter tracks | Read WebVTT chapter tracks, show chapter markers, navigate chapters, and display the current chapter. |
| Chapter display | Place the current-chapter label with the progress bar or in the control bar. |
| Chapter thumbnails | Show a chapter-associated thumbnail and generate chapter images with the included script. |
| Storyboard previews | Show frame previews while seeking using WebVTT and a thumbnail sprite; includes a mobile progress tooltip. |
| Automatic storyboard lookup | Optionally discover storyboard assets for supported local sources; explicit VTT and sprite paths are available for other sources. |
| Storyboard generation | Generate WebVTT and sprite images with the included script and FFmpeg/ffprobe. |
| Title bar | Show the selected video's title, description, and author; optionally hide it while the viewer interacts with the progress bar. |
| Poster duration | Display video duration or live status over the poster when available. |

### Menus, sharing, and video information

| Feature | Included behavior |
| --- | --- |
| Settings menu | Reorder sections for autoplay, audio descriptions, quality, subtitles, audio, speed, sleep timer, chapters, and sharing. |
| Speed settings | Use a rate list or slider, choose slider presets, and configure the order in which rates are displayed. |
| Quality settings | Choose a quality level or Auto; show the selected quality in the settings button. |
| Subtitle settings | Open text-track settings and configure playback behavior while subtitle settings or mobile settings are open. |
| Share menu | Share the current page through Facebook, Messenger, Instagram, WhatsApp, X/Twitter, Reddit, or LinkedIn, or copy the link. |
| Custom context menu | Open a branded menu with play/pause, mute, fullscreen, video information, shortcuts, and social links. Configure its header, footer, logo, links, and actions. |
| Video information | Show video, playback, network, and player details, including codecs, resolution, frame rate, viewport, dropped frames, duration, current time, buffering, ready state, volume, and player versions. |
| Connection diagnostics | Display available bandwidth, estimated download speed, buffer health, connection type, and live latency when those values can be determined. |
| Context-menu date and time | Configure date/time formatting and time zone for the video information view. |
| Hotkey reference | Show the available keyboard shortcuts and a control for turning shortcuts on or off. |

### Touch, mobile, and fullscreen

| Feature | Included behavior |
| --- | --- |
| Mobile seeking | Double-tap on the video to seek and display the seek direction and accumulated time. |
| Long press | Open the mobile context menu or use the optional press-and-hold fast-play interaction with a lock/unlock gesture. |
| Pinch zoom | Zoom and pan landscape fullscreen video on mobile; show the zoom state and restore the original view when leaving the supported mode. |
| Fullscreen gestures | Enter fullscreen with an upward swipe on supported mobile devices. |
| Orientation | Optionally request landscape orientation when entering fullscreen from the player controls; restore orientation on exit. |
| Touch scrubbing | Configure when mobile scrubbing seeks and whether desktop playback continues while scrubbing. |
| Fullscreen layout | Recalculate responsive layout and controls for mobile landscape and other fullscreen sizes. |

### Branding, errors, and integrations

| Feature | Included behavior |
| --- | --- |
| Video logo | Configure image, link, position, size, opacity, fullscreen dimensions, and visibility behavior. |
| Control-bar logo | Add a separately sized and linked logo to the control bar. |
| White-label styling | Customize Sass skin, CSS variables, SVG artwork, icon mappings, text, logos, and context-menu branding. |
| Localization | Translation resources for Arabic, Bengali, Chinese, Croatian, Dutch, English, French, German, Greek, Hebrew, Hindi, Indonesian, Italian, Japanese, Korean, Polish, Portuguese, Russian, Spanish, Turkish, and Vietnamese; the player can use browser language preferences. |
| Error display | Localized error-specific title, description, and image, with retry and next-video actions where available. |
| Screen capture | Capture the current frame and configure output name, image type, and quality. |
| Download | Add a download control and configure its label and filename. |
| Sleep timer | Select a timer duration, extend it, and configure the ending fade. |
| Muted-autoplay prompt | Show an optional prompt to start playback muted. |
| VAST ads | Optional VAST video ads with preroll, midroll, postroll, ad pods, skip offsets, progress indicators, and advertiser branding. Disabled by default; VPAID JavaScript creatives are not executed. |
| Plugin-based setup | Configure the player and plugins from source options; use the playlist or configure direct playback. |

## Bonus included

The ZIP also includes five funny raccoon images that can be used as custom
error images in the player.

## Screenshots
![EMGplayer screenshot 0](images/playlist.png)
![EMGplayer screenshot 1](images/image-1.png)
![EMGplayer screenshot 2](images/image-2.png)
![EMGplayer screenshot 3](images/image-3.png)
![EMGplayer screenshot 4](images/image-4.png)
![EMGplayer screenshot 5](images/image-5.png)
![EMGplayer screenshot 6](images/image-6.png)
![EMGplayer screenshot 7](images/image-7.png)
![EMGplayer screenshot 8](images/image-8.png)
![EMGplayer screenshot 9](images/image-9.png)
![EMGplayer screenshot 10](images/image-10.png)
![EMGplayer screenshot 11](images/image-11.png)
![EMGplayer screenshot 12](images/image-12.png)

## Buy

[![Buy on Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20on%20Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/s/68338e3f2d)
[![Buy on Gumroad](https://img.shields.io/badge/Gumroad-Buy%20on%20Gumroad-36A9AE?logo=gumroad&logoColor=white)](https://emiliosg11.gumroad.com/l/emgplayer)

## Links

- [License](LICENSE)