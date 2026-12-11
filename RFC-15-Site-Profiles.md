# RFC: Site Profiles - What a Domain Says About Itself in host-meta.json

Dec 11, 2026 · @timjansen.id

Latest version on GitHub: [RFC-15-Site-Profiles.md](https://github.com/bigwide-net/RFCs/blob/main/RFC-15-Site-Profiles.md) · [Change history](https://github.com/bigwide-net/RFCs/commits/main/RFC-15-Site-Profiles.md)

## Summary

A domain describes itself in its `/.well-known/host-meta.json`: what kind of site it is, its name, title, one-line summary, colors, images, its feeds and its pages. Feed readers, social apps and web pages that render the domain read the file to show a profile of the domain before they have read anything else. A forum can list all of its boards there, and a blog its feeds.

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

This RFC collects the profile fields that earlier RFCs introduced one by one, and is their owner now: the **site properties** (first in [PUPS, RFC-6](https://github.com/bigwide-net/RFCs/blob/main/RFC-6-Personal-Upload-Server.md)), the **feed links** ([RFC-7](https://github.com/bigwide-net/RFCs/blob/main/RFC-7-Feed-Publishing-with-PUPS.md)) with their link properties for access ([RFC-10](https://github.com/bigwide-net/RFCs/blob/main/RFC-10-Identity-Tokens.md)) and posting ([RFC-4](https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md)), and the **pages** (RFC-6). It adds one new property, the **profile type**: whether the domain is a person, a publication, an organization, a forum or an app.

Nothing here depends on PUPS. Any site can serve the file, e.g. as a static file next to its pages. How a PUPS server lets apps change the file, and which of its paths a property belongs to, stays in RFC-6.

It has two audiences:

- **Site owners and the software that runs sites** (blogs, forums, static site generators, PUPS servers): serve a `host-meta.json` with the properties and links that apply.
- **Readers and apps** that show profiles: read the file, and show what it says, with the fallbacks below.

## Relation to SocialSpec

[SocialSpec](https://socialspec.org) describes a person or a site with files in `/.well-known/`, such as their profile ([AboutSpec](https://aboutspec.org), `about.md`), the people they follow ([FollowSpec](https://followspec.org)) and their contact details ([ContactSpec](https://contactspec.org)). The properties of this RFC add what those files don't have: what kind of site it is, images, colors, and the list of the domain's feeds and pages.

SocialSpec may define its own discovery mechanism for these fields in the future. This RFC may then be replaced by it, and readers would read both for a while.

## The file

- **Location.** `https://<host>/.well-known/host-meta.json`, the JSON form of host-meta ([RFC 6415](https://www.rfc-editor.org/rfc/rfc6415)), a JRD ([RFC 7033](https://www.rfc-editor.org/rfc/rfc7033)). Readers never request the XML form. The file must be served on the domain itself; the files it links to may be anywhere.
- **Fetching.** Readers normalize the domain to `https://<host>/` (lowercase, IDNs in ASCII form, no port, path, query or fragment), use HTTPS only, and follow at most 3 redirects, only to HTTPS URLs. They ask for `application/json` (and may accept `application/jrd+json`).
- **CORS.** The file is served with `Access-Control-Allow-Origin: *`, so that readers in a browser can read it. It carries nothing private.
- **Other content.** The file may hold other links and properties, e.g. the PUPS link of RFC-6 or the mention endpoint of [RFC-11](https://github.com/bigwide-net/RFCs/blob/main/RFC-11-Mentions.md). Readers ignore what they don't know.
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
| `https://bigwide.net/ns/banner` | URL of a wide image, 5:1, at least 2500 × 500 pixels |

- **Name and title.** A reader shows the title as the profile's name where there is one, else the name, else the domain.
- **URLs** are absolute `https` URLs.
- **The SocialSpec files come first.** A profile's text, contact details and the people it follows stay in the SocialSpec files; these properties only add what those files don't have.

## Profile types

The property `https://bigwide.net/ns/profile-type` says what kind of site the domain is, so that readers can describe and show it accordingly, e.g. "Forum" instead of "Profile" in a search result.

| Value | Meaning | Examples |
| --- | --- | --- |
| `person` | An individual. The default. | A personal site or blog |
| `publication` | A site that represents a publication. | A magazine, a newspaper, a blog that isn't about its author, a podcast |
| `organization` | A commercial or non-commercial organization or company. | A company, a club, a non-profit |
| `forum` | A place with discussion boards. | A forum whose boards are [RFC-4](https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md) groups |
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
| `https://bigwide.net/ns/access` | `restricted`, `personal`, `optional` | The feed needs an identity: only some domains may read it, each domain gets its own version, or a token changes it. Without the property, or with `public`, the feed is public. Readers treat an unknown value like `restricted`. See [RFC-10, Announcing a feed](https://github.com/bigwide-net/RFCs/blob/main/RFC-10-Identity-Tokens.md#announcing-a-feed). |
| `https://bigwide.net/ns/posting` | `open`, `restricted` | The feed accepts posts from everybody, or from some domains only. See [RFC-4, Announcing in host-meta.json](https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md#announcing-in-host-metajson). |
| `https://bigwide.net/ns/posting-via` | a space-separated list of mechanisms | How to post: `feed-submissions` is RFC-4. Readers ignore `posting` without a mechanism they know. |

The properties combine, e.g. a private group whose members may all post is `access: restricted` with `posting: open`. Web pages and profiles that render the domain for visitors leave out `restricted` and `personal` feeds, since a browser can't read them.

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

## Who writes the file

- **By hand, or by the site's software.** A static site generator can write the file with the other files of the site, a blog engine or a forum can serve it, e.g. a forum that lists its boards as feeds and says that it is a `forum`.
- **PUPS.** A PUPS server keeps the file for the owner. Apps change it through the server's host-meta endpoint, with the scope of the path a property or link belongs to, and the server's configuration may set the profile type. See [RFC-6, Editing host-meta.json](https://github.com/bigwide-net/RFCs/blob/main/RFC-6-Personal-Upload-Server.md#editing-host-metajson).
- **Hosted identities.** A service that gives its users a domain of their own serves the file for each of them. Downread's id-server, for example, serves `host-meta.json` on every `<name>.downread.net` id, with the user's name, summary and [RFC-11](https://github.com/bigwide-net/RFCs/blob/main/RFC-11-Mentions.md) mention endpoint; without a profile type, each is a `person`.
- **Feeds of the site's apps** are registered by the app that creates them, see [RFC-7](https://github.com/bigwide-net/RFCs/blob/main/RFC-7-Feed-Publishing-with-PUPS.md#registering-feeds-in-host-metajson).

## Notes for readers

- **Show what the site says.** Use the title, the summary and the avatar of the file in the profile, and the profile type to describe the site, e.g. "Forum" or "App" instead of "Profile".
- **Fallbacks.** Without the file, or without a property, use the SocialSpec files and the site's main feed, and describe the site as a `person`.
- **Text is the site's.** Titles and summaries are the site's words. Show them as text, never as HTML.
- **Untrusted URLs.** Links and URL properties may point anywhere. Fetch them like any other URL of an unknown site, and never send credentials with them.

## Full example

A forum with three boards, one of them a blog on another server, and its moderation queue:

```json
{
  "properties": {
    "https://bigwide.net/ns/profile-type": "forum",
    "https://bigwide.net/ns/title": "Two Waves Forum",
    "https://bigwide.net/ns/summary": "Discussions about RSS, podcasts and open social networks",
    "https://bigwide.net/ns/avatar": "https://discuss.example.org/icon.png"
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
      "properties": { "https://bigwide.net/ns/webpup-homepage": "true" } }
  ]
}
```

## Conformance

A **site** conforms if its `host-meta.json` is served as described in [The file](#the-file), its site properties have the values of the table, its profile type, if given, is one of the five, and each feed and page is linked once, with absolute URLs.

A **reader** conforms if it reads the file as described, ignores what it doesn't know, treats a missing or unknown profile type as `person`, an unknown `access` value as `restricted`, and shows titles and summaries as text.

## Open questions

- **Names and URIs.** The site properties `https://bigwide.net/ns/profile-type`, `name`, `title`, `summary`, `theme-color`, `language`, `avatar` and `banner`, the relations `https://bigwide.net/ns/feed` and `https://bigwide.net/ns/pages`, and the link properties `access`, `posting`, `posting-via`, `webpup-hidden` and `webpup-homepage` are placeholders, to be published on bigwide.net.
- **SocialSpec discovery.** If SocialSpec defines its own discovery mechanism for these fields, this RFC may be replaced by it. Open: how the two would coexist meanwhile.
- **More profile types.** Are five enough? Candidates are `group` (a community without boards) and `bot` (an automated account).
