# RFC: Sharing and Linking - Shares, Quotes and Link Cards in Feeds

Dec 14, 2026 · @timjansen.id

Latest version on GitHub: [Sharing-and-Linking.md](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Sharing-and-Linking.md) · [Change history](https://github.com/bigwide-net/RFCs/commits/main/Interactions/Sharing-and-Linking.md)

## Summary

This proposal lets a post share another post, quote from it, or link to it with a preview card, the way social networks do with a retweet, a quote post or a link preview. The other post may be an item in a feed or an HTML page.

There are three kinds of **cards**:

- **Share**: the post passes on another post, shown as a large card, optionally with the author's commentary. Like a retweet or a boost.
- **Quote**: the post quotes a passage from another post, with a small source line below it, and usually commentary.
- **Link**: a preview card for another post or page, anywhere in the text of a post, like the link previews of messengers and social networks.

A card is ordinary HTML in the post body: a `blockquote` with the title, summary, image, site, author and date of the other post, and links to its web page and to its address in its feed. The class `sharing-card` marks it as a card of this RFC, and classes from [microformats2](https://microformats.org/wiki/h-cite) say what each part is:

```html
<blockquote class="sharing-card h-cite u-repost-of" cite="https://slowweb.example.org/2026/12/rss-moment">
  <img class="u-photo" src="https://tim.example.com/cards/rss-moment-1200.jpg" alt="" width="1200" height="630">
  <p><a class="p-publication" href="https://slowweb.example.org/" data-feed-href="https://slowweb.example.org/feed.json">The Slow Web Journal</a>
    · <span class="p-author">Mara Lindqvist</span> · <time class="dt-published" datetime="2026-12-09T08:00:00Z">Dec 9, 2026</time></p>
  <p><strong><a class="u-url p-name" href="https://slowweb.example.org/2026/12/rss-moment" data-feed-href="https://slowweb.example.org/feed.json#rss-moment">Why RSS readers are having a moment</a></strong></p>
  <p class="p-summary">Algorithmic feeds are losing trust, and a quiet generation of readers is going back to subscriptions they control.</p>
</blockquote>
<p>Good overview. The section on how people organise hundreds of feeds matches what we see every day.</p>
```

- **Every reader** shows this as a quote with an image, a source line, a linked title and a summary. That is a decent card without any support, and nothing is lost.
- **Readers that support this RFC** recognize the classes, take the data, and draw their own card, as in the designs in [How readers show cards](#how-readers-show-cards). They can open the shared post in the reader itself, from its feed, instead of in a browser.

In the author's own feed, shares and quotes also say what they share in the item's `inReplyTo`: `<source:inReplyTo>` of the RSS [source namespace](https://source.scripting.com/), or `_source.inReplyTo`, its JSON Feed form from [JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md). And the system that publishes the post tells the author of every shared, quoted or linked post with a webmention: through a [mention](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md) endpoint if the post is in a feed, the one the feed declares or else the one the author's domain names, otherwise through the web page's own [Webmention](https://www.w3.org/TR/webmention/) endpoint.

The shared post's publisher counts these webmentions, and shows the count in its feed as `"_shares": { "count": 12 }`: the number of times the post was shared, quoted or linked.

The attribute `data-feed-href` addresses the post itself, not just its feed: its value is the feed's URL, `#`, and the item's id, e.g. `https://slowweb.example.org/feed.json#rss-moment`, the same item address that Feed Submissions and the Mentions RFC use. It is not limited to cards. Any link in a post can carry it, to name the feed item behind a web page, so that readers can open it in the reader.

**Why now.** Sharing is how posts travel on social networks, and the RSS universe has no form for it. A blogger who shares a post writes a link, maybe a quote, and every reader shows something different: a bare URL, a quote without a source, or nothing at all from the other post. Readers that want to show a card must fetch the linked page themselves and scrape its Open Graph tags, for every link in every post, which is slow, leaks what the user reads to every linked site, and fails for posts that live only in feeds. Meanwhile, the publisher had all the data at hand when the post was written. This RFC puts it into the post, once, in a form that every reader can show and that a reader with support can show well. With [Feed Submissions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md) and the Mentions RFC, feeds already have comments, replies and notifications; sharing is the missing piece of the conversation.

## Goals and non-goals

**Goals**

- **Readable everywhere.** A card is plain [Feed HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Feed-HTML.md). Readers without support show it as a well-formed quote, with all its text and links.
- **Better with support.** Readers that support this RFC get every field of the card, and draw it as they like.
- **Feed first, pages too.** A card can name both the web page of a post and its address in a feed, or only the page.
- **The author learns about it**, with a webmention, as on every social network.
- **Nothing new where something exists.** Classes from microformats2 `h-cite`, `inReplyTo` from the RSS source namespace, mentions from the Mentions RFC, plain Webmention for pages.

**Non-goals**

- **Live embeds.** A card is a snapshot from the moment of sharing. It doesn't update when the original changes. Readers may refresh it, see [Notes for readers](#notes-for-readers).
- **Video and audio in cards.** A card shows a still image at most. Copying videos or episodes would raise copyright questions that a thumbnail doesn't, and would make the sharer host large files. A card of a video links to it, like any other.
- **Third-party embeds.** Posts from YouTube, X or Instagram are embedded as Feed HTML describes, with the vendor's markup.

## What is new and what is reused

**Used as they are.**

| Spec | Used for |
| --- | --- |
| [microformats2 `h-cite`](https://microformats.org/wiki/h-cite), `u-repost-of`, `u-quotation-of` | The classes that mark a card and its fields. IndieWeb sites already use them for the same purpose, and their webmention receivers understand them. |
| `<source:inReplyTo>` of the RSS [source namespace](https://source.scripting.com/), and `_source.inReplyTo`, its JSON Feed form from [JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md) | What a share or a quote refers to, in the item's metadata. |
| Item addresses from Feed Submissions and [JSON Feed Archives](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Archives.md) | A feed URL plus `#id`, naming a post in a feed. |
| [mentions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md) | Notifying the author of a feed item. |
| [Webmention](https://www.w3.org/TR/webmention/) | Notifying the author of a web page. |
| Open Graph, RSS, Atom and JSON Feed fields | Where the data of a card comes from. |

**New in this RFC.**

- **The card**: which classes a reader recognizes, and the HTML pattern for each kind. See [Cards](#cards).
- **`data-feed-href`**: the address of a feed or feed item, on any link. See [Links to feeds and feed items](#links-to-feeds-and-feed-items).
- **Link mentions**: a mention whose target is a linked feed item. See [Notifying the author](#notifying-the-author).
- **The Comment HTML feature `allowCards`**, which extends [Comment HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Comment-HTML.md) so that comments and group posts can contain cards. See [Comments and group posts](#comments-and-group-posts).
- **`data-socialspec`**: the socialspec account of the shared post's author, on `p-author`. See [Fields](#fields).
- **Share counts**: `_shares` on items, counted from the webmentions a post receives. See [Share counts](#share-counts).
- **The inbox types** `share`, `quote` and `link` for the owner's [inbox](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Inbox.md).

## Terms

- **Card**: an element in a post body with the classes `sharing-card` and `h-cite`, describing another post.
- **Shared post**: the post or page a card describes, whether it is shared, quoted or linked.
- **Sharing post**: the post that contains the card.
- **Publisher**: the system that writes the sharing post into a feed: a blog engine, an app that publishes through PUPS ([PUPS Feeds](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Feeds.md)), a feed generator.
- **Item address**: the URL of the feed that contains an item, plus `#` and its id, percent-encoded where needed (Feed Submissions, JSON Feed Archives).

## Cards

### The three kinds

### The marker class

Every card carries the class **`sharing-card`**, next to the microformats2 classes. It says that the element follows this RFC's patterns, and readers recognize cards by it alone:

- **Only marked cards are cards.** An `h-cite` without `sharing-card`, e.g. the reply context of an IndieWeb blog, or a `u-repost-of` in a layout of its own, is ordinary HTML for readers of this RFC. Its structure is unknown, so they show it as it is, instead of guessing fields from it.
- **The microformats2 classes stay.** They say what the fields are, and are what IndieWeb receivers read on the sharing post's page. The marker adds the promise that the patterns below are followed.
- **Versions.** An incompatible change of the patterns would get a new marker, such as `sharing-card-2`, so that readers that know only this version show such cards as plain HTML.

### The three kinds

The classes on the card's element say what kind it is:

| Kind | Classes | Meaning | `inReplyTo` |
| --- | --- | --- | --- |
| Share | `sharing-card h-cite u-repost-of` | The sharing post passes the shared post on. The card is the post's main content; text around it is commentary. | In the author's own feed |
| Quote | `sharing-card h-cite u-quotation-of` | The sharing post quotes a passage of the shared post, in `e-content`. | In the author's own feed |
| Link | `sharing-card h-cite` | A preview of a post or page that the text refers to. | No |

- **Share and quote** are the subject of the sharing post. A post has at most one share card, or one or more quote cards of the same shared post. In the author's own feed, its `inReplyTo` names that post; comments and group posts don't use it. See [`inReplyTo`](#inreplyto).
- **Links** can appear anywhere and any number of times, e.g. in a list of recommended articles.
- A share card **without commentary** is a pure share, like a retweet: the card is the whole body.

### Fields

A card consists of the elements below, inside the card element. Readers find each field as the first descendant with its class that is not inside a nested `h-cite`. Classes outside the patterns are ignored.

| Field | Class and element | Required | Content |
| --- | --- | --- | --- |
| URL | `u-url` on an `a` | **Yes** | `href`: the web page of the shared post. `data-feed-href`: its item address, if it is in a feed. |
| Title | `p-name`, usually on the same `a` as `u-url` | No | The title of the shared post, as plain text. |
| Summary | `p-summary` on a `p` | No | A short description, as plain text. |
| Quoted text | `e-content` on a `div` or `p` | Quotes only | The quoted passage, as HTML. |
| Image | `u-photo` on an `img` | No | `src`: an image of the shared post, preferably a resized copy on the publisher's host. See [The image](#the-image). |
| Site name | `p-publication` on an `a` or `span` | No | The name of the site or feed. On an `a`: `href` is the site's home page, `data-feed-href` its feed. |
| Author | `p-author` on an `a` or `span` | No | The author's name. On an `a`: `href` is their profile or domain, with the class `h-card`. |
| Author account | `data-socialspec` on the `p-author` element | No | The author's socialspec account, e.g. `@mara.example.net`, if known. |
| Date | `dt-published` on a `time` | No | `datetime`: when the shared post was published, in [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) format. The content is the date for readers without support. |

The `cite` attribute of the `blockquote` repeats the web page's URL. Readers don't need it, but it is the standard way for a quote to name its source.

**Plain text.** Title, summary, site name and author are text. Readers take the element's text content and ignore any markup inside. Only the quoted text is HTML, within Feed HTML, and short: a few sentences, not more than about 1,000 characters.

**A title or a summary.** A card should have a title or a summary. Microblog posts have no title: their card has the beginning of the text as summary, and no `p-name`. Readers then show the summary where the title would be.

### The patterns

Publishers write cards exactly in these patterns. The order of the elements is chosen for readers without support, which show the card as it is.

**Share** ([design](#how-readers-show-cards)): a large image first, then the source line, the title and the summary. The commentary follows the card.

```html
<blockquote class="sharing-card h-cite u-repost-of" cite="https://slowweb.example.org/2026/12/rss-moment">
  <img class="u-photo" src="https://tim.example.com/cards/rss-moment-1200.jpg" alt="" width="1200" height="630">
  <p><a class="p-publication" href="https://slowweb.example.org/" data-feed-href="https://slowweb.example.org/feed.json">The Slow Web Journal</a>
    · <a class="p-author h-card" href="https://mara.example.net/" data-socialspec="@mara.example.net">Mara Lindqvist</a>
    · <time class="dt-published" datetime="2026-12-09T08:00:00Z">Dec 9, 2026</time></p>
  <p><strong><a class="u-url p-name" href="https://slowweb.example.org/2026/12/rss-moment" data-feed-href="https://slowweb.example.org/feed.json#rss-moment">Why RSS readers are having a moment</a></strong></p>
  <p class="p-summary">Algorithmic feeds are losing trust, and a quiet generation of readers is going back to subscriptions they control. We talked to developers and long-time users about what changed.</p>
</blockquote>
<p>Good overview. The section on how people organise hundreds of feeds matches what we see every day.</p>
```

**Quote**: the quoted text first, then a source line with an optional thumbnail, the title as a link, the site, the author and the date. No summary: the quote takes its place.

```html
<blockquote class="sharing-card h-cite u-quotation-of" cite="https://slowweb.example.org/2026/12/rss-moment">
  <div class="e-content"><p>Nobody missed the algorithm. What they missed was the feeling of finishing something — reaching the bottom of a list and knowing there was nothing left to read.</p></div>
  <p><img class="u-photo" src="https://tim.example.com/cards/rss-moment-240.jpg" alt="" width="120" height="63">
    — <a class="u-url p-name" href="https://slowweb.example.org/2026/12/rss-moment" data-feed-href="https://slowweb.example.org/feed.json#rss-moment">Why RSS readers are having a moment</a>,
    <span class="p-publication">The Slow Web Journal</span> · <span class="p-author">Mara Lindqvist</span>
    · <time class="dt-published" datetime="2026-12-09T08:00:00Z">Dec 9, 2026</time></p>
</blockquote>
<p>This is the line that stuck with me. “Inbox zero” for reading is underrated.</p>
```

**Link**: like a share, but with a small image. It stands where the text refers to it.

```html
<p>A short one this week. The piece everyone sent me was this one:</p>
<blockquote class="sharing-card h-cite" cite="https://slowweb.example.org/2026/12/rss-moment">
  <img class="u-photo" src="https://tim.example.com/cards/rss-moment-480.jpg" alt="" width="240" height="126">
  <p><span class="p-publication">The Slow Web Journal</span> · <span class="p-author">Mara Lindqvist</span>
    · <time class="dt-published" datetime="2026-12-09T08:00:00Z">Dec 9, 2026</time></p>
  <p><strong><a class="u-url p-name" href="https://slowweb.example.org/2026/12/rss-moment" data-feed-href="https://slowweb.example.org/feed.json#rss-moment">Why RSS readers are having a moment</a></strong></p>
  <p class="p-summary">Algorithmic feeds are losing trust, and a quiet generation of readers is going back to subscriptions they control.</p>
</blockquote>
<p>Next week: the new import flow and what we learned from your OPML files.</p>
```

Rules for all three:

- **The element** is a `blockquote`. Readers without support show it indented or with a bar, set apart from the commentary, which is what a card should look like there. Readers with support also accept a `div` or `aside`, but publishers should not use them.
- **Optional fields** are left out entirely, with their separators: a card without author shows *The Slow Web Journal · Dec 9, 2026*. Without image, there is no `img`.
- **Image sizes.** `width` and `height` give the image's aspect ratio, as always. Their size is the size that readers without support show, since Feed HTML readers treat it as the maximum: the full size (e.g. `1200`×`630`) in a share, a thumbnail at most 240 pixels wide in a link, and at most 120 pixels wide in a quote. Readers with support choose their own size and crop.
- **`alt`** is empty when the image only illustrates the card, which it usually does: the title says what the post is about.
- **The date's text** is formatted for people, in the language of the feed. Readers with support format `datetime` themselves.
- **No other markup.** Don't add classes, styles or elements beyond the patterns. Readers with support ignore everything else in a card, so anything extra is seen only by readers without support.
- **No nested cards.** A card describes one post. If the shared post is itself a share, the card describes it with its own title and summary, not with its card. Readers ignore cards inside cards.

### The image

Publishers should **download the image of the shared post, resize it, and store the copy on their own host**, e.g. on the sharer's PUPS server ([PUPS](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS.md)) next to their feed, and put the copy's URL into `u-photo`. Link previews on social networks and in messengers work the same way.

- **Privacy.** Readers load the copy from the sharer's host. The shared post's site learns nothing about who reads the sharing post, and can't track readers through the image.
- **Stability.** The card is a snapshot, and its image stays with it. The original may change, move, be deleted, or block hotlinking.
- **Size.** Originals are often several megabytes. A card needs a fraction of that, in every reader, for every share.

How:

- **Sizes.** Scale the image down, never up, to twice the size that the card shows in readers without support, for sharp images on high-density screens: 1,200 pixels wide for a share, 480 for a link, 240 for a quote. Keep the aspect ratio, and give `width` and `height` as in [The patterns](#the-patterns), at half the copy's pixel size for links and quotes. A publisher may also store several sizes and list them in `srcset`.
- **Format.** Store JPEG or WebP, PNG for images with transparency, and remove metadata such as EXIF and location data. Don't store animated images; take their first frame.
- **Name.** Give the copy a name of its own, e.g. a hash of the original URL and size, so that two cards of the same post share one copy.
- **Fetching.** Fetch the original with the limits in [Security considerations](#security-considerations), and check that it is an image before storing it. If anything fails, the card has no image, which is better than a hotlinked one.
- **Keep it small.** Store only the resized copy, and only as long as the sharing post exists. The card links the original post, where the full image is.
- **Hotlinking** the original URL is allowed when the publisher can't store files, e.g. a feed written by hand, but it gives up all of the above.

### Commentary

Everything in the body outside the cards is the sharing post's own text. For shares and quotes, it should follow the card, as in the designs, and readers show it in the order of the body. A share without commentary has none.

The sharing post may have a title. A pure share usually has none, so that readers show it as a share rather than as an article.

### Where the data comes from

The publisher fills the card when the post is written: from the shared post's feed item if the user shares from a feed, and from the web page if the user shares a page. See [Feed item or page](#feed-item-or-page). Readers with support use the same sources when they refresh a card.

| Card field | Open Graph (`<head>`) | RSS 2.0 (`<channel>` / `<item>`) | Atom 1.0 (`<feed>` / `<entry>`) | JSON Feed 1.1 (root / `items[]`) |
| --- | --- | --- | --- | --- |
| Site name (`p-publication`) | `og:site_name` (fallback: `<title>`, domain) | `<channel><title>` | `<feed><title>` | `title` (top-level) |
| Title (`p-name`) | `og:title` (fallback: `<title>`) | `<item><title>` (optional for titleless microblog posts) | `<entry><title>` | `items[].title` (optional for microblog posts) |
| Summary (`p-summary`) | `og:description` (fallback: `meta[name="description"]`) | `<item><description>` (note: often holds the full HTML body instead of a short summary) | `<entry><summary>` (fallback: truncated `<entry><content>`) | `items[].summary` (fallback: truncated `content_text` or stripped `content_html`) |
| Date (`dt-published`) | `article:published_time` (not available in base OG unless `og:type="article"`; fallback: JSON-LD `datePublished` or `<time>`) | `<item><pubDate>` (RFC 822/2822 format) | `<entry><published>` (ISO 8601 / RFC 3339; optional, fallback: `<entry><updated>`) | `items[].date_published` (RFC 3339; optional, fallback: `date_modified`) |
| Author (`p-author`) | `article:author` (requires `og:type="article"`; often a URL rather than a name; fallback: `meta[name="author"]` or JSON-LD) | `<item><author>` (the spec requires an e-mail address, so it is often omitted) / extension: `<dc:creator>` | `<entry><author><name>` (inherits from `<feed><author><name>` if omitted) | `items[].authors[].name` (v1.1; inherits from top-level `authors[]`; v1.0 used `author.name`) |
| Image (`u-photo`) | `og:image` | Not in core `<item>` spec. Common fallbacks: `<media:content>` / `<media:thumbnail>` (Media RSS), `<enclosure type="image/…">`, or first `<img>` in the HTML body | Not in core `<entry>` spec. Common fallbacks: `<link rel="enclosure" type="image/…">`, `<media:content>`, or first `<img>` in `<content>` (`<feed><logo>` / `<icon>` are feed-level only) | `items[].image` or `items[].banner_image` (optional; fallback: first `<img>` in `content_html`) |
| URL (`u-url` `href`) | `og:url` (fallback: `<link rel="canonical">` or the fetched URL) | `<item><link>` (fallback: `<guid isPermaLink="true">`) | `<entry><link rel="alternate" type="text/html" href="…">` (or `<link>` with no `rel`) | `items[].url` (or `items[].external_url` if you want the target URL on linkblog posts) |
| Item address (`u-url` `data-feed-href`) | — (a page has no item address, see [Feed item or page](#feed-item-or-page)) | feed URL + `#` + `<guid>` | feed URL + `#` + `<id>` | archive URL ([JSON Feed Archives](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Archives.md)) or `feed_url`, + `#` + `items[].id` |
| Feed (`p-publication` `data-feed-href`) | — | the feed's URL | the feed's URL | `feed_url` |

Notes on the table:

- **Summaries** are plain text: strip the tags of HTML sources, and remove [fallback HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Feed-HTML.md#fallback-html) of extensions you support before that, as Fallback HTML requires for excerpts. Shorten them to about 300 characters, at a word boundary, ending with "…". RSS `<description>` often holds the whole post: treat it like content.
- **Author accounts** come from the feed item, as [Mentions finds the author of a reply](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md#replies): the item's `_source.accounts.socialspec` (`<source:account service="socialspec">` in RSS), else the feed's, if the feed has no `submissions`. A page alone gives none. `data-socialspec` is an attribute, not text, so it is not a mention by name in the sense of the Mentions RFC, and the publisher notifies the author only once.
- **Authors** are names. A URL from `article:author` is not a name; use it as the `href` of `p-author` if it is a profile page, and leave the name out if there is none.
- **Site profiles.** For a domain with a site profile ([Site Profiles](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Site-Profiles.md)), its title is a good site name for a page without `og:site_name`.
- **Relative URLs** are made absolute against the page or the item's link, as Feed HTML does.
- **Images** are the source of the copy in [The image](#the-image). Don't take a site's logo or icon as the image of a post; a card without image is better.
- **Feed item first.** When the post is shared from a feed, take the item's data. The publisher may fill gaps from the item's web page, e.g. an `og:image`, but needn't.

### Feed item or page

What a card links depends on where the user shares from:

- **From a feed.** A reader or CMS that supports this RFC shares the item it shows. It has the feed and the item's id, so the card gets the item address as `data-feed-href`, the primary link, and the item's `url` as `href`, the fallback for readers without support. This is the normal case.
- **From a web page.** If the publisher has only a page, e.g. a URL the user pasted or shared from a browser, the card links only the page: `href` and no `data-feed-href`. It doesn't look for the page's feeds or for the item in them. That is not optimal, since readers with support then open the page and not the item, but finding the item behind a page is guesswork that a publisher can't be asked to do.

## Links to feeds and feed items

`data-feed-href` names an item in a feed, or a feed, next to the web page that `href` names. A feed alone is not enough to find a post, so a link to a post always carries the item's id, as the fragment of the URL. It may be used on any `a` in a post body, not only in cards:

```html
<p>As <a href="https://slowweb.example.org/2026/12/rss-moment" data-feed-href="https://slowweb.example.org/feed/feed.000004.json#rss-moment">Mara wrote last week</a>, …</p>
```

- **A post** is named by its **item address**: the feed's URL + `#` + the item's id (JSON Feed `id`, RSS `<guid>`, Atom `<id>`). This is the form of Feed Submissions, the Mentions RFC and JSON Feed Archives, so the same value serves as `inReplyTo` and as the target of a notification, unchanged.
- **The id is percent-encoded** as a URL fragment: every character outside the unreserved characters and `/`, `?`, `:`, `@`, `!`, `$`, `&`, `'`, `(`, `)`, `*`, `+`, `,`, `;` and `=` is written as `%XX` of its UTF-8 bytes, and so is `%` itself. An RSS guid `https://example.com/?p=42` gives `https://example.com/feed.xml#https://example.com/?p=42`, a guid `post 42` gives `…#post%2042`. Readers decode the fragment once and compare it with the ids of the feed's items exactly.
- **A feed** is named by its URL without fragment, e.g. on the site name of a card, to subscribe to. A link to a post must not use that form: without an id, the reader can't find the post.
- **The value** is an absolute `https` URL. The feed's own URL may have a query, but no fragment of its own; the fragment is always the id.
- **Archives.** An item address in a JSON Feed archive is preferred, because it never changes. The feed file's URL + `#id` is fine too, and is all that feeds without archives have.
- **`href` stays the web page.** Readers without support open it as usual. A feed item without a web page has its item address in both attributes.
- **Readers with support** open the item in the reader itself: they fetch the feed, find the item as Feed Submissions does (following `next_url` or archives where needed), and show it like any post, with its comments, actions and reactions. If that fails, they open `href`. A link to a feed lets them show the feed and offer to subscribe.

### Writing links in Markdown

Markdown links have one address, and no place for `data-feed-href`. In an editor that takes Markdown, the author therefore writes the address of the post or feed as the link's target, and the publisher finds the web page:

```markdown
As [Mara wrote last week](https://slowweb.example.org/feed.json#rss-moment) on [her blog](https://slowweb.example.org/feed.json), …
```

This is a form for writing, not for publishing: in a reader that gets this Markdown, the link would open the raw feed. When it saves or publishes the post, the publisher:

- **Looks the address up.** It reads the feed, and finds the item if the address has an id. It only needs to do so for `https` addresses that look like a feed's, e.g. with a path that ends in `.json` or `.xml` or contains `/feed/`, and should limit the number of lookups per post.
- **Writes both addresses into the HTML**: the web page of the item, or the home page of the feed, in `href`, and the address in `data-feed-href`. Without a web page, both have the address.
- **Publishes no Markdown with the post**, neither `_source.markdown` nor `<source:markdown>`. Readers prefer Markdown to HTML, and would lose the address in the feed.
- **Leaves the link as it is** if the address can't be read, is no feed, or the feed doesn't have the item. It should tell the author, because the link then leads to the raw feed.

Where only Markdown can be published, or the target doesn't accept `data-feed-href`, as in the text of comments and group posts ([Comment HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Comment-HTML.md)), the publisher replaces the address in the Markdown with the web page. The link then works everywhere, but no longer names the feed item.

To edit a published post, an editor turns its HTML back into Markdown, with the value of `data-feed-href` as the target of each link that has one. It keeps the web pages it found in `href`, so that saving the post again doesn't lose a link whose feed can't be read anymore.

## `inReplyTo`

In the author's own feed, a post with a share or quote card replies to the shared post: it has `inReplyTo`: `<source:inReplyTo>` of the [source namespace](https://source.scripting.com/) in RSS, `_source.inReplyTo` in JSON Feed ([JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md)), `<thr:in-reply-to>` in Atom, with the same post as the card.

```json
"_source": {
  "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
  "inReplyTo": {
    "value": "https://slowweb.example.org/feed.json#rss-moment",
    "feedUrl": "https://slowweb.example.org/feed.json",
    "feedTitle": "The Slow Web Journal"
  }
}
```

- **The value** is the card's item address (`data-feed-href` of `u-url`), with `feedUrl` and `feedTitle` as Feed Submissions describes. If the shared post is only a page, the value is the page's URL (`href` of `u-url`), as the source namespace allows, without `feedUrl`.
- **One post.** `inReplyTo` names exactly one post, and this RFC keeps it that way: a post shares or quotes one post. A post with cards of several posts has `inReplyTo` for the first share or quote card; for the others, the cards act as links.
- **Links** set no `inReplyTo`. A link card doesn't make a post a reply.
- **Optional.** `inReplyTo` is recommended, not required: the card alone says what is shared, and receivers recognize a share by its card.
- **Not in comments and group posts.** submissions don't use `inReplyTo` for the shared post: there it names the Feed Submissions target, the post commented on or the group. See [Comments and group posts](#comments-and-group-posts).
- **Why.** `inReplyTo` makes the relation visible to every reader that knows `source:inReplyTo` or its JSON form, also without this RFC, and to receivers of mentions, which can then verify a share or a quote as a reply. Readers can also group the shares of a post with its replies.

**Replies are shares.** A reply in its author's own feed is a share with a comment: it starts with a share card of the answered post, and its `inReplyTo` names that post ([JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md) "Replies in readers without `inReplyTo`"). The card tells readers without `inReplyTo` what the post answers. A quote names the post too and needs no share card besides.

Readers that support this RFC don't show their own "In reply to …" line when a share or quote card names the post that `inReplyTo` names. A reader that supports `source:inReplyTo` but not this RFC shows both, which is harmless.

## Notifying the author

The publisher of the sharing post tells the author of every shared, quoted and linked post, once the sharing post is published. That includes **plain links**, without a card, as classic Webmention senders do for every link: a link with `data-feed-href` is notified like a link card, and a link without one through the page (way 2). Publishers may skip links that don't lead to a post, such as home pages, and links to their own site.

It sends one notification per linked post, and chooses the first way that works:

1. **Mentions, to the feed's or the author's endpoint.** If the card or link has an item address, the publisher reads the item's feed, unless it has a current copy, e.g. from the moment the user shared from it:
   - If the feed declares a mention endpoint (`_mentions`, or an `atom:link` with the relation `https://bigwide.net/ns/mention` in RSS, see [Mentions, In the feed](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md#in-the-feed)), the publisher sends the mention there. This works for feeds on any domain, also without `host-meta.json`.
   - Otherwise, it takes the author's account from the card's `data-socialspec`, or finds the item's author as [Mentions describes for replies](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md#replies): the item's own account, else the feed's if the feed has no `submissions`. If the account's domain has a mention endpoint in its `host-meta.json`, the publisher sends the mention there. This reaches the person, wherever they publish.
2. **Webmention, to the page.** Otherwise, it discovers the Webmention endpoint of the card's web page (`href` of `u-url`) as the [Webmention spec](https://www.w3.org/TR/webmention/#sender-discovers-receiver-webmention-endpoint) describes, with the HTTP `Link` header or a `link` or `a` element with `rel="webmention"`, and sends a classic webmention there. Many blogs accept them, e.g. WordPress with its Webmention plugin, and sites that use webmention.io.
3. **Otherwise**, nobody can be told, and the publisher sends nothing.

| Way | Endpoint | `source` | `target` |
| --- | --- | --- | --- |
| The Mentions RFC | the mention endpoint of the item's feed, else the `https://bigwide.net/ns/mention` link in the author's `host-meta.json` | the sharing post's item address | the item address of the card or link |
| Webmention | the page's `rel="webmention"` endpoint | the sharing post's web page; if it has none, its item address | the web page of the card or link |

- **Never the feed's submission endpoint.** A feed with Feed Submissions `submissions` also announces its endpoint as `rel="webmention"`. Publishers don't send notifications there: a webmention whose source replies to an item of that feed is a submission, and the server would republish the share as a comment. Page discovery (way 2) may find the same endpoint, e.g. on the page of a group post; publishers skip an endpoint that equals the `submissions` `url` of the shared post's feed.
- **Sources for Webmention.** Classic receivers expect an HTML page with a link to the target, and the card's `u-url` is that link. Receivers that parse microformats, as IndieWeb sites do, find `u-repost-of` and `u-quotation-of` in the page and show the share as a repost or a quote, if the page marks the post as an [`h-entry`](https://microformats.org/wiki/h-entry) with the body in `e-content`. Publishers whose posts have pages should mark them up this way.
- **Mentions rules apply** to both ways: the publisher sends asynchronously, after the post is visible; doesn't notify the sharing post's own author, e.g. for a link to their own older post; notifies each author at most once per sharing post, also over edits; and sends to at most about 20 authors per post, counting the mentions by name of the Mentions RFC too.
- **Precedence.** If the post also names the author with a handle, or replies to them in another way, the author gets one notification: a share or quote, else a link, else a mention by name.
- **Shares and quotes with `inReplyTo`** are also replies in Mentions' sense: the target equals the `inReplyTo` value, and receivers that know the Mentions RFC but not this RFC verify and show them as replies.
- **`data-socialspec` is a claim** of the sharing post. The receiver still checks that the target is the owner's item, so a wrong account only sends a notification that fails verification.
- **Edits and deletes** follow the Mentions RFC: notifying again is optional.

### Telling webmentions apart

A webmention has only `source` and `target`. What it means follows from two things, in this order:

1. **The endpoint says what is wanted.**

   | Endpoint | Found in | Receives | Result |
   | --- | --- | --- | --- |
   | Submission endpoint | `_submissions.url`, `rm:submissions` of the target feed | Submissions only | Republished: a post, comment or reaction |
   | mention endpoint | `_mentions` of the target feed (`atom:link rel="https://bigwide.net/ns/mention"` in RSS), or `https://bigwide.net/ns/mention` in the owner's `host-meta.json` | Notifications only | An inbox entry; nothing is published |
   | Page Webmention endpoint | `rel="webmention"` of an HTML page | Classic webmentions | Up to the site |

   Publishers never send share, quote or link notifications to a submission endpoint, and Mentions senders never send mentions there. A mention endpoint, in `host-meta.json` or in a feed, must not be the submission endpoint of any of the domain's feeds (Mentions), so the two never meet.

2. **The target and the source say which kind.**
   - **At a submission endpoint**: a target without fragment is a new post in a group, a target with `#id` a comment, and a single emoji a reaction. A comment may contain a card, e.g. one that quotes the post it answers. It is still a comment: the endpoint decides.
   - **At a mention endpoint**: a domain's root as target is a mention by name. For an item address, a link to the target in the source with `data-feed-href` makes it a share, quote or link, by the card; otherwise an `inReplyTo` equal to the target makes it a reply. See [Receiving](#receiving).
   - **At a page endpoint**: microformats in the source page, if the receiver reads them: `u-repost-of`, `u-quotation-of`, `u-in-reply-to`, otherwise a plain mention.

The kind always comes from the verified source, never from the request. A sender can't make a comment out of a share, or the other way around, by adding a parameter.

### Receiving

A Mentions receiver that supports this RFC verifies a mention whose target is an item address (with a fragment) as follows:

1. **The target is the owner's item**, as for [replies in Mentions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md#verifying-a-reply).
2. **The source links to the target**: an `a` in the source item's HTML content has a `data-feed-href` equal to the target, in a card (an element with `sharing-card`, as its `u-url`) or in the text. As in Feed Submissions, the RSS and JSON forms of a feed count as the same, an address in an archive equals the same id in the feed file, and fragments are compared after decoding.
3. **The kind** is the card's: `share` for `u-repost-of`, `quote` for `u-quotation-of`, `link` for a link card or a plain link. If the source links to the target several times, a share or quote wins.

If the source has no such link, the receiver verifies the mention as the Mentions RFC does: an `inReplyTo` equal to the target makes it a reply.

The receiver delivers the mention to the owner's inbox ([PUPS Inbox](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Inbox.md)) in the category `mentions`, with the `_inbox.type` of the kind:

| `_inbox.type` | The reader shows, e.g. |
| --- | --- |
| `share` | *Tim Jansen shared your post "Why RSS readers are having a moment"*, with the commentary. |
| `quote` | *Tim Jansen quoted your post …*, with the quoted text and the commentary. |
| `link` | *Tim Jansen linked to your post …* in *Reading notes, week 50*, with the text around the card. |

Readers that don't know these types show the items as ordinary feed items, as PUPS Inbox requires. A receiver that doesn't support this RFC records shares and quotes as `reply`, which is a fine fallback, and drops links, which fail its verification.

### Share counts

The publisher of a post may show how often it was shared, as the item's **`_shares`**:

```json
{
  "id": "rss-moment",
  "title": "Why RSS readers are having a moment",
  "_shares": { "count": 12 }
}
```

In RSS, `<rm:shares count="12"/>` in the item (`rm:` = `https://rssmention.bigwide.net/`).

- **What counts.** The count is the number of **non-comment webmentions** of the post: the verified shares, quotes and links, through mentions or through webmentions to the post's page. Comments and other submissions don't count, and neither do replies and mentions by name. Shares, quotes and links count alike.
- **Once per source.** Receivers keep one webmention per source and target (the Mentions RFC, Webmention), so each sharing post counts once. A webmention that no longer verifies, e.g. after the sharing post was deleted and the sender notified again, removes it from the count.
- **Who counts.** The receivers of the post's notifications: the Mentions receiver that the post's feed or the author's domain names, and the Webmention endpoint of the post's page. The system that writes the feed takes the count from them, e.g. when they are parts of the same PUPS server or blog engine, and writes it into the item.
- **A snapshot**, like the comment counts of JSON Feed Source and [reactions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md#reactions): written when it changes, and a hint for readers, not a promise. An item without shares has no `_shares`. Readers ignore values that are neither integers of at least 0 nor capped counts.
- **Capped.** A publisher may stop counting at a limit, as [Feed Submissions describes for all counts](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md#capped-counts): `"_shares": { "count": "100+" }`, `<rm:shares count="100+"/>`. Once it has reached the limit, its receivers may stop accepting notifications for that post, and the count stays `N+`, also when sharing posts are deleted later.
- **Posts in other feeds.** When the server only receives the notifications for a post that lives in a feed it doesn't write, e.g. a Feed Submissions server that hosts a blog's comments, it puts the count on the **comment feed of the post**, as a feed-level `_shares`, or `<rm:shares>` in the channel, as [reactions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md#reactions-to-posts-in-other-feeds) do.
- **Not who shared.** The feed publishes only the number. The sharing posts are public anyway, and the owner sees them in their inbox.

Readers show the count with the post's other counts, e.g. *12 shares* next to *2 comments*.

## How readers show cards

A reader **supports this RFC** (the extension name, as in [Fallback HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Feed-HTML.md#fallback-html), is **`sharing`**) when it shows the cards of a post as cards of their own, from the fields above, instead of the card's HTML. Such a reader:

- **Keeps the classes** of this RFC through sanitization, as [Feed HTML allows](https://github.com/bigwide-net/RFCs/blob/main/HTML/Feed-HTML.md#classes-and-data-attributes) for the extensions a reader supports: `sharing-card`, `h-cite`, `u-repost-of`, `u-quotation-of`, `u-url`, `p-name`, `p-summary`, `e-content`, `u-photo`, `p-publication`, `p-author`, `h-card` and `dt-published`, and the attributes `data-socialspec` on `p-author` and `data-feed-href` on `a` elements. It keeps them only on an element with `sharing-card` and within it, except `data-feed-href`, which it keeps on every link.
- **Replaces each card** with its own rendering of the card, where the card is in the body. An element is a card only with both `sharing-card` and `h-cite`, and a `u-url` with an `http(s)` `href`; otherwise the reader shows its HTML as usual.
- **Opens the shared post** on a click: from its item address, in the reader, if it has one and the reader can load it; otherwise the web page.
- **Doesn't show an "In reply to" line** for a post whose `inReplyTo` names the post of one of its share or quote cards.

The designs below show one way to render the three kinds, with and without image. They are recommendations, not requirements: each reader draws cards in its own style.

| | With image | Without image |
| --- | --- | --- |
| **Share**: the card first, large, with the image on top and the summary clamped to two lines; the commentary below. | ![A post by Tim Jansen: a large card with an article image, then "The Slow Web Journal · Mara Lindqvist · Dec 9", the title "Why RSS readers are having a moment" and a two-line summary; below the card, Tim's comment.](../diagrams/sharing-share.png) | ![The same share without image: a text-only card with source line, title and summary, and Tim's comment below.](../diagrams/sharing-share-no-image.png) |
| **Quote**: the quoted text is the hero, with a quotation mark; the source is a compact footer with a thumbnail, title, site, author and date, and an arrow to open it. | ![A post by Tim Jansen: a gray box with a large quotation mark and the quoted passage, a footer with a small thumbnail, the title and "The Slow Web Journal · Mara Lindqvist · Dec 9"; below it, Tim's comment.](../diagrams/sharing-quote.png) | ![The same quote with a footer without thumbnail.](../diagrams/sharing-quote-no-image.png) |
| **Link**: a compact card in the flow of the text, with a thumbnail on the left and the domain of the web page at the bottom. | ![A post "Reading notes, week 50" by Two Waves Announcements: a paragraph, a horizontal card with an image on the left and source line, title, summary and "slowwebjournal.com" on the right, and another paragraph.](../diagrams/sharing-link.png) | ![The same post with a text-only link card.](../diagrams/sharing-link-no-image.png) |

Recommendations for rendering:

- **Clamp, don't cut.** Show the summary in two or three lines and the title in two, with an ellipsis.
- **The domain** of the web page, as in the link card, tells the user where a click leads. Derive it from `href`; the card has no field for it.
- **Dates** in the reader's format and the user's time zone, from `datetime`.
- **Images** cropped to the card's layout: wide on top of a share, square as a thumbnail. Load them as any image in a post.
- **Excerpts.** In excerpts, notifications and search, a card counts as its title, or its summary if it has none; a quote card as its quoted text.

Readers without support need to do nothing. They show the card's HTML like any other.

## Comments and group posts

This RFC extends [Comment HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Comment-HTML.md#extensions) with the feature **`allowCards`**, so that comments and group posts submitted with Feed Submissions can share, quote and link too. Where a server turns it on, its rules override Comment HTML's for cards; everywhere else, Comment HTML applies unchanged.

**Announcing.** The server announces the feature like every Comment HTML feature, as a boolean rule in `_submissions.policies` (`<rm:policies allowCards="true">` in RSS), separately for posts and comments. A missing rule is off, and clients then send no cards: Comment HTML would reject their `div`, `span` and `time` elements.

**What it allows.** With `allowCards`, a submission may contain cards in the patterns of [The patterns](#the-patterns), at the top level of the content, and nothing else that Comment HTML doesn't allow:

| Element | Allowed in a card | Attributes |
| --- | --- | --- |
| `blockquote` | The card itself | `class` (`sharing-card` and `h-cite`, optionally `u-repost-of` or `u-quotation-of`), `cite` |
| `p` | Source line, title, summary | `class` (`p-summary`) |
| `div` | The quoted text of a quote | `class` (`e-content`) |
| `a` | Title, site, author | `href`, `class` (`u-url`, `p-name`, `p-publication`, `p-author`, `h-card`), `data-feed-href`, `data-socialspec` |
| `span` | Site, author | `class` (`p-publication`, `p-author`), `data-socialspec` |
| `time` | Date | `class` (`dt-published`), `datetime` |
| `img` | Image | `src`, `alt`, `width`, `height`, `class` (`u-photo`) |
| `strong` | Around the title | — |

- **Self-contained.** The feature allows these elements and attributes inside cards only, whether or not `allowLinks`, `allowImages`, `allowQuote` or `allowStyle` are on. The quoted text of a quote card may contain `p`, `br`, and the elements of the features that are on.
- **Strict.** The server checks cards as strictly as the rest of Comment HTML: a card that breaks the pattern, a class that is not listed, a `data-feed-href` that is not an `https` URL, or an element outside a card that Comment HTML doesn't allow rejects the submission. Other attributes are removed, as Comment HTML does.
- **URLs and lengths.** The URL rules of Comment HTML apply to `href`, `src`, `cite` and `data-feed-href`. Link texts in cards may be up to 300 characters, for long titles. For `maxLength` and `minLength`, a card counts with its visible text only, not with its markup, so cards don't use up the author's length.
- **HTML only.** Comment Markdown has no syntax for cards. A client that submits a card sends HTML and no `markdown`, because Comment HTML servers use the Markdown when there is any.
- **No `inReplyTo` for the shared post.** A submission's `inReplyTo` is its Feed Submissions target. Comments and group posts therefore don't use it for sharing: the card alone says what is shared, and readers and receivers recognize the share by it.
- **Notifications.** As for mentions by name ([Mentions, Who sends](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md#who-sends)), the Feed Submissions server notifies the authors of the cards' posts once it has republished the submission, with the republished item as `source`, not the author's system. The target is the card's item address, and the receiver classifies the mention by the card: a share in a group arrives as a `share`.
- **Images.** The client stores the card image on the author's host, as in [The image](#the-image), before it submits. The server republishes its URL as it is.

A server without the feature rejects cards, because Comment HTML doesn't allow their `span`, `time` and `div` elements. Clients therefore send cards only to servers that announce `allowCards`.

## In RSS and Atom

Cards are the same HTML in every format: in `content_html` in JSON Feed, in `<content:encoded>` and `<description>` in RSS, and in `<content type="html">` in Atom. Only `inReplyTo` differs: `<source:inReplyTo>` in RSS, `_source.inReplyTo` in JSON Feed, `<thr:in-reply-to>` in Atom.

- **Plain text** has no cards. A publisher that also writes `content_text` puts the card there as a line with the title and the URL. It doesn't write `_source.markdown` or `<source:markdown>` for posts with cards, because readers prefer Markdown (the source namespace, JSON Feed Source), and Markdown can't carry a card.
- **Links with `data-feed-href`** are only in the HTML, too. A post that has one is published without `_source.markdown` or `<source:markdown>`, for the same reason (see [Writing links in Markdown](#writing-links-in-markdown)).
- **`external_url`.** In JSON Feed, a pure share may set `external_url` to the web page of the shared post, the field that JSON Feed has for linkblogs. Readers then open the shared post from it, even without support for this RFC.

## Security considerations

- **A card is the sharing author's claim.** Anyone can write a card with any title, summary, author and quote, and put a real URL on it. Readers must not present card data as verified. A reader may verify it, by loading the item at the card's item address, comparing its title and author, and checking that the quoted text occurs in it; it may then show the real data, or mark a card that doesn't match.
- **Two URLs.** `href` and `data-feed-href` may name different posts. A reader that opens the item address shows the item's own feed and host, not the card's claims, so the user sees what was opened.
- **Fetching.** Loading a card's item address, to open or verify it, tells the shared post's host that someone reads it. Readers do it when the user opens the card, or through their own server, not for every card they render. Publishers fetch pages, feeds and images with the limits of the Mentions RFC: HTTPS where possible, no private addresses, few redirects, small responses (a few megabytes for images). Readers load card images from the publisher's copy, so rendering a card contacts nobody but the sharer's host.
- **Sanitizing.** Cards are sanitized as any Feed HTML, before the reader takes data from them: URLs follow the scheme rules of Feed HTML, `data-feed-href` must be `https`, and text fields are text.
- **Notification spam.** Cards and links notify authors, so a post with many links notifies many people. The limit of about 20 per post, the one notification per author and post, and receivers' rate limits apply as in the Mentions RFC. Share counts can be inflated with fake sharing posts, like any count of webmentions; receivers may count only sources they trust, e.g. with a socialspec account.

## Notes for publishers

- Fill cards from the feed item when the user shares from a feed, with its item address in `data-feed-href`. When you only have a web page, link only the page; don't search for its feed.
- Download, resize and store the card image on your own host instead of linking the original.
- Write the patterns exactly, with optional fields left out cleanly. Test them in a reader without support.
- Set `inReplyTo` for shares and quotes in your own feed, not in comments and group posts. A reply in your own feed is a share: start it with a share card of the answered post.
- Give the author's account in `data-socialspec` when you know it.
- Let authors link to posts and feeds in Markdown by their address in the feed, and publish such posts as HTML, without Markdown.
- Notify the authors of cards and plain links, first through the Mentions RFC (the endpoint the shared post's feed declares, else the one in its author's `host-meta.json`), otherwise through the page's Webmention endpoint, never through a submission endpoint.
- Mark up post pages as `h-entry`, so that IndieWeb receivers recognize shares and quotes.
- A card is a snapshot. Don't update it when the original changes, except to fix your own mistakes.
- Share and quote only in text feeds, not in card feeds ([Card Feeds](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Card-Feeds.md)), which don't support shares yet. Posts of card feeds can be shared like any other.

## Notes for readers

- Recognize cards by `sharing-card` together with `h-cite` and a `u-url`, take the fields as plain text, and draw your own card in place of the HTML.
- Treat card data as unverified. Verify or refresh it only when the user opens a card, or through your server.
- Open item addresses in the reader, and fall back to the web page.
- Keep `data-feed-href` on all links, and open linked feed items in the reader.
- Don't show "In reply to …" for shares and quotes when the card names the same post.
- Show `_shares` counts with the post.
- Show inbox items of the types `share`, `quote` and `link` as in [Receiving](#receiving).

## Example

Tim shares Mara's post with a comment, in his JSON feed. Mara's post is the item `rss-moment` of `https://slowweb.example.org/feed.json`, and Mara's account is `@mara.example.net`.

```json
{
  "version": "https://jsonfeed.org/version/1.1",
  "title": "Tim Jansen",
  "home_page_url": "https://tim.example.com/",
  "feed_url": "https://tim.example.com/feed.json",
  "_source": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
    "accounts": { "socialspec": "@tim.example.com" }
  },
  "items": [{
    "id": "s-7Hq2Lx",
    "url": "https://tim.example.com/posts/s-7Hq2Lx",
    "date_published": "2026-12-14T10:12:00Z",
    "content_html": "<blockquote class=\"sharing-card h-cite u-repost-of\" cite=\"https://slowweb.example.org/2026/12/rss-moment\"><img class=\"u-photo\" src=\"https://tim.example.com/cards/rss-moment-1200.jpg\" alt=\"\" width=\"1200\" height=\"630\"><p><a class=\"p-publication\" href=\"https://slowweb.example.org/\" data-feed-href=\"https://slowweb.example.org/feed.json\">The Slow Web Journal</a> · <a class=\"p-author h-card\" href=\"https://mara.example.net/\" data-socialspec=\"@mara.example.net\">Mara Lindqvist</a> · <time class=\"dt-published\" datetime=\"2026-12-09T08:00:00Z\">Dec 9, 2026</time></p><p><strong><a class=\"u-url p-name\" href=\"https://slowweb.example.org/2026/12/rss-moment\" data-feed-href=\"https://slowweb.example.org/feed.json#rss-moment\">Why RSS readers are having a moment</a></strong></p><p class=\"p-summary\">Algorithmic feeds are losing trust, and a quiet generation of readers is going back to subscriptions they control.</p></blockquote><p>Good overview. The section on how people organise hundreds of feeds matches what we see every day.</p>",
    "content_text": "Shared: Why RSS readers are having a moment (The Slow Web Journal) https://slowweb.example.org/2026/12/rss-moment\n\nGood overview. The section on how people organise hundreds of feeds matches what we see every day.",
    "external_url": "https://slowweb.example.org/2026/12/rss-moment",
    "_source": {
      "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
      "inReplyTo": {
        "value": "https://slowweb.example.org/feed.json#rss-moment",
        "feedUrl": "https://slowweb.example.org/feed.json",
        "feedTitle": "The Slow Web Journal"
      }
    }
  }]
}
```

1. **Readers without support** show Tim's post as a quote with Mara's image, the line *The Slow Web Journal · Mara Lindqvist · Dec 9, 2026*, the linked title and the summary, followed by Tim's comment. Readers that know `source:inReplyTo` add *In reply to The Slow Web Journal*.
2. **Readers with support** show the share card of the design above, and open Mara's post from `feed.json#rss-moment` in the reader when the user taps it.
3. **Notification.** Tim's publisher has `https://slowweb.example.org/feed.json` from when Tim shared from it. If the feed declared a mention endpoint in `_mentions`, the publisher would send the mention there. It declares none, so the publisher finds the item `rss-moment` with `"accounts": { "socialspec": "@mara.example.net" }`, and the mention endpoint in `https://mara.example.net/.well-known/host-meta.json`. It sends:

   ```
   source=https://tim.example.com/feed.json#s-7Hq2Lx
   target=https://slowweb.example.org/feed.json#rss-moment
   ```

4. **Receiving.** Mara's receiver fetches Tim's feed, finds the share card of the target in the item, checks that `rss-moment` is Mara's item, and adds an item of the type `share` to her inbox: *Tim Jansen shared your post "Why RSS readers are having a moment"*.

If the Slow Web Journal had no feed item for the post, the card would have no `data-feed-href`, `inReplyTo` would be the page's URL, and Tim's publisher would send a classic webmention to the endpoint that the page announces, with `source=https://tim.example.com/posts/s-7Hq2Lx` and `target=https://slowweb.example.org/2026/12/rss-moment`.

## Conformance

**Publishers**

- Write cards in the patterns of [Cards](#cards): a `blockquote` with `sharing-card` and `h-cite`, a `u-url` link to the web page, the item address in `data-feed-href` when known, and the optional fields left out cleanly.
- Should store a resized copy of the card image on their own host, and link it in `u-photo`.
- Mark shares with `u-repost-of`, quotes with `u-quotation-of` and an `e-content`; links with neither.
- Should give posts in their own feed with a share or quote card `inReplyTo` for the same post, and write replies in their own feed as shares with a comment; don't use `inReplyTo` for sharing in submissions.
- Don't publish `_source.markdown` or `<source:markdown>` for posts with cards or with links that have `data-feed-href`.
- Notify the author of each linked post, with or without a card, once, through the Mentions RFC if the post is a feed item whose feed or author has a mention endpoint (the feed's first), else through the page's Webmention endpoint; never through a submission endpoint. Follow Mentions' rules for timing, limits and self-mentions.

**Readers that support this RFC**

- Keep this RFC's classes and `data-socialspec` within cards and `data-feed-href` on links, and render cards from their fields, as plain text, in place of their HTML.
- Open item addresses in the reader where possible, else the web page.
- Don't show a separate "In reply to" line when a share or quote card names the `inReplyTo` post.
- Treat card data as unverified.

**Feed Submissions servers with `allowCards`**

- Check cards in submissions as in [Comments and group posts](#comments-and-group-posts), and notify the cards' authors after republishing.

**Mentions receivers that support this RFC**

- Verify item-address targets also by a link in the source with the target as `data-feed-href`, and deliver them with the `_inbox.type` `share`, `quote` or `link`.
- May count verified shares, quotes and links per post, for the publisher's `_shares`.

## License

This RFC is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
