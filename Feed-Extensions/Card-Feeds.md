# RFC: Card Feeds - Photo and Video Feeds Shown as Cards

Nov 30, 2026 · @timjansen.id

Latest version on GitHub: [Card-Feeds.md](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Card-Feeds.md) · [Change history](https://github.com/bigwide-net/RFCs/commits/main/Feed-Extensions/Card-Feeds.md)

## Summary

This proposal lets RSS and JSON Feed readers show photo and video feeds the way Instagram and TikTok do: as cards with one or more photos, videos or audio clips and a short text, in a vertical full-screen stream or a list, and as a grid of thumbnails where many items must fit on the screen. It has two parts, which work independently:

1. **The card hint.** A feed says that it is meant to be shown as cards, or that it must not be. It is only a hint: readers may show feeds without it as cards, and the hint helps them with feeds that their own analysis would miss.
2. **Multimedia.** An item carries several photos, videos and audio clips, each in alternate versions: portrait and landscape, different resolutions, streams and files, and thumbnails. The reader picks the version that fits the screen best. Videos and audio can have captions.

Neither part needs much that is new. JSON Feed already treats attachments with the same `title` as alternates of the same thing; this RFC adds their size, alt text, captions and whether a video is silent. RSS uses [Media RSS](https://www.rssboard.org/media-rss) as it is. The only new RSS element is the hint.

```json
"_cards": { "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Card-Feeds.md", "layout": "cards" }
```

```xml
<cards:layout>cards</cards:layout>
```

Readers that don't know this RFC still show every photo, video and audio clip, because the item's body starts with them as [fallback HTML](#fallback-html) ([Fallback HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Feed-HTML.md#fallback-html)).

It has three audiences:

- **Publishers and feed generators**: mark card feeds with the hint, list each item's media with their sizes, and add the fallback HTML.
- **Reader authors**: show all media of an item and pick the best alternate ([Multimedia](#multimedia)), and, if you like, offer the card views described in [Showing card feeds](#showing-card-feeds).
- **Converters**: map JSON Feed attachments and Media RSS onto each other, as in [Mapping JSON Feed and RSS](#mapping-json-feed-and-rss).

**Why now.** Photos and short videos are how most people publish today, and all of it happens on platforms. Feeds could carry it, and some do: PeerTube and Mastodon publish RSS with Media RSS, Pixelfed publishes Atom feeds with it. But readers show these feeds like blogs, with one image at the top and the rest lost or buried in the text, and videos as links. Publishers therefore don't bother, and readers have no reason to do better. What is missing is small: a way to say "show me as cards", a common way to carry several photos and videos in the sizes a phone needs, and a fallback so that publishers can adopt it without losing today's readers.

## Principles

1. **Use what exists.** JSON Feed attachments, their alternate rule, Media RSS, HLS, Feed HTML's `<picture>`, `<video>` and `<audio>`, Comment HTML's formatting features, fallback HTML. This RFC adds only sizes, alt text, captions, silent videos and the hint.
2. **A hint, not a format.** Card feeds are ordinary feeds. Any reader can show them, and the reader and its user decide how.
3. **The publisher offers, the reader picks.** The publisher lists the versions it has; the reader chooses the one that fits the screen, the network and the formats it can play.
4. **Nothing is lost.** Readers without support still get every medium, from the fallback HTML.

## The card hint

### JSON Feed

On the feed (not on items):

```json
"_cards": {
  "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Card-Feeds.md",
  "layout": "cards",
  "orientation": "portrait"
}
```

- `layout` is `"cards"` for a feed that is meant to be shown as cards, or `"list"` for a feed that must not be: readers show it as a regular feed, even if it looks like a card feed. Readers ignore other values, and `_cards` without `layout`.
- `orientation` is optional: `"portrait"` or `"landscape"`, the orientation that the feed's media are made for, see [What the hint means](#what-the-hint-means). Readers ignore it without `layout: "cards"`, and ignore other values.
- `about` should be this document's URL. **This is not its final location**: the URL will change once the spec has a permanent home. Readers must therefore **ignore the value of `about`**: they recognize the extension by the name `_cards` alone.
- For a feed with [archives](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Archives.md), readers take the hint from the feed file, like the feed's other settings.

### RSS

In the `<channel>`, with the namespace `https://bigwide.net/ns/cards`, usually with the prefix `cards:`:

```xml
<rss version="2.0" xmlns:cards="https://bigwide.net/ns/cards" xmlns:media="http://search.yahoo.com/mrss/">
<channel>
  …
  <cards:layout>cards</cards:layout>
  <cards:orientation>portrait</cards:orientation>
</channel>
</rss>
```

The values are the same as in JSON Feed. Readers match the namespace by URI, not by prefix, and ignore other values.

### In host-meta.json

A site that lists its feeds in its `host-meta.json` ([Site Profiles](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Site-Profiles.md#feeds)) repeats the hint there, as the link properties `https://bigwide.net/ns/layout` and `https://bigwide.net/ns/orientation`, with the same values:

```json
{ "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json", "href": "https://sam.example/feed/clips.json",
  "titles": { "default": "Clips" },
  "properties": { "https://bigwide.net/ns/layout": "cards", "https://bigwide.net/ns/orientation": "portrait" } }
```

This lets a reader show a profile's card feeds as cards, e.g. as a grid of the right shape, before it has loaded them. Once it has the feed, the feed's own hint counts. Readers without card views ignore the properties, as they ignore `_cards`, and show the feed as a regular feed.

### What the hint means

- **`cards` is a hint.** A reader may still show the feed as a regular feed, e.g. if it has no card views. Readers may also analyze feeds without the hint and show them as cards; the hint is for the feeds such an analysis would miss or get wrong.
- **`list` is a decision.** The publisher doesn't want the feed shown as cards. Readers show it as a regular feed. Its items still use [Multimedia](#multimedia), e.g. as galleries.
- **Mixed feeds are regular feeds.** A feed without the hint that mixes items with media and articles, such as a blog with an occasional photo series, is shown as a regular feed, without the card views. Readers that analyze feeds choose cards only when nearly all items look like cards.
- **Orientation.** `portrait` says that the feed's media are mostly made for a phone held upright (9:16 videos, 4:5 or 3:4 photos), `landscape` that they are mostly made for a wide screen (16:9 videos, 3:2 or 4:3 photos). Readers use it to lay out the feed before they know its media: the shape of the grid cells and of the media area in the list, and on a wide screen, whether full-screen cards are a centered column (`portrait`) or fill the width (`landscape`). It is only a default. Each medium is still chosen and fitted as in [Choosing an alternate](#choosing-an-alternate), and items may have media of the other orientation. Without `orientation`, readers decide by themselves, e.g. from the first items.
- **No preferred mode.** The hint doesn't say whether to show the feed full-screen or as a list ([Showing card feeds](#showing-card-feeds)). That is up to the reader and its user.
- **The user decides.** For feeds with `cards` or without the hint, readers should let the user switch between the card views and the regular view.

## Multimedia

An item's **media** are its photos, videos and audio clips, in order. Each **medium** has one or more **alternates**: versions of the same photo, video or clip in other aspect ratios, resolutions or formats.

- A medium with at least one video alternate is a **video**. Its images are its **thumbnails**, also in several resolutions, and its poster before it plays. Its audio alternates are **sound-only** versions, for readers that can't play any of its videos.
- A medium with audio alternates and no video is an **audio clip**. Its images are its cover.
- Any other medium is a **photo**.

**Streams.** Alternates may be HLS (`application/vnd.apple.mpegurl`, also written `application/x-mpegURL`) or DASH (`application/dash+xml`) playlists. HLS is the recommended form for videos: it adapts the resolution to the screen and the network by itself. A playlist is a video unless it is marked as audio. Live streams are not part of this RFC: a playlist is a finished recording, and readers may skip live playlists.

### JSON Feed

Media are the item's `attachments` with an `image/*`, `video/*` or `audio/*` `mime_type`, or a stream's:

- **Alternates share a title.** JSON Feed says that attachments with exactly the same `title` "are considered as alternate representations of the same thing". All media attachments with the same title form one medium. Each attachment without a title is a medium of its own.
- **Order.** The media are in the order of their first attachment. Within a medium, the first attachment is the default, for readers that don't choose.
- **Titles are keys.** The title only groups alternates. Readers don't show it. Any string that is the same within a medium and different between media works, e.g. `"1"`, `"2"` or `"dolphins"`.
- **Other attachments**, such as PDFs, are not media. Readers show them as they otherwise would.

Each attachment can carry `_media`, a JSON Feed extension object:

| Field | Type | Meaning |
| --- | --- | --- |
| `width` | integer | The width in pixels. For a stream, its largest resolution. |
| `height` | integer | The height in pixels. For a stream, its largest resolution. |
| `description` | string | The alt text: a plain-text description for people who can't see the photo or video, typically a sentence. |
| `medium` | string | `"image"`, `"video"` or `"audio"`. Needed only where the `mime_type` doesn't tell, such as an audio-only HLS playlist (`"audio"`). |
| `silent` | boolean | `true` for a video without sound. |
| `captions` | array | Captions and subtitles for a video or audio clip: `{ "url", "language", "label" }`. See [Captions](#captions). |
| `about` | string | Optional, as in `_cards`, and ignored by readers. |

- **Width and height** should be given for every image and video. Without them, a reader can't choose between alternates before loading them, and can't reserve space, so the layout jumps. Readers ignore values that are not positive integers, or above 16384.
- **Per medium.** Readers use the first `description`, and the first `captions`, in a medium for the whole medium. Publishers may write them on each alternate or only on the first.

```json
"attachments": [
  { "url": "https://example.com/m/42/dolphins-portrait.m3u8", "mime_type": "application/vnd.apple.mpegurl", "title": "dolphins", "duration_in_seconds": 14,
    "_media": { "width": 1080, "height": 1920, "description": "Dolphins jumping next to the boat",
      "captions": [{ "url": "https://example.com/m/42/dolphins.en.vtt", "language": "en", "label": "English" }] } },
  { "url": "https://example.com/m/42/dolphins-landscape.m3u8", "mime_type": "application/vnd.apple.mpegurl", "title": "dolphins", "duration_in_seconds": 14,
    "_media": { "width": 1920, "height": 1080 } },
  { "url": "https://example.com/m/42/dolphins.m4a", "mime_type": "audio/mp4", "title": "dolphins", "duration_in_seconds": 14 },
  { "url": "https://example.com/m/42/dolphins-1080x1920.jpg", "mime_type": "image/jpeg", "title": "dolphins", "_media": { "width": 1080, "height": 1920 } },
  { "url": "https://example.com/m/42/dolphins-360x640.jpg", "mime_type": "image/jpeg", "title": "dolphins", "_media": { "width": 360, "height": 640 } },
  { "url": "https://example.com/m/42/dolphins-1920x1080.jpg", "mime_type": "image/jpeg", "title": "dolphins", "_media": { "width": 1920, "height": 1080 } },
  { "url": "https://example.com/m/42/harbor-1080x1350.jpg", "mime_type": "image/jpeg", "title": "harbor",
    "_media": { "width": 1080, "height": 1350, "description": "The harbor at dusk, boats returning" } },
  { "url": "https://example.com/m/42/harbor-2048x1365.jpg", "mime_type": "image/jpeg", "title": "harbor", "_media": { "width": 2048, "height": 1365 } }
]
```

Two media: a video as HLS in portrait and landscape, with a sound-only version, captions and thumbnails in three sizes; and a photo in portrait and landscape.

**The item's `image`.** JSON Feed's item `image`, "the main, featured image for the item", is the item's thumbnail in the [grid](#grid). Publishers should set it to a thumbnail of the first medium, and keep it even though it is one of the attachments: readers that don't support multimedia show it. A reader that supports multimedia doesn't show `image` as a photo of its own when its URL is one of the item's attachments. Without `image`, readers use the first medium's thumbnail.

### RSS

Media are [Media RSS](https://www.rssboard.org/media-rss) elements, in document order:

- **A `<media:group>`** is one medium, and its `<media:content>` elements are its alternates. Media RSS defines a group as "effectively the same content, yet different representations", which is exactly what an alternate is. The `<media:content>` with `isDefault="true"` is the default, else the first.
- **A `<media:content>`** directly in the item is a medium with one alternate.
- **Images, videos and audio.** `medium="image"`, `"video"` or `"audio"`, or, without `medium`, the `type`. Where the two disagree (some feeds mark every attachment as `image`), the `type` decides, except for streams, where `medium` says whether a playlist is video or audio. Other media are not media in this RFC's sense.
- **Width and height** are the `width` and `height` attributes, which publishers should give for every image and video.
- **Silent videos** have `channels="0"`: Media RSS's number of audio channels.
- **Thumbnails** are the `<media:thumbnail>` elements of a group or a `<media:content>`, with their `width` and `height`. A group may have several, in different resolutions. An image `<media:content>` in a group with a video or audio is a thumbnail too, as in JSON Feed. Readers should prefer thumbnails without `time` (keyframes inside the video).
- **Captions** are `<media:subTitle type="text/vtt" lang="en" href="…"/>` in the group or the `<media:content>`.
- **The item's thumbnail**, for the grid, is a `<media:thumbnail>` directly in the item; without one, the first medium's thumbnail.
- **Alt text** is the `<media:description>` of the `<media:content>`, else of its group (with `type="html"`, readers strip the tags). Many feeds, YouTube's for example, put the post's text into the group's `<media:description>` and leave the item's `<description>` empty. A reader therefore uses `<media:description>` as alt text only if the item has its own text in `<description>` or `<content:encoded>`; otherwise it is the post's text.
- **Without Media RSS**, an image, video or audio `<enclosure>` is the item's only medium.
- **Atom** feeds can carry the same Media RSS elements in their entries, as Pixelfed's do. Readers treat them the same way.

```xml
<item>
  <guid>https://example.com/posts/42</guid>
  <link>https://example.com/posts/42</link>
  <pubDate>Mon, 30 Nov 2026 08:00:00 GMT</pubDate>
  <media:group>
    <media:content url="https://example.com/m/42/dolphins-portrait.m3u8" type="application/vnd.apple.mpegurl" medium="video" width="1080" height="1920" duration="14" isDefault="true"/>
    <media:content url="https://example.com/m/42/dolphins-landscape.m3u8" type="application/vnd.apple.mpegurl" medium="video" width="1920" height="1080" duration="14"/>
    <media:content url="https://example.com/m/42/dolphins.m4a" type="audio/mp4" medium="audio" duration="14"/>
    <media:thumbnail url="https://example.com/m/42/dolphins-1080x1920.jpg" width="1080" height="1920"/>
    <media:thumbnail url="https://example.com/m/42/dolphins-360x640.jpg" width="360" height="640"/>
    <media:thumbnail url="https://example.com/m/42/dolphins-1920x1080.jpg" width="1920" height="1080"/>
    <media:subTitle type="text/vtt" lang="en" href="https://example.com/m/42/dolphins.en.vtt"/>
    <media:description>Dolphins jumping next to the boat</media:description>
  </media:group>
  <media:group>
    <media:content url="https://example.com/m/42/harbor-1080x1350.jpg" type="image/jpeg" medium="image" width="1080" height="1350"/>
    <media:content url="https://example.com/m/42/harbor-2048x1365.jpg" type="image/jpeg" medium="image" width="2048" height="1365"/>
    <media:description>The harbor at dusk, boats returning</media:description>
  </media:group>
  <content:encoded><![CDATA[ … see Fallback HTML … ]]></content:encoded>
</item>
```

### Captions

Captions are [WebVTT](https://www.w3.org/TR/webvtt1/) files, for videos and audio clips:

| Field | Type | Meaning |
| --- | --- | --- |
| `url` | string | **Required.** The URL of the WebVTT file. |
| `language` | string | The language, as a [BCP 47](https://www.rfc-editor.org/info/bcp47) tag such as `en` or `pt-BR`. |
| `label` | string | The name of the track in the reader's menu, e.g. "English" or "English (SDH)". |

Readers offer the tracks in a menu, preferring the user's language, and should show captions while the sound is off. Browser-based readers need the files with CORS headers (`Access-Control-Allow-Origin`), because a `<track>` from another origin is loaded with CORS.

### Restrictions

Media RSS has elements that restrict who may see a medium. Readers are **not expected to support them**. Media RSS itself calls `<media:restriction>` "purely informational", and a feed is a public file that anyone can read. A reader that doesn't evaluate them treats the medium as unavailable, so that a publisher who relies on them never has their media shown where they didn't want it:

| Element, at any level (content, group, item, channel) | What a reader does with the medium |
| --- | --- |
| `<media:restriction>`, in any form | Shows an error in its place, e.g. "This video isn't available here." |
| `<media:price>` | Shows an error in its place, e.g. "This photo isn't free." |
| `<media:status state="blocked">` or `state="deleted"` | Leaves it out. |
| `<media:rating>` | Ignores it, and shows the medium. |

An error takes the medium's place in the item, also in the position dots ([Several media](#several-media)). An item whose media are all left out is shown as a [text card](#text-only-items). JSON Feed has no restrictions.

### Choosing an alternate

A reader picks the alternate that fits the **box** it shows the medium in: the screen in full-screen mode, the card's media area in a list, a cell in the grid. For each medium:

1. **Playable.** For a video, only the videos the reader can play. If it can play none, it plays the sound-only version with the thumbnail, and shows a message that the video can't be played here. Without a sound-only version, it shows the thumbnail and the message.
2. **Aspect ratio.** The alternates whose aspect ratio (width / height) is closest to the box's.
3. **Streams first.** Among those, a stream, which adapts its resolution by itself.
4. **Resolution.** Among files, the smallest that is at least as large as the box in device pixels (the box's size × `devicePixelRatio`); if none is, the largest. Readers may choose a smaller one on slow or metered connections.
5. **Ties** go to the default.

Alternates without width and height can't be compared: a reader uses the default, unless it knows the sizes from somewhere else. A reader may choose again when the box changes, e.g. when a phone is rotated.

The same rules pick the **thumbnail**, for the grid, a video's poster and an audio clip's cover.

**Fitting.** If the chosen alternate's aspect ratio differs from the box's, readers should fill the box (crop, as CSS `object-fit: cover`) when the difference is small, and otherwise show the whole medium (`contain`) on a dark or blurred background. Readers should never crop more than about a fifth of a photo or video.

**HLS and DASH.** Readers should play HLS: Safari plays it natively, other browsers with Media Source Extensions and a library such as hls.js, and native apps with the platform's player. DASH is optional.

## Fallback HTML

A reader that doesn't support multimedia shows at most one photo, and often no video. Publishers therefore start the item's body with all of its media as [fallback HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Feed-HTML.md#fallback-html), with the extension name **`multimedia`**:

```html
<div class="without-extension-multimedia">
  <video controls width="1080" height="1920" poster="https://example.com/m/42/dolphins-1080x1920.jpg">
    <source src="https://example.com/m/42/dolphins-portrait.m3u8" type="application/vnd.apple.mpegurl" media="(orientation: portrait)">
    <source src="https://example.com/m/42/dolphins-landscape.m3u8" type="application/vnd.apple.mpegurl">
    <source src="https://example.com/m/42/dolphins.m4a" type="audio/mp4">
    <track kind="captions" src="https://example.com/m/42/dolphins.en.vtt" srclang="en" label="English">
  </video>
  <picture>
    <source media="(orientation: portrait)" srcset="https://example.com/m/42/harbor-1080x1350.jpg 1080w">
    <img src="https://example.com/m/42/harbor-2048x1365.jpg" alt="The harbor at dusk, boats returning" width="2048" height="1365">
  </picture>
</div>
<p>Out with the dolphins this morning, back with the boats tonight.</p>
```

- **All media, before the text.** The fallback lists every medium, the first too, one after the other, in the item's order. It comes before the text, because media come first on a card. That is the exception that Fallback HTML allows: it puts images after the text unless the extension's spec says otherwise. Readers that show the item's `image` or enclosure above the body may show the first photo twice. The better readers already hide an enclosure that the body contains.
- **The text is not part of the fallback.** Only the media are in the `div`; the text follows it.
- **Alternates in HTML.** Each medium is one `<img>`, `<picture>`, `<video>` or `<audio>`, within [Feed HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Feed-HTML.md). Resolutions go into `srcset`, orientations into `<source media="(orientation: portrait)">`, a video's thumbnail into `poster`, captions into `<track>`, and alt text into `alt`.
- **Sources in order.** Browsers take the first `<source>` that they can play and whose `media` matches. So HLS comes first, then MP4 files if there are any, then the sound-only version, which a browser that plays neither plays in the `<video>` element, with the poster. A portrait version with `media` comes before the landscape version without it.
- **Both bodies.** An RSS item with both `<description>` and `<content:encoded>` gets the fallback in both (Fallback HTML). Plain text, `content_text`, has none.
- **Restricted media.** Publishers who use the elements in [Restrictions](#restrictions) should leave those media out of the fallback, since readers without support can't respect them either.

A reader **supports `multimedia`** in a view when it shows, in that view, every medium of the item, each from its alternates as described in [Choosing an alternate](#choosing-an-alternate). That is not limited to card views: a regular view with a swipeable gallery supports it too. A reader that shows only some media, such as the first photo in a thumbnail, keeps the fallback in that view (Fallback HTML "Per view").

## Showing card feeds

This section describes how readers should show card feeds. It is a recommendation, not a requirement: readers differ, and so do their users.

There are two ways to view a card feed, and the user chooses between them:

| Mode | What it shows |
| --- | --- |
| **Full-screen** | One card at a time, filling the screen. Scrolling or swiping vertically moves to the next or previous card. |
| **List** | The cards one below the other, like posts in a regular reader. |

The [grid](#grid) is not a third way to view a feed, but an overview for places where many items must fit on the screen, such as search results or a profile.

### A card

Each item is a card: its media, its text, and the item's author.

- **Media first.** The card shows the item's media, then the text.
- **The title** is usually missing in card feeds. If an item has one, the card shows it before the text.
- **The text** is the item's body (`content_html` or `content_text`; `<content:encoded>` or `<description>`), with the fallback HTML removed and reduced to what a caption needs: [Comment HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Comment-HTML.md) with the features `allowStyle`, `allowLinks`, `allowCode` and `allowQuote`. That is `p`, `br`, `strong`, `em`, `s`, `a`, `code`, `pre`, `q` and `blockquote`, with Comment HTML's rules for links. Every other element is reduced to its text: list items and headings keep their words; images, media, embeds and tables are left out. Readers may offer to open the full item in their regular view, or at its `url`.
- **The author** is the item's author with name and avatar (JSON Feed `authors`, else the feed's `authors`; RSS `<dc:creator>` or `<author>`), else the feed's title and icon. A reader that knows the author's account, e.g. from [JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md) `accounts` or the source namespace, may show the handle as the account name.
- **Actions** ([Feed Actions](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Feed-Actions.md)) and comments ([JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md) `comments`, [Feed Submissions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md)) work as for any other item. Where they go depends on the mode.

### Several media

- **Swiping.** With more than one medium, the user moves between them by swiping horizontally, or with arrow buttons and keys on larger screens.
- **Dots.** A row of dots, one per medium, shows which one the user is looking at. Readers may switch to a counter ("3 / 12") for many media.
- **Limit.** Publishers should give at most 20 media per item. Readers should show at least 20.

### Audio clips

An audio clip gets a simple player on the card:

- **The cover**, the clip's thumbnail, fills the card; without one, a plain background.
- **A play button** in the middle, with buttons to jump back and forward, e.g. by 15 seconds, to its left and right.
- **A time bar** at the bottom, with the position and the duration.
- **Captions**, if the clip has them, below the play button.

### Playback

- **Videos and audio play automatically**, one after the other, in the card the user is looking at: the visible card in full-screen mode, the card that is mostly in view in a list, never more than one at a time.
- **Photos.** Photos don't advance by themselves, also between videos: the user moves on by swiping. When a video or audio clip ends, the next medium follows.
- **Loop.** After the last medium, the card starts again with the first. It doesn't move on to the next item by itself.
- **Sound.** Browsers allow autoplay only without sound, so videos start muted, with a button to switch the sound on, and captions shown while it is off. Readers should remember that choice for the session. Audio clips start automatically only once the sound is on; until then they wait with their play button. Silent videos have no sound button.
- **Pausing.** A tap, or holding a finger on the card, pauses. Readers pause when the card leaves the screen or the app is in the background.
- **Saving data and motion.** With reduced motion (`prefers-reduced-motion`) or data saving on, readers don't autoplay: they show the poster and play on tap.
- **Preloading.** Readers may preload the first medium of the next card, at the resolution they would choose for it.

### Text-only items

An item without media is a **text card**:

- **Centered.** The text is centered on the card, horizontally and vertically.
- **Size follows length.** A short sentence is set large, a long text at the normal size, with sizes in between for the lengths in between, e.g. from about twice the body size for up to 50 characters down to the body size for 300 characters and more.
- **Scrolling.** A text that doesn't fit on the card scrolls vertically, inside the card.

### Full-screen

Like TikTok: one card fills the screen, and the user scrolls vertically from card to card, one at a time.

- **The medium** fills the screen, chosen and fitted as described in [Choosing an alternate](#choosing-an-alternate). On a screen wider than tall, a feed whose `orientation` is `portrait` is shown as a column in the middle, about as wide as a phone screen would be at that height.
- **At the bottom**, over the medium: the author's avatar, if there is one, and the account name; below, the first one or two lines of the title and text. A tap expands the text, which then scrolls.
- **On the right**, a vertical row of buttons: the comment count, if the item has comments, and a "more" button that opens a sheet with the item's actions.

### List

Like posts in a regular reader: the cards one below the other, each with its header (author and date), its media, the title if there is one, and the text. Actions are shown below the card, as for regular posts. Readers should limit the height of the media area, e.g. to an aspect ratio of 4:5, and show taller media fitted into it.

### Grid

The grid shows many items at once, as thumbnails: for search results, a profile, or wherever the user picks an item rather than reads them. It is not for viewing the content itself.

- **Layout.** Three thumbnails per row on phones, more on wider screens, by the space available.
- **Thumbnails** are the items' thumbnails ([JSON Feed](#json-feed-1), [RSS](#rss-1)), chosen for the cell as in [Choosing an alternate](#choosing-an-alternate) and cropped to fill it. All cells have the same aspect ratio, which is up to the reader; we recommend **3:4** (portrait), and **4:3** for a feed whose `orientation` is `landscape`.
- **Icons** in a corner tell videos, audio clips and items with several media apart.
- **Text cards** show the beginning of their text, small.
- **A tap** opens the item in full-screen mode, from where the user can scroll on.

## Mapping JSON Feed and RSS

| JSON Feed | RSS |
| --- | --- |
| feed `_cards.layout` | `<cards:layout>` in `<channel>` |
| feed `_cards.orientation` | `<cards:orientation>` in `<channel>` |
| media attachments with the same `title` | one `<media:group>`; a single attachment may also be a `<media:content>` directly in the item |
| the first attachment of a medium | `isDefault="true"`, or the first `<media:content>` |
| an image attachment in a medium with a video or audio | `<media:thumbnail>` in the group |
| an audio attachment in a medium with a video | an audio `<media:content>` in the group |
| `mime_type` | `type` |
| `_media.medium` | `medium` |
| `_media.width`, `_media.height` | `width`, `height` |
| `_media.description` | `<media:description>` |
| `_media.silent: true` | `channels="0"` |
| `_media.captions` | `<media:subTitle type="text/vtt">`, with `lang` for `language`; `label` has no RSS counterpart |
| `duration_in_seconds` | `duration` |
| `size_in_bytes` | `fileSize` |
| item `image` | `<media:thumbnail>` directly in the item |

A converter from RSS to JSON Feed needs a title for each group: the group's `<media:title>` if it is unique within the item, else a generated one such as `"1"`, `"2"`. It moves the default alternate to the front. Converters keep the fallback HTML as it is.

## Notes for publishers and readers

**Publishers**

- Give every image and video its width and height, and every medium a description.
- Offer what phones need: a portrait version (9:16 for videos, 4:5 or 3:4 for photos) and a landscape version, and a thumbnail for every video, in a large and a small resolution. The reader picks.
- Publish videos as HLS, the default alternate, and add a sound-only version (AAC in MP4, or MP3), so that readers that can't play HLS play at least the sound. MP4 files (H.264 and AAC) may be added as further alternates. For photos, use JPEG, PNG or WebP, and add AVIF as an alternate if you like.
- Videos start muted: give them captions, and mark videos without sound as silent.
- Keep the text short; it is a caption, not an article. The card shows the first lines, with simple formatting only.
- Add `cards` only to feeds that are meant to be cards, and `list` to feeds that must never be shown as cards. Add the fallback HTML to every item with media, in every feed: a gallery reader benefits even without cards.
- HLS playlists, their segments and captions are fetched by browsers with CORS: serve them with `Access-Control-Allow-Origin: *`. Photos and plain video files need no CORS headers.
- Card feeds don't share or quote posts yet ([Sharing and Linking](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Sharing-and-Linking.md)): a share is text with a card of the shared post, which has no place among photos and videos. Apps write shares and quotes, and replies that start with a share card, only in text feeds. Posts of card feeds can still be shared, in text feeds.

**Readers**

- Treat feeds as untrusted. Media URLs follow the URL rules of [Feed HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Feed-HTML.md#urls): `http` and `https` only, no private networks. The URLs inside an HLS or DASH playlist are subject to the same rules.
- Remove the `multimedia` fallback in every view that supports it, before deriving anything from the body (Fallback HTML).
- Give the media their alt text and captions, offer a pause, and let the user turn autoplay off.

## Full example

```json
{
  "version": "https://jsonfeed.org/version/1.1",
  "title": "Sea Days",
  "home_page_url": "https://example.com/",
  "feed_url": "https://example.com/feed.json",
  "icon": "https://example.com/avatar-512.jpg",
  "authors": [{ "name": "Sam", "avatar": "https://example.com/avatar-128.jpg" }],
  "_cards": { "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Card-Feeds.md", "layout": "cards", "orientation": "portrait" },
  "items": [
    {
      "id": "https://example.com/posts/42",
      "url": "https://example.com/posts/42",
      "date_published": "2026-11-30T08:00:00Z",
      "image": "https://example.com/m/42/dolphins-360x640.jpg",
      "content_html": "<div class=\"without-extension-multimedia\"><video controls width=\"1080\" height=\"1920\" poster=\"https://example.com/m/42/dolphins-1080x1920.jpg\"><source src=\"https://example.com/m/42/dolphins-portrait.m3u8\" type=\"application/vnd.apple.mpegurl\" media=\"(orientation: portrait)\"><source src=\"https://example.com/m/42/dolphins-landscape.m3u8\" type=\"application/vnd.apple.mpegurl\"><source src=\"https://example.com/m/42/dolphins.m4a\" type=\"audio/mp4\"><track kind=\"captions\" src=\"https://example.com/m/42/dolphins.en.vtt\" srclang=\"en\" label=\"English\"></video><picture><source media=\"(orientation: portrait)\" srcset=\"https://example.com/m/42/harbor-1080x1350.jpg 1080w\"><img src=\"https://example.com/m/42/harbor-2048x1365.jpg\" alt=\"The harbor at dusk, boats returning\" width=\"2048\" height=\"1365\"></picture></div><p>Out with the dolphins this morning, back with the boats tonight.</p>",
      "attachments": [
        { "url": "https://example.com/m/42/dolphins-portrait.m3u8", "mime_type": "application/vnd.apple.mpegurl", "title": "dolphins", "duration_in_seconds": 14,
          "_media": { "width": 1080, "height": 1920, "description": "Dolphins jumping next to the boat",
            "captions": [{ "url": "https://example.com/m/42/dolphins.en.vtt", "language": "en", "label": "English" }] } },
        { "url": "https://example.com/m/42/dolphins-landscape.m3u8", "mime_type": "application/vnd.apple.mpegurl", "title": "dolphins", "duration_in_seconds": 14,
          "_media": { "width": 1920, "height": 1080 } },
        { "url": "https://example.com/m/42/dolphins.m4a", "mime_type": "audio/mp4", "title": "dolphins", "duration_in_seconds": 14 },
        { "url": "https://example.com/m/42/dolphins-1080x1920.jpg", "mime_type": "image/jpeg", "title": "dolphins", "_media": { "width": 1080, "height": 1920 } },
        { "url": "https://example.com/m/42/dolphins-360x640.jpg", "mime_type": "image/jpeg", "title": "dolphins", "_media": { "width": 360, "height": 640 } },
        { "url": "https://example.com/m/42/dolphins-1920x1080.jpg", "mime_type": "image/jpeg", "title": "dolphins", "_media": { "width": 1920, "height": 1080 } },
        { "url": "https://example.com/m/42/harbor-1080x1350.jpg", "mime_type": "image/jpeg", "title": "harbor",
          "_media": { "width": 1080, "height": 1350, "description": "The harbor at dusk, boats returning" } },
        { "url": "https://example.com/m/42/harbor-2048x1365.jpg", "mime_type": "image/jpeg", "title": "harbor", "_media": { "width": 2048, "height": 1365 } }
      ]
    },
    {
      "id": "https://example.com/posts/41",
      "url": "https://example.com/posts/41",
      "date_published": "2026-11-29T18:00:00Z",
      "content_html": "<div class=\"without-extension-multimedia\"><audio controls src=\"https://example.com/m/41/waves.mp3\"></audio></div><p>No photos today. The sea was too rough to hold a camera, so here is what it sounded like.</p>",
      "attachments": [
        { "url": "https://example.com/m/41/waves.mp3", "mime_type": "audio/mpeg", "title": "waves", "duration_in_seconds": 48 }
      ]
    },
    {
      "id": "https://example.com/posts/40",
      "url": "https://example.com/posts/40",
      "date_published": "2026-11-28T07:00:00Z",
      "content_html": "<p>Storm warning. Staying ashore today.</p>"
    }
  ]
}
```

What readers show:

| Reader | Shows |
| --- | --- |
| Knows neither this RFC nor fallback HTML | Post 42: the video and the photo from the body, then the text; possibly the `image` above it. Post 41: an audio player, then the text. Post 40: the text. |
| Supports `multimedia`, in a regular view | Post 42: a swipeable gallery of the video and the photo, with two dots, the alternates chosen for the column; the fallback and the `image` are not shown. |
| Supports card feeds, full-screen, on a phone held upright | Post 42: the portrait video, muted and playing with English captions, then the portrait photo, which stays until the user swipes; Sam's avatar and name, and the first line of the text at the bottom. Swiping up shows post 41 as an audio player over a plain background, waiting for a tap while the sound is off, and then post 40 as a text card, its sentence set large in the middle of the screen. |
| Supports card feeds, as a grid in a profile | Post 42: the small portrait thumbnail, cropped to 3:4, with a video icon. Post 41: an audio icon on a plain background. Post 40: its text, small. |

## Conformance

A **publisher** conforms if:

- the hint, if given, is on the feed, as `_cards.layout` or `<cards:layout>`, and so is the orientation, as `_cards.orientation` or `<cards:orientation>`, only with `cards`;
- a `host-meta.json` that lists the feed repeats the same values, if any, as described in [In host-meta.json](#in-host-metajson);
- alternates of one medium share a title (JSON Feed) or a `<media:group>` (RSS), and nothing else does;
- it gives width and height for its images and videos;
- every item with media starts its body with the `multimedia` fallback, listing all media.

A **reader supports `multimedia`** in a view if it shows every medium of an item there (photos, videos and audio clips), picks alternates as in [Choosing an alternate](#choosing-an-alternate), treats the media in [Restrictions](#restrictions) as described, and removes the fallback in that view. It should play HLS. A reader that shows card views shows feeds with `layout: "list"` as regular feeds. Everything else about showing card feeds is optional.

## Open questions

- Sharing in card feeds: how a card feed could share or quote a post (Sharing and Linking), e.g. as a card of the shared post's media. Until this is settled, apps share only in text feeds (see Notes for publishers and readers).

## License

This RFC is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
