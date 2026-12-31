# RFC: Feed HTML - An HTML Subset for Feed Content

Oct 31, 2026 · @timjansen.id

Latest version on GitHub: [Feed-HTML.md](https://github.com/bigwide-net/RFCs/blob/main/HTML/Feed-HTML.md) · [Change history](https://github.com/bigwide-net/RFCs/commits/main/HTML/Feed-HTML.md)

## Summary

This proposal defines **Feed HTML**: the subset of HTML that a post body in RSS (`<description>`, `<content:encoded>`), Atom (`<content type="html">`) or JSON Feed (`content_html`) can use and expect to look the same in every reader that supports Feed HTML. It lists the allowed elements, attributes and CSS properties, the URL rules, and how to embed third-party content such as YouTube videos or TikToks.

It also defines [**Fallback HTML**](#fallback-html): HTML in a post that only readers without support for a particular feed extension show, so that feeds can adopt new extensions without losing older readers.

It has two audiences:

- **Blog authors and feed generators**: write within the subset, and the post renders as intended in every reader that supports Feed HTML. Anything outside it may be dropped.
- **Reader authors**: support at least the subset, so that authors can rely on it. A reader may show more, but should not show less.

**Why now.** Every reader sanitizes feed HTML, because feed content is untrusted and has to sit inside the reader's own page. But every reader does it differently and none documents it, so authors find out what works by testing in each reader, or not at all. The result is posts that lose their videos, tables or images in some readers, and readers that each rediscover the same rules. The subset here is what the Downread reader implements today, minus everything that only exists to repair broken feeds.

**Out of scope.** Readers also need workarounds for feeds that are broken: lazy-loading images without a `src`, embeds that depend on stripped scripts, CMS-specific markup. Those are not part of this subset. A feed that follows this document needs none of them.

## Principles

1. **The reader owns the page.** Content is shown in a column whose width, font, colors and theme (light or dark) the reader decides. Content styles text; it does not lay out the page.
2. **No active content.** No scripts, no event handlers, no forms. The reader may load a small set of known vendor scripts for embeds (see [Embeds](#embeds)), but never a script from the feed.
3. **No requests the user didn't agree to.** Images and media load normally. Third-party embeds may be held back until the user agrees to them, and CSS never loads anything.
4. **Degrade to text.** Whatever a reader drops, the text inside should still make sense. An embed always carries a link to what it embeds.

## Elements

Readers with Feed HTML support keep these elements:

| Group | Elements |
| --- | --- |
| Text structure | `p`, `br`, `hr` |
| Headings | `h1`, `h2`, `h3`, `h4`, `h5`, `h6` |
| Lists | `ul`, `ol`, `li`, `dl`, `dt`, `dd` |
| Inline formatting | `b`, `i`, `u`, `s`, `strike`, `strong`, `em`, `mark`, `small`, `del`, `ins`, `sub`, `sup` |
| Links and images | `a`, `img`, `figure`, `figcaption`, `picture`, `source` |
| Quotes and code | `blockquote`, `q`, `cite`, `code`, `pre`, `kbd`, `samp`, `var` |
| Tables | `table`, `thead`, `tbody`, `tfoot`, `tr`, `th`, `td`, `caption`, `colgroup`, `col` |
| Containers | `div`, `span`, `article`, `section`, `aside`, `details`, `summary` |
| Time | `time` |
| Media | `audio`, `video`, `track` (and `source` inside them) |
| Embeds | `iframe`, from the hosts in [Iframe embeds](#iframe-embeds) only |

Every other element is removed **but its content is kept**. `<abbr title="…">HTML</abbr>` becomes `HTML`; `<header>`, `<footer>`, `<nav>` and `<main>` become their children.

A few elements are removed **together with their content**, because their text makes no sense on its own:

| Element | Why | Use instead |
| --- | --- | --- |
| `script`, `style` | Active content; styles would leak into the reader | Inline `style` attributes within the [CSS subset](#css) |
| `svg`, `math` | Not supported inline; their `<title>` and `<text>` would end up as stray words | `<img src="diagram.svg" alt="…">`, or an image of the formula with the TeX source in `alt` |
| `textarea`, `option` | Form controls | Plain text, `<pre>` |

Form elements (`form`, `input`, `button`, `select`), `object`, `embed`, `canvas`, `frame` and `template` are not part of the subset either.

Headings: authors should start at `h2`. Readers show the post title themselves, usually at a level the body should not compete with, and many readers scale `h1` down.

## Attributes

### Global

These attributes are allowed on every element:

| Attribute | Notes |
| --- | --- |
| `title`, `lang`, `dir` | As in HTML. Use `dir` (not Unicode direction marks) for right-to-left text. |
| `style` | Only the properties in [CSS](#css) survive. |
| `id` | Kept, but readers may prefix it (Downread writes `id="uc-notes"` for `id="notes"`) so it can't clash with the reader's own ids. See [Links](#links) for what that means for `#fragment` links. |
| `class` | Removed, except the classes of extensions that the reader supports. See [Classes and data attributes](#classes-and-data-attributes). |

`data-*` attributes are removed, except the ones of extensions that the reader supports (see below). All event handler attributes (`onclick`, `onload`, …) are removed.

### Classes and data attributes

Readers have neither the site's stylesheet nor its scripts, so a class or a `data-*` attribute has no effect of its own in a reader. Readers therefore remove them all, with one exception: classes and `data-*` attributes that an **extension** defines, and that the reader **supports** as part of that extension. Those are kept, or acted upon, as the extension says.

Examples:

- **Embeds.** The markers and attributes in [Script embeds](#script-embeds), such as `class="twitter-tweet"` or `data-instgrm-permalink`, are kept by readers that support embeds, so that they can load the vendor's script.
- **Fallback HTML.** [Fallback HTML](#fallback-html) marks HTML that only readers without a particular extension should show, with the class `without-extension-<name>`. A reader that supports it recognizes these classes, removes the elements of the extensions it supports, and may keep the other `without-extension-*` classes through sanitization, so that the code that renders the post can decide. A reader that doesn't support it removes the class like any other, and shows the content as ordinary HTML. That is correct, because it doesn't support the extension either.

The rules for extensions:

- A reader keeps a class or `data-*` attribute only if it supports the extension that defines it, and only with values that the extension allows.
- An extension that defines a class or a `data-*` attribute must make sure that content still makes sense when a reader removes it, following the principle [Degrade to text](#principles).
- Authors must not rely on any other class or `data-*` attribute: readers remove them.

### Per element

| Element | Attributes |
| --- | --- |
| `a` | `href`, `target`, `rel` |
| `img` | `src`, `alt`, `width`, `height`, `loading`, `srcset`, `sizes` |
| `source` | `src`, `srcset`, `sizes`, `type`, `media` |
| `audio` | `src`, `controls`, `preload` |
| `video` | `src`, `controls`, `width`, `height`, `poster`, `preload` |
| `track` | `src`, `kind`, `srclang`, `label`, `default` |
| `iframe` | `src`, `width`, `height`, `frameborder`, `allowfullscreen`, `allow` |
| `blockquote`, `q` | `cite` |
| `ol` | `start`, `type`, `reversed` |
| `li` | `value` |
| `td`, `th` | `colspan`, `rowspan`, `headers`; `th` also `scope` |
| `col`, `colgroup` | `span` |
| `time` | `datetime` |
| `details` | `open` |

Notes:

- **`img` `width`/`height`** must be positive integers (pixels), as HTML requires. Readers drop other values. Readers scale images down to the column width and keep the aspect ratio, so the attributes act as the image's aspect ratio and its maximum size. Authors should always set them: without them, the layout shifts while images load.
- **`srcset`/`sizes`** work as in HTML. Readers choose from the candidates for their column width, which is narrower than most blog layouts. Don't use the `auto` keyword in `sizes`.
- **`a` `target`/`rel`** are overwritten: readers open links in a new tab with `rel="noopener noreferrer"`.
- **`iframe` `width`/`height`** give the aspect ratio, not a size; see [Iframe embeds](#iframe-embeds). Readers replace any `style` on an iframe.
- **Legacy table attributes.** Readers should also accept `align`, `valign`, `bgcolor`, `border`, `cellpadding`, `cellspacing` and `width` on table elements, because email-first newsletters still use them. A table `width` is limited to a percentage (0–100%) or at most 300 pixels; anything else is dropped. Authors should use CSS instead.

## CSS

Only inline `style` attributes are supported. There is no `<style>` element, no `<link rel="stylesheet">`, and no classes to style.

### Allowed properties

| Group | Properties |
| --- | --- |
| Text | `color`, `background-color`, `background`, `font-size`, `font-weight`, `font-style`, `font-variant`, `text-align`, `text-decoration`, `text-transform`, `text-indent`, `line-height`, `letter-spacing`, `word-spacing`, `white-space`, `vertical-align` |
| Box | `border`, `border-top`, `border-right`, `border-bottom`, `border-left`, `border-color`, `border-width`, `border-style`, `border-radius`, `margin` and `margin-*`, `padding` and `padding-*`, `box-sizing` |
| Size | `width`, `height`, `aspect-ratio`, `max-width`, `max-height` |
| Lists | `list-style`, `list-style-type`, `list-style-position` |
| Tables | `border-collapse`, `border-spacing`, `table-layout` |
| Display | `display` |

Everything else is removed, notably `position`, `float`, `z-index`, `transform`, `font-family`, `overflow`, `flex`/`grid` properties, `min-width`, `opacity`, `filter`, `animation` and `transition`.

### Value restrictions

Readers drop a declaration whose value breaks one of these rules; the rest of the `style` attribute stays.

| Rule | Applies to | Reason |
| --- | --- | --- |
| No `url(…)` and no backslash escapes | all properties | CSS must never load anything: it would be a tracking beacon and bypass the URL rules. Backslashes would allow writing `url(` in escaped form. Use `<img>` for images. |
| No percentages | `padding`, `padding-*` | Percentage padding is the "responsive box" hack that reserves space for content a script inserts later. Without the script it's a big empty gap. |
| `0`–`100%`, or at most `300px` (or a bare number up to 300) | `max-width`, `max-height` | Lets content shrink inside the column, never push it wider. |
| `none`, `inline` or `block` only | `display` | `flex`, `grid`, `table` and friends would take over the reader's layout. |

### What authors should expect

- **Colors.** Readers have light and dark themes. Text colored for a white page may be unreadable on a dark one. If you set `color`, also set `background-color` on the same element, and never rely on color alone to carry meaning.
- **Fonts.** The reader picks the font. `font-family` is not supported; use `<code>`, `<kbd>` or `<pre>` for monospace.
- **Widths.** The column is narrower than your blog's and changes with the window. Use percentages or `max-width` rather than fixed pixel widths. Wide tables and `<pre>` blocks scroll horizontally.
- **`display: none`** is allowed so that email-style preview text can be hidden, but hidden content is still in the feed. Don't use it for anything else.

## URLs

### Schemes

| Where | Allowed schemes |
| --- | --- |
| `a href` | `http`, `https`, `mailto`, `tel` |
| `img src`, `img srcset` | `http`, `https`, `data` (images only: `data:image/…`, under 50,000 characters) |
| `source`, `audio`, `video`, `track`, `iframe` | `http`, `https` |
| `blockquote cite`, `q cite` | `http`, `https` |

Protocol-relative URLs (`//example.com/x.jpg`) are allowed and resolve to `https`. A link (`<a>`) or image (`<img>`) with a disallowed URL is replaced by a plain `<span>` with the same content. URLs pointing to `localhost`, `*.local`, `*.localhost` or private networks (`10.*`, `172.16–31.*`, `192.168.*`) are treated as disallowed, because they would make the reader's user agent probe its own network.

### Relative URLs

Readers resolve relative URLs against **the item's link** (`<link>` in RSS and Atom, `url` in JSON Feed), and against the feed's URL if the item has none. They don't use `xml:base` or `<base>`. Authors should use absolute URLs anyway: some readers, mail clients and aggregators don't resolve relative URLs at all.

### Links

Readers open every link in a new tab or the system browser.

**Fragment links.** A link like `<a href="#fn1">` resolves against the item link, so it opens the footnote on the original web page, not inside the reader. Readers may prefix ids (see [Global](#global)), so an in-post jump is not guaranteed. If footnotes matter, put them at the end of the post, where readers will see them anyway.

## Media

`<img>`, `<picture>`, `<audio>` and `<video>` work as in HTML, with the URL rules above.

- Always give images `alt`, and `width` and `height` (see [Per element](#per-element)).
- Use `<figure>` with `<figcaption>` for captions. Readers style `title` on an image as a tooltip at most.
- Give `<audio>` and `<video>` the `controls` attribute. Readers don't autoplay; `autoplay`, `loop` and `muted` are not part of the subset.
- A podcast's episode file belongs in the enclosure (`<enclosure>`, `rel="enclosure"`, `attachments`), not in the body. A body `<audio>` element is for additional clips.
- Readers that work offline may replace `<audio>`, `<video>` and `<iframe>` with a placeholder when the network is unavailable.

## Size and text

- **Size.** Readers may truncate a body that is longer than 128 KiB of sanitized HTML. Large posts should link to the full article.
- **Characters.** Readers may remove control characters, the zero-width space (U+200B), direction marks (U+200E, U+200F, U+061C), bidi embeddings, overrides and isolates (U+202A–U+202E, U+2066–U+2069), word joiners (U+2060–U+2065) and the BOM (U+FEFF). Use the `dir` attribute for direction instead of bidi marks, and don't rely on zero-width spaces for line breaking. Readers must **keep** the zero-width non-joiner and joiner (U+200C, U+200D): emoji sequences like 👨‍👩‍👧 and scripts like Persian and Devanagari need them.
- **Titles are text.** An item title is plain text. Readers strip tags from it and decode entities, so `<em>` in a title shows as nothing at all, and `&lt;em&gt;` shows as `<em>`.

## Embeds

Third-party content comes in two forms: an **iframe** from a known player host, or a **blockquote** that a vendor script turns into an embed. Both work the same way from the author's side: write the markup the vendor's "embed" button gives you, and keep the fallback link inside it.

Readers treat every embed as a request to a third party. They may hold it back behind a placeholder ("External content from YouTube — Show and allow") until the user agrees, per service. That is why the fallback link matters: it is what users see until then, and what readers without embed support show forever.

### Iframe embeds

Readers keep an `<iframe>` only if its `src` is on one of these hosts (including subdomains):

| Service | Hosts | Example `src` |
| --- | --- | --- |
| YouTube | `youtube.com`, `youtube-nocookie.com` | `https://www.youtube-nocookie.com/embed/VIDEO_ID` |
| Vimeo | `vimeo.com` | `https://player.vimeo.com/video/123456789` |
| X (Twitter) | `twitter.com`, `x.com` | `https://platform.twitter.com/embed/Tweet.html?id=…` |
| JW Player | `cdn.jwplayer.com` | `https://cdn.jwplayer.com/players/MEDIA_ID-PLAYER_ID.html` |
| Simplecast | `player.simplecast.com` | `https://player.simplecast.com/EPISODE_ID` |
| Captivate | `player.captivate.fm` | `https://player.captivate.fm/episode/EPISODE_ID` |

An iframe from any other host is replaced by an empty `<span>`. Put a link next to it, or use a blockquote embed where the service has one.

**Sizing.** Readers make video iframes full column width and use `width`/`height` as the aspect ratio only:

- `width="560" height="315"` renders at 100% width with `aspect-ratio: 560 / 315`.
- Percentage or missing dimensions fall back to 16:9.
- Podcast players (Simplecast, Captivate) have a fixed height instead: full width, and the `height` attribute (or `height` in `style`) in pixels, kept between 50 and 800. Without one, 200.

So set `width` and `height` to the video's real proportions (`width="315" height="560"` for a vertical video), and don't wrap the iframe in a percentage-padding box.

**YouTube.** Readers may rewrite `youtube.com/embed/…` to `youtube-nocookie.com/embed/…`, YouTube's privacy-enhanced mode. Authors can use that host directly. Readers should send the iframe a referrer (Downread uses `referrerpolicy="origin"`); YouTube refuses to play without one.

**Recommended markup:**

```html
<figure>
  <iframe src="https://www.youtube-nocookie.com/embed/CpQnZgZCIo8"
          width="560" height="315" title="How feeds work"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen></iframe>
  <figcaption><a href="https://www.youtube.com/watch?v=CpQnZgZCIo8">How feeds work</a> on YouTube</figcaption>
</figure>
```

### Script embeds

X, TikTok, Instagram, Threads, Reddit and Bluesky embed posts with a `<blockquote>` that holds the post's text and a link, plus a `<script>` that replaces the blockquote with the real embed. Readers remove the `<script>`, as they remove every script. Instead they recognize the blockquote by its class or attribute and load the vendor's script themselves, from a fixed URL, once the user allows the service.

So: keep the vendor's blockquote as it is. The `<script>` may stay too; readers ignore it. Without consent, offline, or in a reader without embed support, the blockquote shows as an ordinary quote with a link.

| Service | Blockquote marker | Kept attributes | Script the reader loads |
| --- | --- | --- | --- |
| X (Twitter) | `class="twitter-tweet"` | — | `https://platform.twitter.com/widgets.js` |
| TikTok | `class="tiktok-embed"` | `cite` | `https://www.tiktok.com/embed.js` |
| Instagram | `class="instagram-media"` | `data-instgrm-permalink`, `data-instgrm-version`, `data-instgrm-captioned` | `https://www.instagram.com/embed.js` |
| Threads | `class="text-post-media"` | `data-text-post-permalink`, `data-text-post-version` | `https://www.threads.com/embed.js` |
| Reddit | `class="reddit-embed-bq"` | `data-embed-height`, `data-embed-theme`, `data-embed-depth`, `data-embed-showmedia`, `data-embed-showtitle`, `data-embed-showedits`, `data-embed-created`, `data-embed-showusername`, `data-embed-locale` | `https://embed.reddit.com/widgets.js` |
| Bluesky | `data-bluesky-uri` attribute (class `bluesky-embed`) | `data-bluesky-uri`, `data-bluesky-cid`, `data-bluesky-embed-color-mode` | `https://embed.bsky.app/static/embed.js` |

Per service:

**X.** The script reads the post from the **last link** in the blockquote, so that link must point to the status:

```html
<blockquote class="twitter-tweet">
  <p lang="en" dir="ltr">Feeds are back.</p>
  — Example (@example) <a href="https://twitter.com/example/status/1850000000000000000">October 29, 2026</a>
</blockquote>
```

**TikTok.** The video id comes from `cite`, which must be the video's URL (`…/video/<id>`). TikTok's markup also sets `data-video-id`; readers derive it from `cite`, so `cite` is the one that has to be right:

```html
<blockquote class="tiktok-embed" cite="https://www.tiktok.com/@example/video/7300000000000000000">
  <a href="https://www.tiktok.com/@example/video/7300000000000000000">Watch on TikTok</a>
</blockquote>
```

**Instagram.** Keep `class="instagram-media"` and `data-instgrm-permalink`:

```html
<blockquote class="instagram-media" data-instgrm-permalink="https://www.instagram.com/p/ABC123/" data-instgrm-version="14">
  <a href="https://www.instagram.com/p/ABC123/">View this post on Instagram</a>
</blockquote>
```

**Threads.** Same pattern as Instagram, with Threads' class and attributes:

```html
<blockquote class="text-post-media" data-text-post-permalink="https://www.threads.com/@example/post/ABC123" data-text-post-version="0">
  <a href="https://www.threads.com/@example/post/ABC123">View on Threads</a>
</blockquote>
```

**Reddit.** Use the current `reddit-embed-bq` markup; the link inside points to the post or comment:

```html
<blockquote class="reddit-embed-bq" data-embed-height="316">
  <a href="https://www.reddit.com/r/rss/comments/abc123/feeds_are_back/">Feeds are back</a>
  by <a href="https://www.reddit.com/user/example/">u/example</a> in <a href="https://www.reddit.com/r/rss/">rss</a>
</blockquote>
```

**Bluesky.** Bluesky's script looks for the `data-bluesky-uri` attribute, not the class. The URI must use the author's **DID**, not their handle (`at://did:plc:…`, not `at://example.com`); the embed service rejects handles:

```html
<blockquote class="bluesky-embed" data-bluesky-uri="at://did:plc:abc123/app.bsky.feed.post/3k2abc" data-bluesky-cid="bafyrei…">
  <p lang="en">Feeds are back.</p>
  — Example (<a href="https://bsky.app/profile/did:plc:abc123">@example.com</a>)
  <a href="https://bsky.app/profile/did:plc:abc123/post/3k2abc">October 29, 2026</a>
</blockquote>
```

### Other services

Spotify, SoundCloud, Facebook, Twitch, Mastodon and other services are not in the subset yet. Their iframes and scripts are removed. Link to the content instead, with a descriptive label rather than a bare URL:

```html
<p><a href="https://open.spotify.com/episode/…">Listen on Spotify</a></p>
```

### Notes for reader authors

- **Gate before attaching.** Strip or hold back the iframe `src`, and the blockquote marker class or attribute, before the content enters the document. Otherwise the request goes out before the user had a say.
- **One script, many posts.** Load each vendor script once per page, and ask it to rescan when new posts appear (`twttr.widgets.load()`, `instgrm.Embeds.process()`, `bluesky.scan()`, TikTok's `tiktokEmbed.lib.render(nodes)`). Reddit's script has no rescan API; inject it again.
- **Instagram and Threads share a global** (`window.instgrm`). Allowing one service must not hydrate the other's blockquotes. Remove the marker class while a blockquote is gated.
- **Never load a script URL from the feed.** Detect embeds by their marker and load the script from your own list.

## Fallback HTML

A post body can contain HTML that only readers **without** support for a particular feed extension show. The publisher wraps that HTML in an element with the class `without-extension-<name>`, where `<name>` is the extension's name. A reader that supports the extension removes the element; every other reader shows it like any other HTML, because that is what readers already do with classes they don't know.

```html
<div class="without-extension-multiimage">
  <img src="https://example.com/images/img2.png" alt="The harbor at dawn" width="1200" height="800">
  <img src="https://example.com/images/img3.png" alt="Fishing boats leaving" width="1200" height="800">
</div>
```

A feed can thereby use a new extension, and readers can show it in the best possible way, without leaving behind the readers that don't support it yet. The fallback is the same feed, for everyone: there is no negotiation, no second feed and no `User-Agent` sniffing.

Fallback HTML is an optional part of this RFC, independent of the subset: a reader can support one without the other. It concerns three groups:

- **Publishers and feed generators**: when an item uses an extension that many readers don't support, add fallback HTML with the same content to the body, in the extension's class.
- **Reader authors**: for every extension you support, remove its fallback HTML before showing the post. Readers that support no extension need to do nothing.
- **Authors of extension specs**: give the extension a name, and require readers that support it to remove its fallback.

**Why.** The Big Wide RFCs add things to feeds that most readers don't show: posts with several photos, card layouts for photo and video feeds, comments and discussions. Every existing feed extension faces the same choice. Either the publisher puts the content only into the extension, and readers that don't know it lose it. Or the publisher also puts it into the body, and readers that know the extension show it twice: once as a gallery, once more as images below the text. Most publishers therefore don't use new extensions at all, so readers have no reason to support them. Fallback HTML breaks that circle. A publisher can adopt an extension on day one, and a reader that supports it shows a clean post, while every other reader still shows the whole content.

The idea isn't new. HTML e-mails use conditional comments (`<!--[if mso]>`) to give Outlook different markup than every other mail client, and web pages use `<noscript>` for browsers without JavaScript. Fallback HTML is the same idea for feed extensions, built from nothing but a class.

### Principles of fallback HTML

1. **Old readers need nothing.** Fallback HTML is ordinary HTML. A reader that has never heard of it shows it, and that is exactly the right behavior, because it doesn't support the extension either.
2. **Readers decide by what they support.** The feed is the same for everyone. Each reader removes the fallbacks of the extensions it supports, and nothing else.
3. **A fallback only repeats.** Fallback HTML contains what the extension already carries, in a form that every reader can show. A reader that removes it loses nothing.
4. **Only removal.** The mechanism can hide content from supporting readers, never show content only to them. That belongs in the extension itself.

### The fallback class

An element whose `class` attribute contains the token `without-extension-<name>` is **fallback HTML** for the extension `<name>`.

- **Any element.** The class may be on any [element of Feed HTML](#elements). Use a `div` around block content, a `span` inside a paragraph, or put the class directly on a `p`, `figure`, `img` or `a`.
- **The whole element.** The element is fallback HTML together with everything inside it.
- **Other classes.** The token may appear next to other classes: `class="gallery without-extension-multiimage"`. Readers split the attribute at whitespace, as HTML does, and look at each token.
- **Exact match.** The token is matched exactly and case-sensitively, as HTML class selectors are in standards mode. `Without-Extension-MultiImage` is not a fallback.
- **Several extensions.** An element with several fallback classes is removed if the reader supports **any** of them. `class="without-extension-a without-extension-b"` is shown only by readers that support neither. Nesting works the same way.

There is no `with-extension-<name>` class. A reader that doesn't know an extension doesn't know what such a class means either, and would show the content anyway. Content that only supporting readers should show belongs in the extension's own fields.

### Extension names

An extension name consists of lower-case ASCII letters, digits and hyphens. It starts and ends with a letter or digit, and is at most 64 characters long: `multiimage`, `podcast-transcript`. Readers ignore classes whose name breaks these rules.

**Who names an extension.** The spec that defines the extension also defines its name and says what counts as supporting it, usually in a short section called "Fallback HTML". The name must stay the same for the lifetime of the extension. An incompatible new version of an extension gets a new name, such as `multiimage-2`, so that readers that only know the old version keep showing the fallback.

**Existing namespaces.** For an element of an existing RSS namespace whose spec doesn't define a name, the name is the namespace's customary prefix and the element's local name, lower-cased and joined with a hyphen: `<podcast:transcript>` is `podcast-transcript`, `<podcast:chapters>` is `podcast-chapters`, `<source:markdown>` is `source-markdown`. The same name applies to the element's JSON Feed counterpart (`_podcast.transcripts` from [JSON Feed Podcasts](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Podcasts.md) is also `podcast-transcript`). A reader supports such an extension when it shows the element's content to the user: the transcript, the chapters.

### What "supports" means

A reader supports an extension when it shows, wherever it shows the post body, the content that the extension's fallback stands in for. Two rules make that predictable:

- **Support, not data, decides.** A reader removes the fallback for every extension it supports, whether or not the item actually uses that extension. Checking the item is the publisher's job: a fallback for an extension the item doesn't use is the publisher's mistake.
- **Per view.** A reader that shows a post in different ways decides for each of them. If its timeline shows only the first image of a post but its full view shows a gallery, the full view removes the `multiimage` fallback and the timeline keeps it, if it shows the body at all.

A reader that supports an extension only partially, such as a gallery that shows at most four images, should treat it as not supported, unless the extension's spec defines what partial support means.

### Example: several images

RSS allows only one enclosure per item, and most readers show only the first, from `<enclosure>`, `<media:content>` or JSON Feed's `attachments`. We call support for more than one image **`multiimage`**. (`multiimage` is used here only as an example. The extension for several images and videos is `multimedia`, defined by [Card Feeds](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Card-Feeds.md), whose fallback lists all media before the text.)

A photo blog posts three photos. It lists all three as media and adds the second and third to the body, as fallback:

```xml
<item>
  <title>Morning at the harbor</title>
  <link>https://example.com/posts/harbor</link>
  <guid>https://example.com/posts/harbor</guid>
  <media:content url="https://example.com/images/img1.png" type="image/png" medium="image" width="1200" height="800"/>
  <media:content url="https://example.com/images/img2.png" type="image/png" medium="image" width="1200" height="800"/>
  <media:content url="https://example.com/images/img3.png" type="image/png" medium="image" width="1200" height="800"/>
  <content:encoded><![CDATA[
    <p>Up at five for this light. Worth it.</p>
    <div class="without-extension-multiimage">
      <img src="https://example.com/images/img2.png" alt="Fishing boats leaving the harbor" width="1200" height="800">
      <img src="https://example.com/images/img3.png" alt="Gulls on the pier" width="1200" height="800">
    </div>
  ]]></content:encoded>
</item>
```

- A reader that shows only the first image shows it, then the text, then the other two images from the body. Nothing is lost.
- A reader that supports `multiimage` removes the `div` and shows the three images as a gallery, with the text below. Nothing is shown twice.

### Example: several images in JSON Feed

The same post as in [Example: several images](#example-several-images), as JSON Feed. The images are attachments, and the body carries the fallback:

```json
{
  "version": "https://jsonfeed.org/version/1.1",
  "title": "Example Photos",
  "home_page_url": "https://example.com/",
  "feed_url": "https://example.com/feed.json",
  "items": [
    {
      "id": "https://example.com/posts/harbor",
      "url": "https://example.com/posts/harbor",
      "title": "Morning at the harbor",
      "date_published": "2026-11-18T07:30:00Z",
      "image": "https://example.com/images/img1.png",
      "content_html": "<p>Up at five for this light. Worth it.</p><div class=\"without-extension-multiimage\"><img src=\"https://example.com/images/img2.png\" alt=\"Fishing boats leaving the harbor\" width=\"1200\" height=\"800\"><img src=\"https://example.com/images/img3.png\" alt=\"Gulls on the pier\" width=\"1200\" height=\"800\"></div>",
      "attachments": [
        { "url": "https://example.com/images/img1.png", "mime_type": "image/png" },
        { "url": "https://example.com/images/img2.png", "mime_type": "image/png" },
        { "url": "https://example.com/images/img3.png", "mime_type": "image/png" }
      ]
    }
  ]
}
```

What readers show:

| Reader | Shows |
| --- | --- |
| Knows neither fallback HTML nor `multiimage` | `img1.png` as the item image, the text, then `img2.png` and `img3.png` from the body. |
| Supports `multiimage` | A gallery of all three attachments and the text. The fallback `div` is removed. |
| Knows fallback HTML, but not `multiimage` | The same as the first reader: it removes only the fallbacks of extensions it supports. |

### Example: a transcript link

Most podcast apps don't show [`<podcast:transcript>`](https://github.com/Podcastindex-org/podcast-namespace/blob/main/docs/1.0.md#transcript). A publisher who wants every listener to find the transcript can link it in the show notes, for those apps only:

```html
<p>Episode 42: we talk about feeds that write.</p>
<p class="without-extension-podcast-transcript">
  <a href="https://example.com/episodes/42/transcript.html">Read the transcript</a>
</p>
```

An app that shows the transcript itself removes the link.

### Processing in the reader

A reader that supports at least one extension with a fallback processes the body like this:

1. Parse the HTML (`<content:encoded>`, `<description>`, Atom `<content type="html">`, JSON Feed `content_html`).
2. **Remove** every element that carries a `without-extension-<name>` class for an extension the reader supports, together with its content.
3. Sanitize the rest as usual, e.g. with the Feed HTML allowlist. A reader that supports fallback HTML may [keep](#classes-and-data-attributes) the `without-extension-*` classes, so that the fallbacks of extensions the reader doesn't support survive sanitization. Without a matching style rule, their class has no effect, and their content is shown as ordinary HTML.

Everything derived from the body uses the result of step 2: excerpts, previews, notifications, read-time estimates, full-text search and text-to-speech.

**Removing, not hiding.** Readers should remove fallback HTML from the document, not hide it. A web-based reader *can* hide it with CSS instead, with one rule per supported extension in its own stylesheet:

```css
.without-extension-multiimage { display: none !important; }
```

But browsers still load images inside hidden elements, so the user downloads every image twice. Hidden text also still ends up in excerpts and search, and is read by some screen readers. Use CSS hiding only where removing is impractical, and make sure the class survives sanitization (see below).

**Sanitizing on a server.** Some readers sanitize posts on a server and show them in several client apps, which may support different extensions. Such a server should **keep** `without-extension-*` classes through sanitization, and let each client remove the fallbacks of the extensions it supports. A server that can't do that must remove only the fallbacks of extensions that **every** one of its clients supports.

### Notes on fallback HTML

**Publishers**

- Add fallback HTML only for extensions the item actually uses, and only with content that the extension carries. The post must make sense both with and without the fallback.
- Never put the main content, the only copy of anything, or anything readers must see into fallback HTML.
- Keep fallback HTML within the Feed HTML subset, and simple. It is for the readers with the least support.
- Put the fallback where readers without the extension expect the content: images after the text, a transcript link at the end of the show notes, unless the extension's spec says otherwise. Card Feeds puts photos and videos before the text, as on a card.
- Don't hide fallback HTML yourself, with `style="display: none"` or the `hidden` attribute. It would then be hidden in the readers that need it.
- If an RSS item has both `<description>` and `<content:encoded>` with HTML, add the fallback to both. Plain text (`content_text`, JSON Feed's `summary`, titles) has no fallback mechanism.
- Fallback HTML is not hidden from anyone who reads the feed itself. Don't use it to hide anything.

**Readers**

- For every extension you support, remove its fallback before showing the post or deriving anything from it.
- Don't remove the fallback of an extension you don't support, even if you know the name.
- If you support an extension in one view only, remove its fallback in that view only.

**Extension specs**

- Define a name and say what counts as supporting the extension.
- Require readers that support the extension to remove its fallback HTML. A reader that supports the extension but ignores its fallback shows the content twice, which is what fallback HTML exists to avoid.
- Describe the recommended fallback, so that publishers produce the same one.

**Converters and aggregators**

- Feed converters (RSS to JSON Feed and back), planets and other republishers keep the classes as they are.
- A converter that drops an extension's data, because the target format can't express it, must also turn its fallback HTML into ordinary HTML by removing the class. Otherwise a reader that supports the extension removes the fallback while the extension's data is gone, and the content is lost.

### Fallback HTML and comments

[Comment HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Comment-HTML.md) removes every `class` attribute from submitted comments and group posts, so a fallback in a comment would become ordinary HTML, and readers that support the extension would show its content twice. Clients must not use fallback HTML in submissions to a Feed Submissions server until Comment HTML allows it.

The Feed Submissions server removes one fallback from every submission, with everything inside, before it checks and republishes it, so it may appear in a submitted item: `actions` ([Feed Actions](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Feed-Actions.md)), whose links lead to the system the submission comes from.

### Why a class

| Alternative | Why not |
| --- | --- |
| A new element, such as `<fallback>` | Not valid HTML. Sanitizers treat unknown elements differently: some keep their content, others drop it, so old readers might lose the fallback. |
| A `data-*` attribute | Works in principle, since readers remove unknown attributes and keep the content. But a class is the common way to mark content for a reader ([script embeds](#script-embeds) work the same way), and a web reader can hide it with a plain selector. |
| Conditional comments, as in HTML e-mail | The wrong way around: readers remove comments, so content inside them would reach no one. |
| `<noscript>`, `hidden`, `display: none` | Hide the content from every reader that understands them, not only from the ones that support the extension. |
| Negotiation (a header, a parameter, a second feed) | Feeds are static files, served to everyone and cached. One feed for every reader is the whole point. |

## Notes for publishers and readers

**Publishers**

- Generate the feed body from your content, not from your rendered page: without the site's header, scripts, share buttons and "related posts".
- Use absolute URLs, and give every image `alt`, `width` and `height`.
- Don't depend on classes, external CSS, JavaScript, `font-family` or layout properties. If a post only works with them, link to the web version.
- For every embed, keep a fallback link inside it.
- Test in a dark theme.

**Readers**

- Sanitize before rendering, with the allowlist in this document. Readers with a server can also sanitize when content enters their system, but should then use the same allowlist on both sides, so a post doesn't render differently depending on where it was cleaned.
- Feed content is untrusted: never let it run scripts, load CSS resources, or reach the user's local network.
- Supporting more than this subset is fine. Supporting less makes authors write for the lowest common denominator, which is what this RFC tries to end.

## Test feeds

Downread publishes static test feeds at [test-rss.downread.com](https://test-rss.downread.com/). Reader authors can subscribe to them to check their support for Feed HTML; feed authors can compare them with their own output.

| Feed | What it tests |
| --- | --- |
| [basic.rss.xml](https://test-rss.downread.com/basic.rss.xml), [basic.atom.xml](https://test-rss.downread.com/basic.atom.xml), [basic.json](https://test-rss.downread.com/basic.json) | Elements: formatting, headings, lists, tables, code, figures with captions, Unicode and emoji, a long read. |
| [styles.rss.xml](https://test-rss.downread.com/styles.rss.xml) | CSS: inline styles that must survive, and styles that readers must remove or neutralize. |
| [embeds.rss.xml](https://test-rss.downread.com/embeds.rss.xml), [embeds.json](https://test-rss.downread.com/embeds.json) | Embeds: YouTube, Vimeo, X, Instagram, TikTok, Threads, Reddit and Bluesky, one per post and all in one post, with the vendor's original markup. |
| [enclosures.rss.xml](https://test-rss.downread.com/enclosures.rss.xml), [enclosures.json](https://test-rss.downread.com/enclosures.json) | Images outside the body (enclosures, Media RSS, JSON Feed attachments), including one that duplicates a body image. |

The same host has feeds for the social extensions, such as [social.rss.xml](https://test-rss.downread.com/social.rss.xml); [the index](https://test-rss.downread.com/) lists them all. Some test posts deliberately contain markup outside the subset, to check that readers remove it cleanly.

## Full example

```html
<p>Last week I switched my blog to <strong>full-text feeds</strong>. Here is what changed.</p>

<h2>Numbers</h2>
<table>
  <thead><tr><th scope="col">Month</th><th scope="col">Subscribers</th></tr></thead>
  <tbody>
    <tr><td>September</td><td style="text-align: right">1,204</td></tr>
    <tr><td>October</td><td style="text-align: right">1,877</td></tr>
  </tbody>
</table>

<figure>
  <img src="https://example.com/img/chart.png" alt="Subscribers by month, rising from 1,204 to 1,877"
       width="1200" height="600"
       srcset="https://example.com/img/chart-600.png 600w, https://example.com/img/chart.png 1200w"
       sizes="(max-width: 700px) 100vw, 700px">
  <figcaption>Subscribers by month</figcaption>
</figure>

<blockquote cite="https://example.org/feeds-are-back">
  <p>Feeds never left. We just stopped looking at them.</p>
</blockquote>

<p style="background-color: #fff3c4; color: #3d3000; padding: 0.5em 1em; border-radius: 4px">
  <strong>Note:</strong> numbers exclude crawlers.
</p>

<figure>
  <iframe src="https://www.youtube-nocookie.com/embed/CpQnZgZCIo8" width="560" height="315"
          title="How feeds work" allowfullscreen></iframe>
  <figcaption><a href="https://www.youtube.com/watch?v=CpQnZgZCIo8">How feeds work</a></figcaption>
</figure>

<details>
  <summary>How I counted</summary>
  <p>Unique IPs per user agent and day, see <a href="https://example.com/posts/counting">this post</a>.</p>
</details>
```

## Open questions

- **A name and a version.** Should the subset be versioned ("Feed HTML 1") so that feeds can declare what they target, and readers what they support?
- **Inline SVG and MathML.** Both are common on technical blogs and can be sanitized. Is it worth adding them, or is `<img src="….svg">` enough?
- **More elements.** `abbr`, `dfn`, `ruby`/`rt`/`rp`, `wbr` and `bdi` are harmless and useful for text. They are missing only because nobody asked yet.
- **Footnotes.** In-post `#fragment` links don't work reliably once readers prefix ids. Should the subset define how readers rewrite them (prefix `href="#x"` the same way as `id="x"`)?
- **More embed services.** Which other embeds are used in feeds in the wild (Spotify, SoundCloud, Mastodon, Facebook, Twitch, CodePen, GitHub Gist…)? Any service that shows up in real feeds should be added. Each needs a host or marker, a consent name, and a fallback.
- **Dark mode.** Should readers adjust or drop author colors in dark themes, or should the subset drop `color` and `background-color` altogether?
- **The fallback prefix.** `without-extension-` is long but says what it does. Would a shorter prefix (`fallback-`, `no-ext-`) be better, or is a longer, unambiguous one less likely to clash with classes that sites already use?
- **A list of extension names.** Should the names live in one place, such as the README of this repository, so that publishers and readers can see which ones exist and which spec defines each?
- **Names for namespace elements.** Is the `<prefix>-<element>` rule for existing namespaces good enough, or should only names that a spec defines explicitly be valid? Not every element has an obvious "supported" behavior.
- **Partial support of extensions.** Should names be able to express levels of support (`multiimage-4` for "up to four images"), or is "treat partial support as no support" enough?
- **Fallback HTML in comments.** Should Comment HTML keep `without-extension-*` classes, so that comments and group posts can use extensions too?

## License

This RFC is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
