# RFC: Site Profiles - What a Domain Says About Itself in host-meta.json

Dec 11, 2026 · @timjansen.id

Latest version on GitHub: [Site-Profiles.md](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Site-Profiles.md) · [Change history](https://github.com/bigwide-net/RFCs/commits/main/Identity-and-Access/Site-Profiles.md)

> [!WARNING]
> **The site profile will change.** It will move to an upcoming [SocialSpec](https://socialspec.org) specification for metadata. At the very least, the property names (`https://bigwide.net/ns/…`) will be different; other parts of the format or the location may change too. If you implement this RFC now, expect to update your code and your `host-meta.json`. See [Relation to SocialSpec](#relation-to-socialspec).

## Summary

A domain describes itself in its `/.well-known/host-meta.json`: what kind of site it is, its name, title, one-line summary, colors, images, its feeds, its pages and its links. Feed readers, social apps and web pages that render the domain read the file to show a profile of the domain before they have read anything else. A forum can list all of its boards there, and a blog its feeds.

```json
{
  "properties": {
    "https://bigwide.net/ns/profile-type": "forum",
    "https://bigwide.net/ns/title": "Two Waves Forum",
    "https://bigwide.net/ns/summary": "Discussions about RSS, podcasts and open social networks",
    "https://bigwide.net/ns/avatar": "https://discuss.example.org/icon.png"
  },
  "links": [
    { "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json", "href": "https://discuss.example.org/groups/rss/posts.json",
      "titles": { "default": "RSS Discussion" },
      "properties": { "https://bigwide.net/ns/posting": "open", "https://bigwide.net/ns/posting-via": "feed-submissions" } }
  ]
}
```

This RFC collects the profile fields that earlier RFCs introduced one by one, and is their owner now: the **site properties** (first in [PUPS](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS.md)), the **feed links** ([PUPS Feeds](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Feeds.md)) with their link properties for access ([Restricted Feeds](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md#announcing-a-feed)), posting ([Feed Submissions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md)) and card feeds ([Card Feeds](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Card-Feeds.md)), and the **pages** (PUPS). It adds the **profile type**, whether the domain is a person, a publication, an organization, a forum or an app, and the **links**: named links to web pages and to the profiles of other domains. It also says how a profile [moves to another domain](#moving-to-another-domain), even if the old one is lost.

Nothing here depends on PUPS. Any site can serve the file, e.g. as a static file next to its pages. How a PUPS server lets apps change the file, and which of its paths a property belongs to, stays in PUPS.

It has two audiences:

- **Site owners and the software that runs sites** (blogs, forums, static site generators, PUPS servers): serve a `host-meta.json` with the properties and links that apply.
- **Readers and apps** that show profiles: read the file, and show what it says, with the fallbacks below.

## Relation to SocialSpec

[SocialSpec](https://socialspec.org) describes a person or a site with files in `/.well-known/`, such as their profile ([AboutSpec](https://aboutspec.org), `about.md`), the people they follow ([FollowSpec](https://followspec.org)) and their contact details ([ContactSpec](https://contactspec.org)). The properties of this RFC add what those files don't have: what kind of site it is, images, colors, and the list of the domain's feeds and pages.

An upcoming SocialSpec specification will define metadata for sites. This RFC will change to use it: at the very least, the property names will be replaced by those of SocialSpec. How long readers should accept both is [still open](#open-questions).

## The file

- **Location.** `https://<host>/.well-known/host-meta.json`, the JSON form of host-meta ([RFC 6415](https://www.rfc-editor.org/rfc/rfc6415)), a JRD ([RFC 7033](https://www.rfc-editor.org/rfc/rfc7033)). Readers never request the XML form. The file must be served on the domain itself; the files it links to may be anywhere.
- **Fetching.** Readers normalize the domain to `https://<host>/` (lowercase, IDNs in ASCII form, no port, path, query or fragment), use HTTPS only, and follow at most 3 redirects, only to HTTPS URLs. They ask for `application/json` (and may accept `application/jrd+json`).
- **CORS.** The file is served with `Access-Control-Allow-Origin: *`, so that readers in a browser can read it. It carries nothing private.
- **Other content.** The file may hold other links and properties, e.g. the PUPS link of PUPS or the mention endpoint of [Mentions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md). Readers ignore what they don't know.
- **Caching.** Readers may cache the file, e.g. for a day, and should honor `ETag` and `Cache-Control`.

## Site properties

The top-level properties that describe the site. All are optional and single-valued, and all values are strings. A reader falls back to its own defaults where one is missing, never to guesses.

| Property | Value |
| --- | --- |
| `https://bigwide.net/ns/profile-type` | What kind of site it is: `person`, `publication`, `organization`, `forum` or `app`. See [Profile types](#profile-types). |
| `https://bigwide.net/ns/name` | The owner's name, e.g. `Tim Jansen` |
| `https://bigwide.net/ns/title` | The site's title, if it isn't the owner's name, e.g. `Tim's Notes` or `Two Waves Forum` |
| `https://bigwide.net/ns/summary` | One line about the site or its owner |
| `https://bigwide.net/ns/theme-color` | The site's accent color, a CSS color, e.g. `#b0412e` |
| `https://bigwide.net/ns/language` | The site's main language, a BCP 47 tag, e.g. `en` |
| `https://bigwide.net/ns/avatar` | URL of a square image, at least 400 × 400 pixels |
| `https://bigwide.net/ns/avatar-shape` | How readers show the avatar: `circle`, `rounded` or `square`. See [Avatar shape](#avatar-shape). |
| `https://bigwide.net/ns/banner` | URL of a wide image, 5:1, at least 2500 × 500 pixels |
| `https://bigwide.net/ns/redirect-profile` | The domain that the profile has moved to, as an origin, e.g. `https://newblog.example/`. See [Moving to another domain](#moving-to-another-domain). |

- **Name and title.** A reader shows the title as the profile's name where there is one, else the name, else the domain.
- **URLs** are absolute `https` URLs.
- **Avatar shape.** See [below](#avatar-shape).
- **The SocialSpec files come first.** A profile's text, contact details and the people it follows stay in the SocialSpec files; these properties only add what those files don't have.

## Avatar shape

The property `https://bigwide.net/ns/avatar-shape` says how readers show the avatar, so that it looks as the site meant, e.g. a round photo, or a logo that brings its own shape.

| Value | Readers show the avatar | For |
| --- | --- | --- |
| `circle` | cut to a circle, the largest that fits into the square | Photos of people |
| `rounded` | as a square with rounded corners, a radius of about 18 % of its width. The default. | Most images |
| `square` | as it is: neither rounded nor cut, and without a frame, border or background of the reader's own, so that transparent parts stay transparent | Logos and icons with a shape of their own on a transparent background |

- **Default.** Without the property, or with a value the reader doesn't know, the avatar is `rounded`. Values are lowercase; readers compare them without regard to case.
- **The image stays square.** The property changes only how the avatar is shown. The image itself is the same square in all three cases, so a reader that shows avatars in one shape only can still show it, e.g. in a list of feeds.
- **Leave room.** With `circle` and `rounded`, readers cut off the corners: what matters is within the circle that fits into the square. A square logo leaves a transparent border around it, about a fifth of its width on each side, or uses `square`.
- **Transparency.** Readers may put their own background behind a `circle` or `rounded` avatar, e.g. the page's color, so that it stands out from a banner. Behind a `square` avatar they don't: what is behind it shows through its transparent parts, e.g. the banner.
- **Without an avatar,** the property means nothing.

## Profile types

The property `https://bigwide.net/ns/profile-type` says what kind of site the domain is, so that readers can describe and show it accordingly, e.g. "Forum" instead of "Profile" in a search result.

| Value | Meaning | Examples |
| --- | --- | --- |
| `person` | An individual. The default. | A personal site or blog |
| `publication` | A site that represents a publication. | A magazine, a newspaper, a blog that isn't about its author, a podcast |
| `organization` | A commercial or non-commercial organization or company. | A company, a club, a non-profit |
| `forum` | A place with discussion boards. | A forum whose boards are [Feed Submissions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md) groups |
| `app` | A site that represents an application. | A feed reader, a directory, a web service |

- **Default.** Without the property, the site is a `person`.
- **Unknown values.** Values are lowercase. A reader compares them without regard to case and treats a value it doesn't know like `person`, so that new types can be added later.
- **One type.** A site has one type. A blog of a company is an `organization`; a site of a person that also hosts a forum is a `person`, and the forum is on a host of its own.
- **Only a description.** The type changes how a reader describes the site, not what it does with it: every type can have feeds, pages and groups.

## Feeds

A link with the relation `https://bigwide.net/ns/feed` registers a feed of the site, so that readers can list a domain's feeds without fetching each one. A site that has no directory listing, such as a PUPS server, has no other way to say which feeds it has.

```json
{ "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json", "href": "https://tim.example.com/feed/photos.json", "titles": { "default": "Photos" } }
```

- **Several feeds.** The relation is not single-valued: a domain can have any number of feeds, in the order of their links ([RFC 7033](https://www.rfc-editor.org/rfc/rfc7033#section-4.4.4) allows the order to express a preference). The first one is the site's main feed.
- **`href`** is the feed's URL, on the domain or on another server, e.g. the boards of a forum or the comments of a blog. It is always a feed file, never an archive or another file of a feed.
- **`type`** is the feed's media type: `application/feed+json` (JSON Feed), `application/rss+xml` or `application/atom+xml`. Without it, readers find out by loading the feed.
- **`titles`** holds the feed's title (`{ "default": <title> }`), so that readers can list the feeds before they fetch them. A reader shows the title in the site's language, else `default`, else any. The title may be shorter than the feed's own, e.g. `Announcements` for a forum board whose feed is called `Two Waves Announcements`: readers show it where the site's name is clear from the context, e.g. in the site's profile, and the feed's own title elsewhere.
- **No duplicates.** Each URL is listed once.

### Link properties

Feed links may carry these properties. Their meaning is defined by the RFCs named in the table, this RFC owns their names and values.

| Property | Values | Meaning |
| --- | --- | --- |
| `https://bigwide.net/ns/access` | `restricted`, `personal`, `optional` | The feed needs an identity: only some domains may read it, each domain gets its own version, or a token changes it. Without the property, or with `public`, the feed is public. Readers treat an unknown value like `restricted`. See [Restricted Feeds, Announcing a feed](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md#announcing-a-feed). A PUPS server sets it itself on the links to the owner's restricted feeds, see [Restricted Feeds](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md). |
| `https://bigwide.net/ns/posting` | `open`, `restricted` | The feed accepts posts from everybody, or from some domains only. See [Feed Submissions, Announcing in host-meta.json](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md#announcing-in-host-metajson). |
| `https://bigwide.net/ns/posting-via` | a space-separated list of mechanisms | How to post: `feed-submissions` is Feed Submissions. Readers ignore `posting` without a mechanism they know. |
| `https://bigwide.net/ns/layout` | `cards`, `list` | The feed is a card feed, meant to be shown as cards, or must not be shown as cards. Only for readers that support card feeds, see below and [Card Feeds, In host-meta.json](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Card-Feeds.md#in-host-metajson). |
| `https://bigwide.net/ns/orientation` | `portrait`, `landscape` | The orientation that the media of a card feed are made for. Only with `layout: cards`, and only for readers that support card feeds. See [Card Feeds, What the hint means](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Card-Feeds.md#what-the-hint-means). |
| `https://bigwide.net/ns/replaces` | a space-separated list of URLs | The former URLs of the feed, on a domain that the profile has moved from. See [Moving the feeds](#moving-the-feeds). |

The properties combine, e.g. a private group whose members may all post is `access: restricted` with `posting: open`. Web pages and profiles that render the domain for visitors leave out `restricted` and `personal` feeds, since a browser can't read them.

**Card feeds.** `layout` and `orientation` repeat the hint that a card feed carries itself (`_cards` in JSON Feed, `<cards:layout>` and `<cards:orientation>` in RSS), so that a reader can show the feed as cards, e.g. as a grid of the right shape, before it has loaded it:

```json
{ "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json", "href": "https://sam.example/feed/clips.json",
  "titles": { "default": "Clips" },
  "properties": { "https://bigwide.net/ns/layout": "cards", "https://bigwide.net/ns/orientation": "portrait" } }
```

- **Only with Card Feeds.** A reader that doesn't support card feeds ignores both properties and shows the feed like any other feed. They change how a feed is shown, never whether it is listed or can be read.
- **The feed counts.** Once a reader has loaded the feed, the feed's own hint replaces the properties, also where they differ. Sites keep the two in sync.
- **Values.** Readers ignore unknown values, and `orientation` without `layout: cards`.

## Pages

A link with the relation `https://bigwide.net/ns/pages` makes a Markdown file a page of the site, such as "Now", "Uses" or an imprint, which a renderer shows next to the feeds, each with its own URL, for example as a tab.

```json
{ "rel": "https://bigwide.net/ns/pages", "type": "text/markdown", "href": "https://tim.example.com/pups/pages/welcome.md",
  "properties": { "https://bigwide.net/ns/webpup-homepage": "true" } },
{ "rel": "https://bigwide.net/ns/pages", "type": "text/markdown", "href": "https://tim.example.com/pups/pages/now.md" },
{ "rel": "https://bigwide.net/ns/pages", "type": "text/markdown", "href": "https://tim.example.com/pups/pages/uses.md",
  "titles": { "default": "Uses", "de": "Werkzeuge" } },
{ "rel": "https://bigwide.net/ns/pages", "type": "text/markdown", "href": "https://tim.example.com/pups/pages/imprint.md",
  "properties": { "https://bigwide.net/ns/webpup-hidden": "true" } }
```

- **Former name.** Earlier versions called the relation `https://bigwide.net/ns/webpup-pages`. For a transition period, readers also accept links with the old relation, and take the links of both as one list, in their order. Sites and apps write only `https://bigwide.net/ns/pages`.
- **Order.** The pages are in the order of their links in `links`.
- **Title.** The link's `titles` ([RFC 7033](https://www.rfc-editor.org/rfc/rfc7033#section-4.4.4.4)): the site's language, else `default`, else any. Without `titles`, a renderer uses the first heading of the file, else its file name.
- **Hidden pages.** With the link property `https://bigwide.net/ns/webpup-hidden` set to `"true"`, the page has its URL but isn't listed, e.g. an imprint that only the footer links to.
- **Home page.** With the link property `https://bigwide.net/ns/webpup-homepage` set to `"true"`, the page is the site's home page: a renderer shows it at the domain root instead of the main feed, and the feed on a page of its own. It isn't listed among the pages. If several links have the property, the first one counts; if its file is missing or empty, the main feed is the home page. The renderer's own configuration may name another home page, which takes precedence.
- **Links between pages.** A Markdown link to the file of a page, such as `[Imprint](/pups/pages/imprint.md)`, leads to that page. A renderer may also show other Markdown files of the site that pages link to, such as `[Intro](/docs/intro.md)`, as pages of their own.
- **Fetching.** A renderer asks for a page's file, and any other Markdown file it shows, with `Accept: text/markdown` as the preferred type (e.g. `text/markdown, text/plain;q=0.9`), so a server that serves the same URL as HTML to browsers answers with the Markdown, as Markdown browsers such as [bonBon](https://github.com/scripting/bonBon) expect. If the server answers `406`, the renderer may ask again with `Accept: */*`. An answer of type `text/html` is not the page. The server that serves a renderer that runs in the browser may link the Markdown file of a page from the HTML it serves for that page, with `<link rel="alternate" type="text/markdown" href="…">`, for Markdown browsers, which don't run scripts.

## Links

Links with the relations `https://bigwide.net/ns/web-link` and `https://bigwide.net/ns/profile-link` name the places a site wants its visitors to find: its other web pages, such as a shop, a CV or a donation page, and the profiles of other domains, such as the publication a person writes for or the company behind an app. Readers show them in the profile, below the summary.

```json
{ "rel": "https://bigwide.net/ns/web-link", "type": "text/html", "href": "https://shop.example.com/",
  "titles": { "default": "My shop" } },
{ "rel": "https://bigwide.net/ns/profile-link", "href": "https://twowaves.example/",
  "titles": { "default": "Editor at" } },
{ "rel": "https://bigwide.net/ns/web-link", "href": "https://tim.example.com/cv.html" }
```

There are two kinds of links:

| Relation | `href` | Label |
| --- | --- | --- |
| `https://bigwide.net/ns/web-link` | The URL of a web page, for a browser: an absolute `https` or `http` URL. | The link's text. Without a label, the URL is the text. |
| `https://bigwide.net/ns/profile-link` | The domain of another profile, as an origin: `https://<domain>/`, without path, query or fragment. | Shown in front of the domain, which is the link's text. Without a label, the domain stands alone. |

- **Labels.** The link's `titles` ([RFC 7033](https://www.rfc-editor.org/rfc/rfc7033#section-4.4.4.4)): the site's language, else `default`, else any. A label is short, a few words.
- **Order.** Both kinds form one list, in the order of their links in `links`.
- **`type`** of a web link is optional, usually `text/html`. A profile link has none.
- **Profile links lead to profiles.** The domain is normalized as in [The file](#the-file). A reader links it to its own view of that domain's profile, e.g. its profile page, else to `https://<domain>/`. A site that wants visitors on a page of another domain, not on its profile, uses a web link.
- **No duplicates.** Each URL, and each domain, is listed once.
- **Not the feeds, not the pages.** The site's own feeds and pages have their own links (see [Feeds](#feeds) and [Pages](#pages)); a link to one of them is no profile link. The people a site follows are in its `following.opml` ([FollowSpec](https://followspec.org)), not here.
- **Editing.** Apps edit them on a PUPS server with the scope `profile-links` ([PUPS, Profile links](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS.md#profile-links)).

Rendered as HTML, a web link and a profile link look like this, where the profile's address is the reader's own:

```html
<a href="https://shop.example.com/">My shop</a>
Editor at: <a href="https://reader.example/profile/twowaves.example">twowaves.example</a>
```

## Moving to another domain

A domain is an identity, and people lose domains: they choose a new name, forget to renew the old one, or a service that gave them a subdomain closes. Three entries in `host-meta.json` let the readers that follow a domain follow it to a new one:

| Entry | Where | Meaning |
| --- | --- | --- |
| `https://bigwide.net/ns/redirect-profile` | A site property of the **old** domain | The profile has moved to this domain |
| `https://bigwide.net/ns/former-profile` | A link of the **new** domain, one for each former domain | This profile used to be at that domain |
| `https://bigwide.net/ns/backup` | A link of **every** domain that wants to be prepared, set long before a move | A file on another host that says where the profile is, for when the domain is lost |

The first two are for a move while the owner still has the old domain. The backup is for a domain that is gone or in other hands. It only helps readers that saw it before the domain was lost, so owners should set it up early.

All domains are written as origins, `https://<domain>/`, and normalized as in [The file](#the-file).

### Redirecting a profile

The old domain names the new one:

```json
{
  "properties": {
    "https://bigwide.net/ns/redirect-profile": "https://newblog.example/"
  }
}
```

The new domain confirms it:

```json
{
  "links": [
    { "rel": "https://bigwide.net/ns/former-profile", "href": "https://mysuperblog.example/" },
    { "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json", "href": "https://newblog.example/feed.json",
      "titles": { "default": "Blog" },
      "properties": { "https://bigwide.net/ns/replaces": "https://mysuperblog.example/feed.json" } }
  ]
}
```

- **No move without confirmation.** Readers never move to a domain whose `host-meta.json` doesn't link the old domain as a `former-profile`, whether a redirect or a backup named it. Otherwise, any domain could send its followers to another one, or claim to have become it. A `former-profile` link alone moves nobody either.
- **HTTP redirects.** If the old domain redirects its `host-meta.json` to the `host-meta.json` of another domain, and that file links the old domain as a `former-profile`, this counts as a `redirect-profile` to that domain. An HTTP redirect without that link is only a way to serve the file.
- **Chains.** The new domain may have moved on. Readers follow at most 5 moves, check each one by itself, and don't move at all if the chain leads in a circle.
- **Keep the old domain.** Readers see the redirect only while the old domain serves it. The owner should keep it for as long as possible, at least a year. A service that lets its users rename their subdomain should serve the redirect until it gives the old name to someone else.

### Backup files

A `https://bigwide.net/ns/backup` link names a small file on another host, such as GitHub Pages, that says where the profile is now:

```json
{ "rel": "https://bigwide.net/ns/backup", "type": "application/json", "href": "https://example.github.io/mysuperblog.json" }
```

The file is a JRD, too. As long as nothing has happened, it names the domain itself:

```json
{
  "subject": "https://mysuperblog.example/",
  "links": [
    { "rel": "https://bigwide.net/ns/primary", "href": "https://mysuperblog.example/" }
  ]
}
```

When the domain is lost, the owner changes the `href` of the `primary` link to the new domain, and adds the `former-profile` link there.

- **`subject`** is the domain that the file is about. Readers ignore a file with another subject. A new domain gets a backup file of its own; the old file stays online, for readers that haven't noticed the move yet.
- **`primary`** is the domain where the profile is now. There is exactly one such link. A file without it, or one that can't be read, says nothing: readers treat it like a backup that is unreachable.
- **On another host.** The file is neither on the domain itself nor on one of its subdomains; readers ignore such links. It should also depend on another account and provider than the domain, so that both aren't lost at once.
- **Fetching.** Like `host-meta.json`: HTTPS only, at most 3 redirects, with `Access-Control-Allow-Origin: *`. Readers parse the file as JSON whatever its media type is, because many file hosts serve it as `text/plain`.
- **Several backups.** A domain can have several backup links, with files that say the same.
- **Changing the backup.** The owner adds the new link, keeps the old link and its file for a few months, and then removes the old one.

### What readers do

**Remember the backups.** A reader that follows a domain, or one of its feeds, stores the domain's backup URLs and when it first saw each of them, once it has read a valid file there. It keeps them when the link disappears, for at least a year: a new owner of the domain would remove or replace it.

**Check them.** The reader fetches the remembered backups when the domain's `host-meta.json` is missing or invalid, has a redirect, or no longer links a remembered backup, and else from time to time, e.g. once a week. It is not enough to check them when the domain is unreachable: an expired domain usually still answers, e.g. with a page full of ads, and a new owner can copy the old `host-meta.json`.

**The oldest backup counts.** If there are several, the reader goes by the one that it has known the longest, so that a new owner can't add one that counts. If that one is unreachable, another one can lead to an offer, but not to an automatic move.

**Then decide.** The first row that matches applies. "New domain" always means one that confirms the move with a `former-profile` link; without the confirmation, the reader changes nothing.

| The domain | The remembered backup names | The reader |
| --- | --- | --- |
| Redirects to a new domain | The same new domain | Moves, and tells the user |
| Redirects to a new domain | The old domain, or a different one | Warns of a conflict, and doesn't move |
| Redirects to a new domain | Nothing: none is known, or it is unreachable | Offers the move |
| `host-meta.json` is missing or invalid | A new domain | Offers the move |
| `host-meta.json` is missing or invalid | The old domain, or nothing | Assumes an outage, and keeps the subscription |
| `host-meta.json` is valid, with or without the backup link | A new domain | Warns of a conflict, and lets the user choose |
| `host-meta.json` is valid, but the backup link is gone | The old domain, or nothing | May show a small notice: the owner may have changed the backup, or the domain its owner |
| `host-meta.json` is valid, with the backup link | The old domain, or nothing | Does nothing |

- **An offer or a warning** names both domains, and says which of them claims what. The reader can't know who is right: the domain may have a new owner, or someone may have taken over the account with the backup file.
- **Moves are final.** After a move, the reader follows the new domain and its backups, and ignores what the old domain says. If the owner moves back, the new domain redirects to the old one.

### Moving the feeds

A feed that moves should answer with an HTTP redirect, as always. A lost domain can't do that, so the new domain says which feed replaces which, with the link property `https://bigwide.net/ns/replaces`: the former URLs of the feed, separated by spaces.

- **Only as part of a move.** A reader uses `replaces` only when it moves from the old domain to the new one, and only for feeds that were on the old domain, or that the old domain's `host-meta.json` listed and that name the old domain as their profile themselves ([SocialSpec](https://socialspec.org/)). Otherwise, any site could claim any feed, by listing it first.
- **The subscription moves.** The reader replaces the URL in the user's subscription, and keeps its settings and what the user has read.
- **Feeds without a replacement** stay as they are, e.g. a feed on another host that still works. If such a feed was on the old domain, the reader tells the user, and may offer the main feed of the new domain.
- **Item ids stay.** The publisher keeps the `id` (JSON Feed, Atom) or `guid` (RSS) of every item, even if it contains the old domain, so that readers don't show old items as new.
- **Restricted feeds.** Before the reader identifies the user at the new domain ([Restricted Feeds](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md)), it asks them, as with a new subscription.

### What doesn't move

A move changes whom readers follow. It gives the new domain **no rights**: memberships in restricted feeds, roles such as moderator, accounts in apps and the authorship of older comments stay with the old domain. Servers and apps must not transfer them because of a redirect or a backup file. Otherwise, whoever takes over the account with the backup file could act as the owner everywhere.

They may use a move as a hint, e.g. suggest to the owner of a restricted feed to replace the old domain with the new one, and should name both domains when they ask.

## Who writes the file

- **By hand, or by the site's software.** A static site generator can write the file with the other files of the site, a blog engine or a forum can serve it, e.g. a forum that lists its boards as feeds and says that it is a `forum`.
- **PUPS.** A PUPS server keeps the file for the owner. Apps change it through the server's host-meta endpoint, with the scope of the path a property or link belongs to, and the server's configuration may set the profile type. See [PUPS, Editing host-meta.json](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS.md#editing-host-metajson). Only the owner sets the entries for [moving to another domain](#moving-to-another-domain), never an app.
- **Hosted identities.** A service that gives its users a domain of their own serves the file for each of them. Downread's id-server, for example, serves `host-meta.json` on every `<name>.downread.net` id, with the user's name, summary and [mention](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md) endpoint; without a profile type, each is a `person`.
- **Feeds of the site's apps** are registered by the app that creates them, see [PUPS Feeds](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Feeds.md#registering-feeds-in-host-metajson).

## Notes for readers

- **Show what the site says.** Use the title, the summary and the avatar of the file in the profile, and the profile type to describe the site, e.g. "Forum" or "App" instead of "Profile".
- **Fallbacks.** Without the file, or without a property, use the SocialSpec files and the site's main feed, and describe the site as a `person`.
- **Links.** Show the links below the summary, as in [Links](#links), and leave out those whose URL isn't `http` or `https`. A reader may show only the first ones, e.g. 20.
- **Text is the site's.** Titles, summaries and link labels are the site's words. Show them as text, never as HTML.
- **Untrusted URLs.** Links and URL properties may point anywhere. Fetch them like any other URL of an unknown site, and never send credentials with them.
- **Moves.** Remember the backups of the domains that the user follows, and check for moves, as in [What readers do](#what-readers-do).

## Full example

A forum with three boards, one of them a blog on another server, its moderation queue, a link to its rules and one to the profile of the club that runs it:

```json
{
  "properties": {
    "https://bigwide.net/ns/profile-type": "forum",
    "https://bigwide.net/ns/title": "Two Waves Forum",
    "https://bigwide.net/ns/summary": "Discussions about RSS, podcasts and open social networks",
    "https://bigwide.net/ns/avatar": "https://discuss.example.org/icon.png",
    "https://bigwide.net/ns/avatar-shape": "square"
  },
  "links": [
    { "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json", "href": "https://discuss.example.org/groups/announcements/posts.json",
      "titles": { "default": "Announcements" },
      "properties": { "https://bigwide.net/ns/posting": "restricted", "https://bigwide.net/ns/posting-via": "feed-submissions" } },
    { "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json", "href": "https://blog.example.org/feed.json",
      "titles": { "default": "Blog" } },
    { "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json", "href": "https://discuss.example.org/groups/rss/posts.json",
      "titles": { "default": "RSS Discussion" },
      "properties": { "https://bigwide.net/ns/posting": "open", "https://bigwide.net/ns/posting-via": "feed-submissions" } },
    { "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json", "href": "https://discuss.example.org/groups/rss/queue.json",
      "titles": { "default": "RSS Discussion: moderation queue" },
      "properties": { "https://bigwide.net/ns/access": "restricted" } },
    { "rel": "https://bigwide.net/ns/pages", "type": "text/markdown", "href": "https://discuss.example.org/index.md",
      "properties": { "https://bigwide.net/ns/webpup-homepage": "true" } },
    { "rel": "https://bigwide.net/ns/web-link", "type": "text/html", "href": "https://discuss.example.org/rules.html",
      "titles": { "default": "Forum rules" } },
    { "rel": "https://bigwide.net/ns/profile-link", "href": "https://club.example.org/",
      "titles": { "default": "Run by" } }
  ]
}
```

## Conformance

A **site** conforms if its `host-meta.json` is served as described in [The file](#the-file), its site properties have the values of the table, its profile type, if given, is one of the five, its avatar shape, if given, is one of the three, each feed, page and link is linked once, with absolute URLs, and each profile link is a `https://<domain>/` origin. If it has a `redirect-profile` or `former-profile`, the value is such an origin, too, and its backup files, if any, are on other hosts and have the format of [Backup files](#backup-files).

A **reader** conforms if it reads the file as described, ignores what it doesn't know, treats a missing or unknown profile type as `person` and an unknown `access` value as `restricted`, shows the avatar in the shape that `avatar-shape` names (`rounded` if it is missing or unknown), ignores `layout` and `orientation` unless it supports card feeds ([Card Feeds](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Card-Feeds.md)), shows titles, summaries and link labels as text, and links profile links to a profile of the domain or to the domain itself.

A reader **supports moves** if it also remembers and checks backups and follows the table in [What readers do](#what-readers-do), never moves to a domain that doesn't confirm the move, and never moves without asking when only a redirect or only a backup names the new domain. A reader without this support ignores the entries.

## Open questions

- **Names and URIs.** The site properties `https://bigwide.net/ns/profile-type`, `name`, `title`, `summary`, `theme-color`, `language`, `avatar`, `avatar-shape`, `banner` and `redirect-profile`, the relations `https://bigwide.net/ns/feed`, `https://bigwide.net/ns/pages`, `https://bigwide.net/ns/web-link`, `https://bigwide.net/ns/profile-link`, `https://bigwide.net/ns/former-profile`, `https://bigwide.net/ns/backup` and `https://bigwide.net/ns/primary`, and the link properties `access`, `posting`, `posting-via`, `layout`, `orientation`, `replaces`, `webpup-hidden` and `webpup-homepage` are placeholders. The property names will be replaced by those of SocialSpec, see below; what remains is to be published on bigwide.net.
- **SocialSpec discovery.** This RFC will change to use SocialSpec's upcoming specification for metadata. Open: what changes besides the property names, and how the two coexist during the transition.
- **More profile types.** Are five enough? Candidates are `group` (a community without boards) and `bot` (an automated account).
- **Signed moves.** If the domain and its backup contradict each other, readers can only ask the user. A key that readers remember like the backup, and that signs the move, would settle it, but owners would have to keep that key safe for years. Is it worth it?

## License

This RFC is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
