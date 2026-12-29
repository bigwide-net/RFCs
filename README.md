# Big Wide RFCs

This repository documents and discusses extensions to RSS, JSON Feed and other standards, made for the Big Wide social network initiative.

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

| RFC | What it adds |
| --- | --- |
| [RFC-1: Source Namespace Extensions for JSON Feed](RFC-1-Source-for-JSON-Feeds.md) | Replies, comment feeds, comment counts, accounts and Markdown from the RSS source namespace, for JSON Feed. |
| [RFC-2: Feed HTML](RFC-2-HTML-Subset-for-Feed-Content.md) | The subset of HTML and CSS that a post can use and expect to look the same in every reader, including embedded media. |
| [RFC-3: Podcast Namespace Extensions for JSON Feed](RFC-3-Podcasting-for-JSON-Feeds.md) | The Podcasting 2.0 namespace for JSON Feed. |
| [RFC-4: Feed Submissions](RFC-4-Feed-Submissions.md) | Comments and group discussions between feeds, with Webmention: the author publishes on their own domain, and the target republishes. |
| [RFC-5: Comment HTML and Markdown](RFC-5-Comment-HTML.md) | The formatting a comment or group post may use when one feed submits it to another. |
| [RFC-6: Personal Upload Server (PUPS)](RFC-6-Personal-Upload-Server.md) | Lets apps write files to the user's own domain with standard OAuth, and sign the user in with their domain. |
| [RFC-7: PUPS Feeds](RFC-7-Feed-Publishing-with-PUPS.md) | How a PUPS server keeps a blog feed on the user's domain, with RFC-13 archives, and how apps post to it. |
| [RFC-8: Fallback HTML](RFC-8-Fallback-HTML.md) | HTML in a post that only readers without a particular extension show, so feeds can adopt new extensions without losing older readers. |
| [RFC-9: Feed Actions](RFC-9-Feed-Actions.md) | Buttons, choices and inputs on JSON Feed items and feeds, such as moderating submissions or voting in a poll, sent to the publisher's API with a plain `POST`. |
| [RFC-10: Identity Tokens](RFC-10-Identity-Tokens.md) | Lets an app prove to any server that it acts for the owner of a domain, with a short-lived token that their PUPS server, or another issuer that their domain names, signs for them, e.g. to vote in a poll as `@tim.example.com`. |
| [RFC-11: Mentions](RFC-11-Mentions.md) | Tells a domain that a post names it, as in *@tim.example.com*, or replies to one of its posts or comments, with a Webmention to the endpoint in its `host-meta.json`. Sent by the system that publishes the post. |
| [RFC-12: Inbox Feeds](RFC-12-Inbox-Feeds.md) | A private JSON Feed at `/pups/private/inbox.json` on the owner's PUPS server, with their mentions and the comments awaiting their approval. One system writes it; the owner's readers show it as their inbox, optionally with actions such as approve, reject or block. |
| [RFC-13: JSON Feed Archives](RFC-13-JSON-Feed-Archives.md) | Keeps every item of a JSON Feed in archives that never lose or move an item, so that the archive's URL plus `#id` addresses a post forever, with item indexes for numbering posts and finding them without reading every archive. |
| [RFC-14: Card Feeds](RFC-14-Card-Feeds.md) | Photo and video feeds shown as cards, like Instagram and TikTok: a hint that a feed is meant as cards, and several photos, videos and audio clips per item, each in portrait and landscape, several resolutions, as HLS streams and with thumbnails and captions, from JSON Feed attachments or Media RSS, with fallback HTML for older readers. |
| [RFC-15: Site Profiles](RFC-15-Site-Profiles.md) | What a domain says about itself in its `host-meta.json`: what kind of site it is (a person, publication, organization, forum or app), its title, summary and images, its feeds and its pages. Owns the profile fields that RFC-4, RFC-6, RFC-7 and RFC-10 introduced. |
| [RFC-16: Reactions](RFC-16-Reactions.md) | Emoji reactions to posts and comments in RFC-4 feeds: the feed lists the emoji it takes, a reaction is a comment of a single emoji, and every item carries its counts, as in `"_reactions": { "👍": 3, "❤️": 1 }`. The server records one reaction per socialspec account; a new one replaces it, an empty comment removes it. |
| [RFC-17: Sharing and Linking](RFC-17-Sharing-and-Linking.md) | Shares, quotes and link cards: a `blockquote` with microformats2 classes that every reader shows as a quote and readers with support draw as a card, with the shared post's web page and its address in its feed (`data-feed-href`, also usable on any link). In the author's own feed, shares and quotes set `inReplyTo`. The author of every shared, quoted or linked post is notified with an RFC-11 mention or, for web pages, a Webmention, and feeds can show the count as `_shares`. Publishers store a resized copy of the image. Extends RFC-5 with `allowCards`, for cards in comments and group posts. |
| [RFC-18: Restricted Feeds](RFC-18-Restricted-Feeds.md) | JSON Feed extension `_access` for small groups such as families or friends, designed for PUPS: a feed names the domains that may read it, so that the server knows whom to let in and the members see each other. The PUPS server checks readers with RFC-10 identity tokens, for the feed, its archives and its comment feeds, and marks the feed as `restricted` in `host-meta.json`. |
| [RFC-19: Encrypted Submissions](RFC-19-Encrypted-Submissions.md) | Private comments, posts and reactions for RFC-4: the author publishes them on their domain encrypted with a one-time key, and sends the key to the receiver as `source_key` in the webmention. Feeds announce support with `encryption` in their `_submissions`. Mainly for the restricted feeds of RFC-18. |

## What's missing

The main gaps that the RFCs don't cover yet:

- **Blocking users.** A way for authors and group owners to keep particular people out of their comments and discussions, and for readers to hide them.

## Repository

The repository is hosted at https://github.com/bigwide-net/RFCs.
