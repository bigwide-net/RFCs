# Big Wide RFCs

This repository documents and discusses extensions to RSS, JSON Feed and other standards, made for the Big Wide social network initiative.

**Last change, January 2, 2027:** [Sharing and Linking](Interactions/Sharing-and-Linking.md#writing-links-in-markdown) defines how authors link to posts and feeds in Markdown, and posts with such links are published without Markdown. See the [changelog](CHANGELOG.md) for all changes.

## Goals

These RFCs extend what the RSS universe can do, so that you can:

- **Write posts and comments in the client.** Today such a client is called an RSS reader. Once it can write, it is more than a reader.
- **Browse and edit social profiles**, based on [SocialSpec](https://socialspec.org).
- **Host group discussions.**
- **Show feeds the way Instagram and TikTok do**, as photos and videos rather than as lists of articles.
- **Do more in the average RSS reader**: styled text and media in posts, shown the same way everywhere.

All of this while:

1. **Keeping everything open and completely decentralized.** No central server, no registration, nothing that only one company can run.
2. **Giving publishers every possible freedom**, and making them independent of commercial platforms. Their content lives on their own domain, and they can change apps and hosts without losing it.
3. **Building small, interchangeable parts.** Each RFC does one thing, can be implemented on its own, and works with existing feeds, readers and servers.
4. **Keeping everything as simple as possible.**
5. **Not reinventing anything.** Existing standards come first, such as RSS, JSON Feed, the source and podcast namespaces, Webmention and OAuth. An RFC adds only what is missing, and builds on what exists.

## The RFCs

Every RFC has a name, and is cited by it: *Mentions*, or *the Mentions RFC* where the name alone is unclear. Every group has a folder. The group isn't part of the name, so cite an RFC by its name alone.

The RFCs used to be numbered. [Old and New Names](Old-Names.md) maps the numbers, files and sections to the new ones. A number, as in RFC 6415, now always means an IETF RFC.

### Feed Extensions

What a feed and its items can carry, mostly for JSON Feed.

| RFC | What it adds |
| --- | --- |
| [JSON Feed Source](Feed-Extensions/JSON-Feed-Source.md) | Replies, comment feeds, comment counts, accounts and Markdown from the RSS source namespace, for JSON Feed. |
| [JSON Feed Podcasts](Feed-Extensions/JSON-Feed-Podcasts.md) | The Podcasting 2.0 namespace for JSON Feed. |
| [JSON Feed Archives](Feed-Extensions/JSON-Feed-Archives.md) | Keeps every item of a JSON Feed in archives that never lose or move an item, so that the archive's URL plus `#id` addresses a post forever, with item indexes for numbering posts and finding them without reading every archive. |
| [Card Feeds](Feed-Extensions/Card-Feeds.md) | Photo and video feeds shown as cards, like Instagram and TikTok: a hint that a feed is meant as cards, and several photos, videos and audio clips per item, each in portrait and landscape, several resolutions, as HLS streams and with thumbnails and captions, from JSON Feed attachments or Media RSS, with fallback HTML for older readers. |
| [Feed Actions](Feed-Extensions/Feed-Actions.md) | Buttons, choices and inputs on JSON Feed items and feeds, such as moderating submissions or voting in a poll, sent to the publisher's API with a plain `POST`. |

### HTML

What the content of posts and comments may look like.

| RFC | What it adds |
| --- | --- |
| [Feed HTML](HTML/Feed-HTML.md) | The subset of HTML and CSS that a post can use and expect to look the same in every reader, including embedded media. Also Fallback HTML: HTML in a post that only readers without a particular extension show, so feeds can adopt new extensions without losing older readers. |
| [Comment HTML](HTML/Comment-HTML.md) | The formatting a comment or group post may use when one feed submits it to another. |

### Identity & Access

Who somebody is, and what they may read.

| RFC | What it adds |
| --- | --- |
| [Site Profiles](Identity-and-Access/Site-Profiles.md) | What a domain says about itself in its `host-meta.json`: what kind of site it is (a person, publication, organization, forum or app), its title, summary and images, its feeds and its pages, and how it moves to another domain. Owns the profile fields that Feed Submissions, PUPS, PUPS Feeds and Identity Tokens introduced. |
| [Identity Tokens](Identity-and-Access/Identity-Tokens.md) | Lets an app prove to any server that it acts for the owner of a domain, with a short-lived token that their PUPS server, or another issuer that their domain names, signs for them, e.g. to vote in a poll as `@tim.example.com`. |
| [Restricted Feeds](Identity-and-Access/Restricted-Feeds.md) | Feeds that need an identity: only some domains may read them, or each domain gets its own version. Defines the access levels, how a feed announces them, and how readers subscribe as the user with Identity Tokens. For PUPS, also the JSON Feed extension `_access` for small groups such as families or friends: a feed names the domains that may read it, so that the server knows whom to let in and the members see each other. |

### Interactions

How people respond to each other across domains.

| RFC | What it adds |
| --- | --- |
| [Feed Submissions](Interactions/Feed-Submissions.md) | Comments and group discussions between feeds, with Webmention: the author publishes on their own domain, and the target republishes. Also emoji reactions to posts and comments: the feed lists the emoji it takes, a reaction is a comment of a single emoji, and every item carries its counts, as in `"_reactions": { "👍": 3, "❤️": 1 }`. |
| [Mentions](Interactions/Mentions.md) | Tells a domain that a post names it, as in *@tim.example.com*, or replies to one of its posts or comments, with a Webmention to the endpoint in its `host-meta.json`. Sent by the system that publishes the post. |
| [Sharing and Linking](Interactions/Sharing-and-Linking.md) | Shares, quotes and link cards: a `blockquote` with microformats2 classes that every reader shows as a quote and readers with support draw as a card, with the shared post's web page and its address in its feed (`data-feed-href`, also usable on any link). In the author's own feed, shares and quotes set `inReplyTo`. The author of every shared, quoted or linked post is notified with a Mention or, for web pages, a Webmention, and feeds can show the count as `_shares`. Publishers store a resized copy of the image. Extends Comment HTML with `allowCards`, for cards in comments and group posts. |
| [Encrypted Submissions](Interactions/Encrypted-Submissions.md) | Private comments, posts and reactions for Feed Submissions: the author publishes them on their domain encrypted with a one-time key, and sends the key to the receiver as `source_key` in the webmention. Feeds announce support with `encryption` in their `_submissions`. Mainly for Restricted Feeds. |

### PUPS

The Personal Upload Server, which lets apps write to the user's own domain.

| RFC | What it adds |
| --- | --- |
| [PUPS](PUPS/PUPS.md) | Lets apps write files to the user's own domain with standard OAuth, and sign the user in with their domain. |
| [PUPS Feeds](PUPS/PUPS-Feeds.md) | How a PUPS server keeps a blog feed on the user's domain, with JSON Feed Archives, and how apps post to it. |
| [PUPS Inbox](PUPS/PUPS-Inbox.md) | A private JSON Feed at `/pups/private/inbox.json` on the owner's PUPS server, with their mentions and the comments awaiting their approval. One system writes it; the owner's readers show it as their inbox, optionally with actions such as approve, reject or block. |

## What's missing

The main gaps that the RFCs don't cover yet:

- **Blocking users.** A way for authors and group owners to keep particular people out of their comments and discussions, and for readers to hide them.

## Repository

The repository is hosted at https://github.com/bigwide-net/RFCs.
