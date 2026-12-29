# Old and New Names

The Big Wide RFCs used to be numbered. Now they have names, and three texts moved into other RFCs. This page maps every old number, file and section to the new one. A small file at each old path points to the new one, so old links still work.

## RFCs

| Old number | Old file | New name | New file or section |
| --- | --- | --- | --- |
| RFC-1 | `RFC-1-Source-for-JSON-Feeds.md` | JSON Feed Source | [`Feed-Extensions/JSON-Feed-Source.md`](Feed-Extensions/JSON-Feed-Source.md) |
| RFC-2 | `RFC-2-HTML-Subset-for-Feed-Content.md` | Feed HTML | [`HTML/Feed-HTML.md`](HTML/Feed-HTML.md) |
| RFC-3 | `RFC-3-Podcasting-for-JSON-Feeds.md` | JSON Feed Podcasts | [`Feed-Extensions/JSON-Feed-Podcasts.md`](Feed-Extensions/JSON-Feed-Podcasts.md) |
| RFC-4 | `RFC-4-Feed-Submissions.md` | Feed Submissions | [`Interactions/Feed-Submissions.md`](Interactions/Feed-Submissions.md) |
| RFC-5 | `RFC-5-Comment-HTML.md` | Comment HTML | [`HTML/Comment-HTML.md`](HTML/Comment-HTML.md) |
| RFC-6 | `RFC-6-Personal-Upload-Server.md` | PUPS | [`PUPS/PUPS.md`](PUPS/PUPS.md) |
| RFC-7 | `RFC-7-Feed-Publishing-with-PUPS.md` | PUPS Feeds | [`PUPS/PUPS-Feeds.md`](PUPS/PUPS-Feeds.md) |
| RFC-8 | `RFC-8-Fallback-HTML.md` | Fallback HTML (section of Feed HTML) | [`HTML/Feed-HTML.md#fallback-html`](HTML/Feed-HTML.md#fallback-html) |
| RFC-9 | `RFC-9-Feed-Actions.md` | Feed Actions | [`Feed-Extensions/Feed-Actions.md`](Feed-Extensions/Feed-Actions.md) |
| RFC-10 | `RFC-10-Identity-Tokens.md` | Identity Tokens | [`Identity-and-Access/Identity-Tokens.md`](Identity-and-Access/Identity-Tokens.md) |
| RFC-11 | `RFC-11-Mentions.md` | Mentions | [`Interactions/Mentions.md`](Interactions/Mentions.md) |
| RFC-12 | `RFC-12-Inbox-Feeds.md` | PUPS Inbox | [`PUPS/PUPS-Inbox.md`](PUPS/PUPS-Inbox.md) |
| RFC-13 | `RFC-13-JSON-Feed-Archives.md` | JSON Feed Archives | [`Feed-Extensions/JSON-Feed-Archives.md`](Feed-Extensions/JSON-Feed-Archives.md) |
| RFC-14 | `RFC-14-Card-Feeds.md` | Card Feeds | [`Feed-Extensions/Card-Feeds.md`](Feed-Extensions/Card-Feeds.md) |
| RFC-15 | `RFC-15-Site-Profiles.md` | Site Profiles | [`Identity-and-Access/Site-Profiles.md`](Identity-and-Access/Site-Profiles.md) |
| RFC-16 | `RFC-16-Reactions.md` | Reactions (section of Feed Submissions) | [`Interactions/Feed-Submissions.md#reactions`](Interactions/Feed-Submissions.md#reactions) |
| RFC-17 | `RFC-17-Sharing-and-Linking.md` | Sharing and Linking | [`Interactions/Sharing-and-Linking.md`](Interactions/Sharing-and-Linking.md) |
| RFC-18 | `RFC-18-Restricted-Feeds.md` | Restricted Feeds | [`Identity-and-Access/Restricted-Feeds.md`](Identity-and-Access/Restricted-Feeds.md) |
| RFC-19 | `RFC-19-Encrypted-Submissions.md` | Encrypted Submissions | [`Interactions/Encrypted-Submissions.md`](Interactions/Encrypted-Submissions.md) |

What was merged:

- **Fallback HTML** (RFC-8) is a section of Feed HTML.
- **Reactions** (RFC-16) is a section of Feed Submissions.
- **Personal feeds**, a section of Identity Tokens (RFC-10), is the first part of Restricted Feeds, as [Feeds that need an identity](Identity-and-Access/Restricted-Feeds.md#feeds-that-need-an-identity). Whatever cites RFC-10 for access levels, the link property `https://bigwide.net/ns/access`, the `identity` challenge, `Authentication-Info`, or subscribing as the user means Restricted Feeds now. Tokens, keys, issuers, read tokens and the check of a token stay in Identity Tokens.

## Sections

Only sections whose file or anchor changed in another way than in the table above. All other anchors are the same in the new file.

| Old | New |
| --- | --- |
| `RFC-6` `#using-pups-for-feed-submissions-rfc-4` | [`PUPS/PUPS.md#using-pups-for-feed-submissions`](PUPS/PUPS.md#using-pups-for-feed-submissions) |
| `RFC-7` `#comment-feeds-rfc-4` | [`PUPS/PUPS-Feeds.md#comment-feeds`](PUPS/PUPS-Feeds.md#comment-feeds) |
| `RFC-7` `#receiving-comments-rfc-4` | [`PUPS/PUPS-Feeds.md#receiving-comments`](PUPS/PUPS-Feeds.md#receiving-comments) |
| `RFC-8` `#summary` | [`HTML/Feed-HTML.md#fallback-html`](HTML/Feed-HTML.md#fallback-html) |
| `RFC-8` `#principles` | [`HTML/Feed-HTML.md#principles-of-fallback-html`](HTML/Feed-HTML.md#principles-of-fallback-html) |
| `RFC-8` `#the-class` | [`HTML/Feed-HTML.md#the-fallback-class`](HTML/Feed-HTML.md#the-fallback-class) |
| `RFC-8` `#extension-names` | [`HTML/Feed-HTML.md#extension-names`](HTML/Feed-HTML.md#extension-names) |
| `RFC-8` `#what-supports-means` | [`HTML/Feed-HTML.md#what-supports-means`](HTML/Feed-HTML.md#what-supports-means) |
| `RFC-8` `#example-several-images` | [`HTML/Feed-HTML.md#example-several-images`](HTML/Feed-HTML.md#example-several-images) |
| `RFC-8` `#example-a-transcript-link` | [`HTML/Feed-HTML.md#example-a-transcript-link`](HTML/Feed-HTML.md#example-a-transcript-link) |
| `RFC-8` `#processing-in-the-reader` | [`HTML/Feed-HTML.md#processing-in-the-reader`](HTML/Feed-HTML.md#processing-in-the-reader) |
| `RFC-8` `#notes-for-publishers-and-readers` | [`HTML/Feed-HTML.md#notes-on-fallback-html`](HTML/Feed-HTML.md#notes-on-fallback-html) |
| `RFC-8` `#fallback-html-and-comments` | [`HTML/Feed-HTML.md#fallback-html-and-comments`](HTML/Feed-HTML.md#fallback-html-and-comments) |
| `RFC-8` `#why-a-class` | [`HTML/Feed-HTML.md#why-a-class`](HTML/Feed-HTML.md#why-a-class) |
| `RFC-8` `#full-example` | [`HTML/Feed-HTML.md#example-several-images-in-json-feed`](HTML/Feed-HTML.md#example-several-images-in-json-feed) |
| `RFC-8` `#open-questions` | [`HTML/Feed-HTML.md#open-questions`](HTML/Feed-HTML.md#open-questions) |
| `RFC-10` `#personal-feeds` | [`Identity-and-Access/Restricted-Feeds.md#feeds-that-need-an-identity`](Identity-and-Access/Restricted-Feeds.md#feeds-that-need-an-identity) |
| `RFC-10` `#access-levels` | [`Identity-and-Access/Restricted-Feeds.md#access-levels`](Identity-and-Access/Restricted-Feeds.md#access-levels) |
| `RFC-10` `#announcing-a-feed` | [`Identity-and-Access/Restricted-Feeds.md#announcing-a-feed`](Identity-and-Access/Restricted-Feeds.md#announcing-a-feed) |
| `RFC-10` `#the-servers-challenge` | [`Identity-and-Access/Restricted-Feeds.md#the-servers-challenge`](Identity-and-Access/Restricted-Feeds.md#the-servers-challenge) |
| `RFC-10` `#subscribing-as-the-user` | [`Identity-and-Access/Restricted-Feeds.md#subscribing-as-the-user`](Identity-and-Access/Restricted-Feeds.md#subscribing-as-the-user) |
| `RFC-16` `#summary` | [`Interactions/Feed-Submissions.md#reactions`](Interactions/Feed-Submissions.md#reactions) |
| `RFC-16` `#goals-and-non-goals` | [`Interactions/Feed-Submissions.md#goals-and-non-goals-of-reactions`](Interactions/Feed-Submissions.md#goals-and-non-goals-of-reactions) |
| `RFC-16` `#the-allowed-reactions` | [`Interactions/Feed-Submissions.md#the-allowed-reactions`](Interactions/Feed-Submissions.md#the-allowed-reactions) |
| `RFC-16` `#sending-a-reaction` | [`Interactions/Feed-Submissions.md#sending-a-reaction`](Interactions/Feed-Submissions.md#sending-a-reaction) |
| `RFC-16` `#what-makes-a-submission-a-reaction` | [`Interactions/Feed-Submissions.md#what-makes-a-submission-a-reaction`](Interactions/Feed-Submissions.md#what-makes-a-submission-a-reaction) |
| `RFC-16` `#authorship` | [`Interactions/Feed-Submissions.md#authorship-of-reactions`](Interactions/Feed-Submissions.md#authorship-of-reactions) |
| `RFC-16` `#one-reaction-per-account` | [`Interactions/Feed-Submissions.md#one-reaction-per-account`](Interactions/Feed-Submissions.md#one-reaction-per-account) |
| `RFC-16` `#what-the-server-checks` | [`Interactions/Feed-Submissions.md#what-the-server-checks`](Interactions/Feed-Submissions.md#what-the-server-checks) |
| `RFC-16` `#status` | [`Interactions/Feed-Submissions.md#status-of-reactions`](Interactions/Feed-Submissions.md#status-of-reactions) |
| `RFC-16` `#the-counts` | [`Interactions/Feed-Submissions.md#reaction-counts`](Interactions/Feed-Submissions.md#reaction-counts) |
| `RFC-16` `#posts-in-other-feeds` | [`Interactions/Feed-Submissions.md#reactions-to-posts-in-other-feeds`](Interactions/Feed-Submissions.md#reactions-to-posts-in-other-feeds) |
| `RFC-16` `#privacy` | [`Interactions/Feed-Submissions.md#privacy-of-reactions`](Interactions/Feed-Submissions.md#privacy-of-reactions) |
| `RFC-16` `#notes-for-readers-and-clients` | [`Interactions/Feed-Submissions.md#reactions-in-readers-and-clients`](Interactions/Feed-Submissions.md#reactions-in-readers-and-clients) |
| `RFC-16` `#notes-for-servers` | [`Interactions/Feed-Submissions.md#reactions-on-the-server`](Interactions/Feed-Submissions.md#reactions-on-the-server) |
| `RFC-16` `#mapping-between-rss-and-json-feed` | [`Interactions/Feed-Submissions.md#mapping-between-rss-and-json-feed`](Interactions/Feed-Submissions.md#mapping-between-rss-and-json-feed) |
| `RFC-16` `#example` | [`Interactions/Feed-Submissions.md#example-reactions`](Interactions/Feed-Submissions.md#example-reactions) |
| `RFC-16` `#open-questions` | [`Interactions/Feed-Submissions.md#open-questions`](Interactions/Feed-Submissions.md#open-questions) |

The old section `#on-the-server` of Personal feeds had no unique anchor. It is [Serving the feed](Identity-and-Access/Restricted-Feeds.md#serving-the-feed) now.

## Diagrams

The files in `diagrams/` have no pointers at their old paths.

| Old | New |
| --- | --- |
| `RFC-11-mention-flow.svg` | `mention-flow.svg` |
| `RFC-4-commenting-animation.svg` | `commenting-animation.svg` |
| `RFC-4-submission-flow.svg` | `submission-flow.svg` |
| `RFC-6-authorization-flow.svg` | `authorization-flow.svg` |
| `RFC-17-link.png` | `sharing-link.png` |
| `RFC-17-link-no-image.png` | `sharing-link-no-image.png` |
| `RFC-17-quote.png` | `sharing-quote.png` |
| `RFC-17-quote-no-image.png` | `sharing-quote-no-image.png` |
| `RFC-17-share.png` | `sharing-share.png` |
| `RFC-17-share-no-image.png` | `sharing-share-no-image.png` |

## Updating references

- **Text** cites the name: "RFC-11" becomes "Mentions", or "the Mentions RFC" where the name alone reads like the ordinary word. "An RFC-11 mention" is just "a mention", and "an RFC-16 reaction" just "a reaction".
- **Links and `about` values** use the new file. Replace the longest match first, so that `RFC-1` doesn't match in `RFC-10`.
- **Other RFCs keep their numbers.** Only RFC-1 to RFC-19 are Big Wide RFCs. RFC 822, RFC 3339, RFC 6415 and the like are IETF RFCs, also where they are written with a hyphen.
- **Compatibility.** Published feeds keep the old URLs in `about`. Readers ignore its value and recognize an extension by its name, so these feeds still work.
