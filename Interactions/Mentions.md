# RFC: Mentions - Telling a Domain That a Post Mentions or Answers It

Nov 19, 2026 · @timjansen.id

Latest version on GitHub: [Mentions.md](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md) · [Change history](https://github.com/bigwide-net/RFCs/commits/main/Interactions/Mentions.md)

## Summary

This proposal lets the owner of a domain learn that someone mentioned them or replied to them, wherever that happened. There are two kinds of mentions:

- **By name**: a post names the owner by their handle, e.g. *Great talk by @tim.example.com yesterday*.
- **By reply**: a post or comment answers a post or comment of the owner, e.g. a comment on their blog post, or a reply to their comment in a discussion group.

The system that publishes the post finds the endpoint in the mentioned domain's `host-meta.json`, or, for a reply, in the feed of the answered item, and sends it a [Webmention](https://www.w3.org/TR/webmention/). The receiving system fetches the post, checks that it really mentions or answers the owner, and puts it into the owner's inbox.

```json
{
  "links": [
    { "rel": "https://bigwide.net/ns/mention", "href": "https://tim.example.com/mention" }
  ]
}
```

```
POST /mention HTTP/1.1
Host: tim.example.com
Content-Type: application/x-www-form-urlencoded

source=https%3A%2F%2Falice.example.com%2Ffeed.json%23p-81&target=https%3A%2F%2Ftim.example.com%2F
```

This is the original purpose of Webmention, applied to feeds. Nothing is republished or published at all: a mention is a notification, not a submission. Comments and group posts are [Feed Submissions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md); this RFC only tells the people they mention or answer.

How the owner sees their mentions is [PUPS Inbox](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Inbox.md): the receiver writes them into a private feed on the owner's PUPS server, at a fixed path where the owner's reader finds it. A domain without an inbox of its own, such as an organization's, can forward its mentions to the accounts of its people ([Forwarded mentions](#forwarded-mentions)).

**Why now.** Feed Submissions brings conversations into feeds, but the participants don't learn about them. Someone who comments on a post in a group must check the group's comment feeds to see whether anyone answered. A blogger who is named in another blog learns about it by chance. Every social network solves this with notifications, and the RSS universe has nothing comparable. Webmention was designed for exactly this, but it notifies web pages, not people: its sender looks for the endpoint on the page that it links to. A handle names a domain, and a reply answers an item in a feed, often in a feed that isn't on the owner's domain at all, like a group's comment feed. Neither has a page to discover an endpoint on. The owner's domain does have `host-meta.json`, which [PUPS](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS.md) already uses as the domain's index.

## Goals and non-goals

**Goals**

- **One place per person.** All mentions of a domain arrive at one endpoint, whether the post is on a blog, in a group or on a web page.
- **No accounts, no registration.** The receiver trusts no one who sends a mention. It fetches the post and checks it, as Webmention does.
- **Exactly one notification.** For each post and each mentioned person, exactly one system sends the mention: the one that publishes the post.
- **Plain Webmention.** The request is an ordinary webmention. Existing senders and receivers need only the new discovery.

**Non-goals**

- **The inbox.** How mentions are stored, shown and read by apps is [PUPS Inbox](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Inbox.md).
- **Private messages.** Every mention points to a public post.
- **Blocking and spam filtering.** What a receiver accepts beyond the checks below is its own decision.
- **Comments.** Getting a comment published on someone else's post is Feed Submissions.

## What is new and what is reused

**Used as they are.**

| Spec | Used for |
| --- | --- |
| [Webmention](https://www.w3.org/TR/webmention/) | The request from sender to receiver, and the receiver's verification by fetching the source. |
| [RFC 6415](https://www.rfc-editor.org/rfc/rfc6415) `host-meta.json`, as in PUPS | Finding the mention endpoint of a domain. |
| `source:inReplyTo`, `source:account` and their JSON Feed form from [JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md) | What a post answers, and whose post that is. |
| Feed Submissions conventions | Items referenced as feed URL + `#id`, author feeds, archives, and the server that republishes comments. |
| Feed Submissions `commenting` | `notifyReplies: false`: the author of an item doesn't want reply mentions. |
| [microformats2](https://microformats.org/wiki/h-entry) `h-entry` and `u-in-reply-to` | Finding the post and its reply link in an HTML page. |

**New in this RFC.**

- **The link relation `https://bigwide.net/ns/mention`** in `host-meta.json`. See [Discovery](#discovery).
- **The mention endpoint of a feed**, `_mentions` in JSON Feed and the same link relation in RSS, for the mentions of its items. See [In the feed](#in-the-feed).
- **Handles in text**: how a post names a domain, and how both sides find it. See [Handles](#handles).
- **Domains and feed items as targets.** The target of a webmention is the domain itself, or the item that is answered. See [Target](#target).
- **Who sends**: the publishing system, and for feed submissions the server that republishes them, never the author. See [Who sends](#who-sends).
- **Opting out of reply mentions**, per item, with Feed Submissions' `notifyReplies`. See [Opting out](#opting-out).

## Roles

- **Owner**: the person who controls a domain, e.g. `tim.example.com`, and whose handle is `@tim.example.com`.
- **Post**: an item in an RSS or JSON feed, or an HTML page, that mentions or answers the owner. In this RFC, "post" includes comments.
- **Sender**: the system that publishes the post and sends the mention: a blog engine, a feed-publishing app ([PUPS Feeds](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Feeds.md)), or a Feed Submissions server that republishes comments and group posts.
- **Receiver**: the system behind the owner's mention endpoint. It verifies mentions and adds them to the owner's inbox. It may serve one domain or many.

## Overview

1. **Publish.** The sender publishes a post. It names `@tim.example.com` in its text, or answers an item whose author is `@tim.example.com`, or both.
2. **Find the account.** For each handle in the text, the account is the handle. For a reply, it is the socialspec account of the item answered. See [Who is mentioned](#who-is-mentioned).
3. **Discover.** For a reply, the sender takes the mention endpoint that the answered item's feed declares, if it declares one. Otherwise it fetches `https://tim.example.com/.well-known/host-meta.json` and takes the link with the relation `https://bigwide.net/ns/mention`. Without one, the domain doesn't accept mentions, and the sender stops here.
4. **Send.** The sender posts a webmention to the endpoint. `source` is the post. `target` is `https://tim.example.com/` for a mention by name, or the answered item (its feed URL + `#id`) for a reply.
5. **Verify.** The receiver answers `202 Accepted`, then fetches the source and checks that it contains `@tim.example.com`, or that its `inReplyTo` is the target and the target is the owner's item.
6. **Deliver.** The receiver adds the mention to the owner's inbox.

![Sequence diagram: the sender publishes a post, fetches the mentioned domain's host-meta.json, sends the webmention to the mention endpoint; the receiver accepts it, fetches the post, verifies the handle or the reply, and adds the mention to the owner's inbox.](../diagrams/mention-flow.svg)

## Handles

A handle is `@` followed by a host name, e.g. `@tim.example.com`. It names the whole domain, as a [socialspec](https://socialspec.org) account does, and as the handle of [Identity Tokens](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Identity-Tokens.md) does. There are no users within a domain: `tim.example.com` and `example.com` are different owners.

**Syntax.** The host name has at least two labels separated by dots. Each label consists of letters, digits and hyphens, and doesn't start or end with a hyphen; the last label starts with a letter. Internationalized names may be written in Unicode or in their ASCII form (`xn--…`).

**Finding handles in text.** Senders and receivers find handles the same way:

- **Where.** In the post's title and its text: the visible text of its HTML content, or its plain-text content if it has no HTML. Text inside `code` and `pre` doesn't count, and neither do attribute values, such as `href`. Link text counts, so `<a href="https://tim.example.com/">@tim.example.com</a>` is a handle. Cards of [Sharing and Linking](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Sharing-and-Linking.md) (elements with the class `sharing-card`, with everything inside) don't count either: they show another author's post, and a reply or share would otherwise mention everyone that post names.
- **Before the `@`**: the start of the text, whitespace, or a punctuation character other than `.`, `_`, `-`, `+`, `/` and `@`. That excludes e-mail addresses such as `tim@tim.example.com`.
- **After the host**: the end of the text, whitespace, or a punctuation character other than `-`, `_`, `/` and `@`. A trailing `.` ends the handle when it isn't followed by a letter or digit, so *I did this thanks to @tim.example.com.* names `tim.example.com`. That excludes fediverse addresses such as `@tim@social.example`, and paths.
- **Lists.** Handles separated by `,` or `;`, with or without spaces, are separate handles: `@tim.example.com,@alice.example.com` names both. So does a `/` directly between two handles: `@tim.example.com/@alice.example.com`. Everywhere else, a `/` after a handle makes it a path, and a `/` before an `@` an address in a URL, such as `https://social.example/@tim.example.com`.
- **Comparing.** Hosts are compared in lowercase ASCII form, after converting Unicode names with IDNA.

**Writing handles.** Where links are allowed, publishers should link each handle to the domain's root: `<a href="https://tim.example.com/">@tim.example.com</a>`. Readers can then open the profile, and generic Webmention receivers, which look for a link to the target, accept the mention too. Where links are not allowed, such as a comment under a Feed Submissions policy without `allowLinks`, the plain handle is enough.

## Who is mentioned

### Mentions by name

Every handle in the post's text is an account to notify, with the target `https://<host>/`.

### Replies

A post replies to an item when it has `inReplyTo` (`<source:inReplyTo>` in RSS, `_source.inReplyTo` in JSON Feed). Its value (in JSON Feed the string, or `value` of [JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md)'s object form with `feedUrl` and `feedTitle`) is the feed URL of the answered item plus `#` and the item's id, as in Feed Submissions. The sender notifies the author of that item, with the `inReplyTo` value as the target.

The author is the item's socialspec account (`<source:account service="socialspec">`, `_source.accounts.socialspec`):

1. **The item's own account**, if it has one. A Feed Submissions server writes it on every republished post and comment, after checking it.
2. **Otherwise the feed's account**, but only if the feed has no `submissions`. A feed with `submissions` carries posts by many people; its own account is the group's or the blog's, not the author's.
3. **Otherwise there is no one to notify**, and no reply mention is sent.

To read the account, the sender fetches the feed in the target, unless it has a current copy, and finds the item as Feed Submissions does, following archive pages if needed. A sender that publishes the answered item itself, such as a Feed Submissions server answering an item in its own feeds, looks it up directly.

**A feed with a mention endpoint.** If the target's feed declares a mention endpoint ([In the feed](#in-the-feed)), the sender sends the reply mention there, and needs neither an account nor `host-meta.json`. This also covers feeds with `submissions` whose posts are their owner's, such as a blog that takes comments: by declaring the endpoint, the feed says that the mentions of all its items go there. The sender still reads the item, for `notifyReplies` and to leave out replies to the post's own author.

If the answered item says `notifyReplies: false`, there is no one to notify either. See [Opting out](#opting-out).

Some replies have no author to notify:

- **A new post in a group** has the group feed itself as `inReplyTo`, without an `#id`. It answers no one.
- **A reply with a permalink** as `inReplyTo`, e.g. `https://rss.chat/?id=204`, as JSON Feed Source allows, doesn't name a feed item. Senders don't send reply mentions for it.

### Opting out

The author of an item can decline reply mentions with Feed Submissions' `commenting` extension: `_commenting.notifyReplies: false` in JSON Feed, `<rm:commenting><rm:notifyReplies>false</rm:notifyReplies></rm:commenting>` in RSS. The sender reads it from the answered item, together with the account, and sends no reply mention for an item that says `false`.

- **Comments.** The author writes the flag on the item in their author feed. The Feed Submissions server stores it when it accepts the submission, republishes it on the comment, and respects it when it publishes replies, without fetching the author feed again. To change it later, the author changes the item and re-sends the Feed Submissions webmention; Feed Submissions accepts that even when the feed allows no edits.
- **Posts.** A blog or an app that publishes the owner's feed writes the flag on posts whose author doesn't want to hear about comments.
- **Only replies.** A reply that also names the author by handle still notifies them, with a mention by name.
- **Everything.** An owner who wants no mentions at all, or no reply mentions at all, removes the link from `host-meta.json`, or lets their receiver drop them. The flag is for single items: e.g. a comment whose thread the author doesn't want to follow.

### Both

A post may mention several accounts, and may both answer and name the same one. The sender notifies each account once per post:

- If the account is the author of the answered item, it sends the reply mention only. If the answered item opted out of reply mentions, it sends a mention by name instead, if the post names the account.
- Otherwise, it sends one mention by name.
- It doesn't notify the post's own author, e.g. someone who answers their own comment or names themselves.
- It should notify at most 20 accounts per post and may ignore the rest. Receivers may treat posts with many handles as spam.

## Discovery

A mention endpoint is announced in two places:

- **In `host-meta.json`**, for a domain: it receives the mentions by name of the domain, and replies to items whose author is the domain.
- **In a feed**, for its items: it receives replies to them, and, with [Sharing and Linking](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Sharing-and-Linking.md#notifying-the-author), shares, quotes and links. It lets feeds on domains without `host-meta.json` receive mentions, and saves senders a request, since they read the feed anyway. See [In the feed](#in-the-feed).

### In host-meta.json

The sender fetches `https://<host>/.well-known/host-meta.json` ([RFC 6415](https://www.rfc-editor.org/rfc/rfc6415), JSON form) and takes the first link whose `rel` is `https://bigwide.net/ns/mention`. Its `href` is the **mention endpoint**:

```json
{
  "links": [
    { "rel": "https://bigwide.net/ns/personal-storage", "type": "application/json", "href": "https://tim.example.com/personal-storage.json" },
    { "rel": "https://bigwide.net/ns/mention", "href": "https://inbox.example.net/u/tim.example.com/mention" }
  ]
}
```

- **The domain names its endpoint.** Every domain that wants mentions must have this link. The endpoint may be on another host, e.g. a hosted inbox service.
- **No link, no mention.** If `host-meta.json` doesn't exist, isn't valid JSON or has no such link, the domain doesn't accept mentions. The sender sends nothing and doesn't report an error to its user.
- **Fetching.** Discovery uses HTTPS only, follows at most 3 redirects, only to HTTPS URLs, and only `host-meta.json` on the domain itself. The endpoint must be an absolute `https` URL.
- **Caching.** Senders cache `host-meta.json` according to its HTTP cache headers, for at most 24 hours, and cache failed discoveries for at least an hour, so that a busy group doesn't fetch the same file for every comment.
- **Not a submission endpoint.** The mention endpoint must not be the Feed Submissions `submissions` URL of any feed. A submission endpoint republishes what it receives, and a mention, e.g. a reply or a [share](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Sharing-and-Linking.md#telling-webmentions-apart), could not be told apart from a comment there.
- **Placeholder.** The relation is a URI and needs no registration. **`https://bigwide.net/ns/mention` is a placeholder** until it has a permanent home.

The link belongs to the owner, or to the system that runs their receiver. An app can't add it through a PUPS server unless the server's list of well-known paths allows the relation; the owner adds it, or the PUPS server for a receiver it runs itself.

### In the feed

A feed declares the mention endpoint for its items in JSON Feed with the extension `_mentions`, following JSON Feed's [extension rules](https://www.jsonfeed.org/version/1.1/#extensions-a-name-extensions-a):

```json
{
  "version": "https://jsonfeed.org/version/1.1",
  "title": "Tim Jansen",
  "feed_url": "https://tim.example.com/feed.json",
  "_mentions": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md",
    "url": "https://tim.example.com/pups/mention"
  },
  "items": []
}
```

In RSS, with an `atom:link` in the channel, with the same relation as in `host-meta.json`:

```xml
<atom:link rel="https://bigwide.net/ns/mention" href="https://tim.example.com/pups/mention"/>
```

- **`url`** is the endpoint, an absolute `https` URL. Senders ignore a value that isn't one. `about` should be this document's URL, which is not its final location; readers ignore its value and recognize the extension by the name `_mentions` alone.
- **The same endpoint.** If the feed's author has a mention endpoint in `host-meta.json`, the feed declares the same one. A feed whose domain has no `host-meta.json`, e.g. a blog on a host that doesn't let its users publish one, declares the endpoint of the system that receives its mentions, e.g. a comment server ([Feed Submissions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md)) or a hosted inbox.
- **All items.** The endpoint receives the mentions of every item of the feed, also of the items in its archives. A feed therefore declares one only if its items are its owner's, as in a blog, a podcast or a photo feed, also when it takes comments. A feed with posts by many people, such as a discussion group, declares none, and **comment feeds never declare one**: replies to their items go to each item's author, found through the item's account ([Replies](#replies)).
- **The feed file only.** Like Feed Submissions `submissions`, the declaration is in the feed file, not in archives ([JSON Feed Archives](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Archives.md)). A sender whose target is in an archive takes it from the feed file at the archive's `_archive.updates_url`, if that is on the same host.
- **Not a submission endpoint.** As in host-meta, the endpoint must not be the feed's Feed Submissions `submissions` URL. Senders ignore a declaration that names it.
- **First choice for items.** For a reply to an item of the feed, and for a share, quote or link of one, the sender uses the feed's endpoint, and looks up the author's account and `host-meta.json` only if the feed declares none. Mentions by name always go to the endpoint in `host-meta.json`: a handle names a domain, not a feed.
- **A claim of the feed.** Anyone can publish a feed that names someone else's endpoint. The receiver verifies every mention as usual, so a wrong declaration only sends mentions that fail verification (see [Verifying a reply](#verifying-a-reply)).

## Sending

### Request

The sender posts a webmention to the endpoint, as the [Webmention spec](https://www.w3.org/TR/webmention/#sending-webmentions) describes: a `POST` with `source` and `target`, form-encoded. Receivers should accept a JSON body with the same two fields as well.

### Source

`source` is the post that mentions the account:

- **A feed item**: the URL of the feed it is published in, plus `#` and its id (RSS `<guid>`, JSON `id`), as in Feed Submissions. Feeds that move older items into archives should use a URL that the item never leaves, like the archives of [JSON Feed Archives](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Archives.md), so that the receiver still finds it when it re-checks the mention later.
- **An HTML page**: its URL. A sender that publishes both a feed and pages should send the feed item, which the receiver can read without guessing.

### Target

| Mention | `target` | Example |
| --- | --- | --- |
| By name | the root URL of the domain | `https://tim.example.com/` |
| Reply | the `inReplyTo` of the post: feed URL + `#id` of the answered item | `https://tim.example.com/feed.json#p-12` |
| Reply to a republished comment | the comment feed that contains the comment + `#id` | `https://rm.example.org/groups/twowaves/comments/a8Kd03XpQz/comments.json#a8Kd03XpQz-k2m9x` |

The root URL is normalized as in PUPS: `https`, the host in lowercase ASCII, no port, the path `/`, no query and no fragment.

### Who sends

**The system that publishes the post sends the mention.** It is the only system that knows when the post is public, and it publishes it under its own URL. A blog engine sends mentions for the posts of the blog; an app that writes the owner's feed through PUPS sends them for the items it adds. A reader or editor that only hands the post to a publishing system doesn't send them.

**Feed submissions are mentioned by the server, not by the author.** For a comment or group post under Feed Submissions:

- **The author's system must not send mentions** for the item in the author feed: neither for its `inReplyTo`, nor for the handles in its text. The Feed Submissions webmention that submits the item is a submission, not a mention.
- **The Feed Submissions server sends them**, but only once the item has been accepted, approved by moderation where the group moderates, and republished. A rejected or still pending submission notifies no one.
- **The source is the republished item**: the server's feed + `#` + the new guid. The receiver then points the owner to the conversation, where the answers are, and not to the author feed.
- **With `republish: summary`**, the server notifies the accounts named in the republished abstract, and the author of the answered item. **With `republish: no`**, nothing is published, so the server sends no mentions; the owner of the target feed receives the submission anyway.

This way the owner gets exactly one notification, and only for what readers can actually see.

### When

- **After publishing.** The sender sends the mentions as soon as the post can be fetched at `source`. If the post is served through a cache or a CDN, it waits until the new version is visible, or the receiver won't find the item or the handle.
- **Asynchronously.** Sending must not delay publishing, and a failed mention doesn't fail the post.
- **Retries are optional.** A sender may send each mention only once, and give up when it fails. A sender that retries does so only after a network error, a `5xx` or a `429`, with a growing interval (respecting `Retry-After`), for at most a day. It doesn't retry other `4xx` answers. Retries make delivery more reliable, but a sender that retries for anyone who publishes through it can be misused to send repeated requests to a host.

### Edits and deletes

Sending mentions again after an edit or a delete is optional. Unlike the [Webmention spec](https://www.w3.org/TR/webmention/#sending-webmentions-for-updated-posts), the Mentions RFC accepts that mentions go stale: an inbox may show an old version of a post, or a post that no longer exists.

- **Edits.** When a post changes, the sender should notify the accounts that the new version mentions and that the old one didn't. It may also send the mention again to accounts that it notified before, so that the receiver updates or removes the mention.
- **Deletes.** When a post is deleted, the sender may send the mention again to every account it mentioned. The source then answers `404` or `410`, or the feed no longer contains the item, and the receiver removes the mention.
- **Limits.** Edits must not be a way to notify more people, or the same people again and again. A sender may notify each account at most once per post, over all its versions, and the limit of about 20 accounts applies to all versions together.

The same applies to a Feed Submissions server when an allowed edit or delete changes a republished item, and when moderation removes it.

## Receiving

### Response

The receiver does the cheap checks synchronously:

- `source` and `target` are absolute `http(s)` URLs, at most 2,048 characters long, and not the same.
- A target without a fragment is the root URL of a domain that this endpoint serves.
- A target with a fragment is not rejected at this point, since only fetching shows whose item it is.

A webmention with a `via` parameter is a forwarded mention, checked as described in [Forwarded mentions](#forwarded-mentions). If a check fails, it answers `400` with a JSON body with a `message`. Otherwise, it answers `202 Accepted` and verifies the mention asynchronously. It may answer `429` to senders that send too much. The sender learns nothing about the result: a mention that doesn't verify simply doesn't reach the inbox.

### Fetching the source

The receiver fetches `source` and decides by the response what it is:

- **A feed**: RSS 2.0 or JSON Feed. The receiver finds the item by the fragment, as Feed Submissions does: if it isn't in the feed, it follows `next_url` (JSON Feed) or `<atom:link rel="next">` (RSS) on the same host. If the feed has exactly one item, the fragment may be left out.
- **An HTML page**: receivers should accept HTML sources. The post is the first [`h-entry`](https://microformats.org/wiki/h-entry) of the page, with its text in `e-content` and its title in `p-name`; without one, the post is the page's `body`, and its title the page's `title`.
- **Anything else**, an error status, or a feed without the item: the mention is invalid.

### Verifying a mention by name

The target is `https://<host>/`, and the post's text, found as in [Handles](#handles), contains `@<host>`.

### Verifying a reply

The target is a feed URL + `#id`, and two things must hold:

1. **The post answers the target.** In a feed item, the value of `inReplyTo` equals the target. As in Feed Submissions, the RSS and JSON forms of the same feed count as the same target, and the fragment is compared after decoding. In an HTML page, the post contains a link to the target, or to the permalink of the target item (its `link` or `url`), preferably marked as `u-in-reply-to` or `rel="in-reply-to"`.
2. **The target is the owner's item.** One of these:
   - **On the owner's domain.** The target feed is on the owner's host, or is a feed the receiver knows the owner publishes, e.g. because the receiver is part of the owner's blog engine, or because the feed declares this receiver's endpoint as its mention endpoint ([In the feed](#in-the-feed)) and the receiver serves that feed. The item exists in it.
   - **Republished for the owner.** The target feed announces Feed Submissions `submissions`, and the item carries the owner's handle as its socialspec account. This is how replies to the owner's comments in groups and on other blogs arrive: those comments live in the server's comment feeds, not on the owner's domain. A Feed Submissions server republishes an account only after checking that it belongs to the author feed's host. The receiver fetches the target feed to check this (for a comment feed of a PUPS server, which carries no `submissions` itself, the feed file it belongs to, see [PUPS Feeds "Receiving comments"](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Feeds.md#receiving-comments)), or relies on a record of the owner's own submission, e.g. the `pubUrl` a Feed Submissions status page returned.

### Delivering

A valid mention goes into the owner's inbox, usually the inbox feed of [PUPS Inbox](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Inbox.md), with the category `mentions`. The receiver records at least:

| Field | Value |
| --- | --- |
| Kind | `mention` or `reply`. A post that answers the owner and also names them is a `reply`. |
| Source and target | As sent. |
| Author | The author's name, and their socialspec account. As in Feed Submissions, an account on the source's own host is shown as the author's; an account on another host is shown as stated by the publisher of the source, e.g. *Bob (@bob.example.net) in Two Waves*. For an HTML page, `p-author` of the `h-entry`, else the page's host. |
| Content | The post's title and text, or an excerpt, to show in the inbox. Readers open the source for the rest. |
| Dates | The post's publication date, and when the mention arrived. |

The receiver keeps one mention per source and target. A repeated webmention for the same pair updates it, or, if the post no longer verifies (the source answers `404` or `410`, the item is gone, the handle or the `inReplyTo` was removed), removes it. As in Feed Submissions, a receiver that gives up while following archive pages treats the item as not found, which removes nothing.

Senders need not send again after edits and deletes, so a stored mention may be stale. That is acceptable. A receiver may check the source again, for example when the owner opens the mention, but doesn't have to.

## Forwarded mentions

A domain that isn't a person, such as an organization or a publication, often has no inbox of its own: the people who work for it should get its mentions. Its receiver can forward them to their accounts. The forwarder doesn't verify anything itself; each recipient verifies the mention as the forwarder's own receiver would have.

### The request

The forwarder sends the webmention it received to the recipient's mention endpoint, found in the recipient's `host-meta.json` as in [Discovery](#discovery), with the same `source` and `target` and one more parameter:

```
POST https://alice.example.net/pups/mention
Content-Type: application/x-www-form-urlencoded

source=https%3A%2F%2Fbob.example%2Ffeed.json%23p17&target=https%3A%2F%2Facme.example.org%2F&via=https%3A%2F%2Facme.example.org%2F
```

`via` is the root URL of the domain whose mention it is, normalized as the root URL in [Target](#target). It is always the forwarding domain: forwarding names the domain, not the system that runs its receiver.

### Allowed senders

**A recipient accepts forwarded mentions only from the domains in its list of allowed senders**, which its owner keeps. Without the list, anyone could make a receiver fetch arbitrary sources and fill its inbox with mentions of strangers. On a PUPS server the list is `/pups/private/mention-senders.json` ([PUPS](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS.md)); other receivers keep it as they like.

### Receiving

The receiver handles a webmention with `via` like this:

1. **Synchronously:** `via` is `https://<host>/` and `<host>` is in the list of allowed senders. Otherwise it answers `403` with `{"error": "sender_not_allowed", "message": …}` and queues nothing. The other cheap checks of [Response](#response) apply, with `via`'s host in place of the owner's: a target without a fragment must be `via` itself.
2. **The target belongs to `via`:** it is `via`, or an item of a feed.
3. **It verifies the mention as `via`'s receiver would:** a mention by name names `@<host of via>`; a reply answers an item that is `via`'s by the rules of [Verifying a reply](#verifying-a-reply), with `via`'s host as the owner's host, and the feeds that `via`'s `host-meta.json` lists ([Site Profiles](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Site-Profiles.md)) counting as published on it.
4. **It delivers** as in [Delivering](#delivering), with `via` recorded, so that the inbox shows *Bob mentioned @acme.example.org*, *via acme.example.org*. PUPS Inbox items carry it as `_inbox.via`.

Repeated forwards update or remove the mention, as repeated webmentions do. A mention forwarded by two domains is two mentions, one per `via`.

**Forwarding is one hop.** A forwarder never forwards a webmention that arrived with `via`; it answers it as a receiver, or with `400` if it accepts no forwarded mentions.

### Forwarding

- **When.** The forwarder forwards every webmention that its rules route to a recipient, after its own cheap checks, including repeated ones, since that is how edits and deletes reach the recipients. It need not fetch the source.
- **Answers.** `202` means delivered to the receiver. After a network error, a `5xx` or a `429`, the forwarder may retry as in [When](#when). `403` with `sender_not_allowed` means the recipient no longer accepts it: the forwarder stops forwarding to it until a probe succeeds. Other answers are failures, not retried.
- **Testing a recipient.** Before it adds a recipient, the forwarder should send a probe: a forwarded mention whose `target` and `via` are its domain's root URL, and whose `source` is a URL of its own that serves an empty JSON Feed. `202` shows that the recipient accepts forwarded mentions from the domain; `403 sender_not_allowed` that the owner hasn't added it yet; other answers that the receiver doesn't support forwarding. The probe never verifies, so nothing reaches the inbox.
- **Limits.** Forwarding turns one webmention into one per recipient. A forwarder limits the webmentions it takes per source host and in total, as a receiver does.


A sender may run in the browser, such as an app that publishes the owner's feed through PUPS. Mention endpoints should therefore answer with `Access-Control-Allow-Origin: *`. A form-encoded `POST` needs no preflight; an endpoint that accepts JSON bodies also answers the `OPTIONS` preflight.

PUPS already serves `host-meta.json` with CORS. Other domains may not; a browser-based sender can't discover their endpoint and should leave mentions of them to a server, or skip them.

A browser-based sender may also send to an endpoint that doesn't answer with CORS headers. The form-encoded `POST` is a simple request, so a request in `no-cors` mode reaches the receiver, but the sender can't read the answer. It then treats the result as unknown and doesn't retry.

## Security considerations

**Anyone can send a mention.** The receiver trusts nothing in the request. It fetches the source and checks it, so a mention reaches the inbox only if a public post really names or answers the owner. A sender can't forge the author: the inbox shows what the source says, attributed as described in [Delivering](#delivering).

**Fetching untrusted URLs.** Both sides fetch URLs that strangers control: the receiver fetches sources, archive pages and target feeds; the sender fetches `host-meta.json` for every handle in its posts, and posts to whatever endpoint it names. Both fetch with size and time limits, refuse private and loopback addresses, follow few redirects, and never fetch their own endpoint.

**Amplification.** A post with many handles makes its sender contact many domains, and a single mention makes the receiver fetch a source. Senders limit the accounts per post, receivers verify one mention at a time per source host and limit how often they fetch from one host. Senders cache discovery, so a domain that is named often isn't flooded with requests for `host-meta.json`.

**Spam.** Mentions cost nothing to send, and anyone can publish a post that names a domain. Receivers may filter, rate-limit or require that the author is someone the owner follows. That is the inbox's business; this RFC only guarantees that every mention points to a real, public post.

**Forwarded mentions.** A forwarder can only make a recipient fetch a source, as any sender can; it can't vouch for the mention, which the recipient verifies itself. The list of allowed senders keeps strangers from forwarding at all, and the synchronous `403` lets a forwarder learn about a removed sender at once. A forwarder relays to the accounts its owner chose, so it should limit what it forwards, or it multiplies a flood of webmentions.

**Republished items.** A reply to a republished comment is accepted on the word of the server that republished it: a feed that pretends to be a Feed Submissions server could claim that an item is the owner's. The worst outcome is a reply in the inbox to an item that isn't the owner's, which the inbox shows with its real target. Receivers that want certainty accept only replies to items on the owner's domain, or to submissions they have a record of.

## Privacy considerations

- **Nothing private is sent.** The source is a public post, and the target is a public domain or item.
- **The fetches are visible.** The receiver fetches the source, so its host learns that the mention was checked. The sender fetches `host-meta.json`, so the mentioned domain learns that a post named it, even if it has no endpoint.
- **Replies to republished comments.** To check them, the receiver may fetch the group's comment feeds; the group's server sees that the owner's receiver follows the thread.

## Relation to other specs

- **Webmention.** This is a profile of Webmention. The request and the verification by fetching the source are the same. What differs: the endpoint is found in the mentioned domain's `host-meta.json`, not on the target page; the target is a domain or a feed item, not a page; the source may be a feed item. A domain may point its mention link to a generic Webmention receiver, which will accept mentions whose handle is linked to the domain's root (see [Writing handles](#handles)), and replies whose source links to the target.
- **Feed Submissions.** Both use the same request, for different purposes and at different endpoints. A Feed Submissions webmention goes to the endpoint in the target feed's `submissions`, and asks to have a comment published. A mention goes to the endpoint in `host-meta.json` or in the target's feed (`_mentions`), and asks for nothing but attention: it never publishes anything. Feed Submissions servers send mentions for what they republish.
- **ActivityPub and Mastodon.** Fediverse mentions name `user@host`, are found through WebFinger and delivered as signed activities to an inbox. Here the handle names a whole domain, the endpoint is in `host-meta.json`, and the receiver checks the post instead of a signature.
- **Identity Tokens.** Identity tokens prove that an app acts for a domain. A mention needs no such proof: the post itself is the proof, wherever it is published.

## Example: mentioned in a blog post

Alice publishes a post in her feed, through an app that writes it to `https://alice.example.com/feed/feed.000004.json` as a JSON Feed archive:

```json
{
  "id": "p-81",
  "url": "https://alice.example.com/2026/11/feeds-talk",
  "title": "Feeds are back",
  "content_html": "<p>Great talk by <a href=\"https://tim.example.com/\">@tim.example.com</a> yesterday.</p>",
  "date_published": "2026-11-19T09:00:00Z",
  "authors": [{ "name": "Alice" }]
}
```

The app finds the handle `@tim.example.com` and fetches `https://tim.example.com/.well-known/host-meta.json`:

```json
{
  "links": [
    { "rel": "https://bigwide.net/ns/mention", "href": "https://inbox.example.net/u/tim.example.com/mention" }
  ]
}
```

It sends:

```
POST /u/tim.example.com/mention HTTP/1.1
Host: inbox.example.net
Content-Type: application/x-www-form-urlencoded

source=https%3A%2F%2Falice.example.com%2Ffeed%2Ffeed.000004.json%23p-81&target=https%3A%2F%2Ftim.example.com%2F
```

The receiver answers `202 Accepted`, fetches the archive, finds `p-81`, finds `@tim.example.com` in its text, and adds a `mention` from Alice to Tim's inbox.

## Example: a reply in a discussion group

This continues the discussion group example of Feed Submissions. Alice's post in the group feed carries her account:

```json
{
  "id": "a8Kd03XpQz",
  "title": "Is RSS the better social network?",
  "_source": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
    "accounts": { "socialspec": "@alice.example.com" }
  }
}
```

Bob submits a comment from his comment feed `https://bob.example.net/appdata/app.example/comments/b7b/8ec59ab09c61ab7b.json`, with `inReplyTo` set to Alice's post. His client sends the Feed Submissions webmention to the group, and no mention. The group's server, `rm.example.org`, accepts the comment and republishes it in the post's comment feed, `https://rm.example.org/groups/twowaves/comments/a8Kd03XpQz/comments.json`:

```json
{
  "id": "a8Kd03XpQz-k2m9x",
  "content_html": "<p>Agreed, but discovery is hard.</p>",
  "authors": [{ "name": "Bob" }],
  "_source": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
    "accounts": { "socialspec": "@bob.example.net" },
    "inReplyTo": "https://rm.example.org/groups/twowaves/posts.json#a8Kd03XpQz"
  }
}
```

Now the server sends the mention. The answered item is its own post `a8Kd03XpQz`, whose account is `@alice.example.com`. It discovers Alice's endpoint, `https://alice.example.com/mention`, and sends:

```
source=https://rm.example.org/groups/twowaves/comments/a8Kd03XpQz/comments.json#a8Kd03XpQz-k2m9x
target=https://rm.example.org/groups/twowaves/posts.json#a8Kd03XpQz
```

Alice's receiver:

1. Fetches the source and finds the comment. Its `inReplyTo` equals the target.
2. Sees that the target isn't on `alice.example.com`. It fetches the group feed, which announces `_submissions`, and finds the post `a8Kd03XpQz` with the account `@alice.example.com`.
3. Adds a `reply` to Alice's inbox: *Bob (@bob.example.net) in Two Waves RSS Discussion*, answering her post.

When Alice answers Bob, her client submits her comment to the group the same way, and the server sends a reply mention to `bob.example.net`, with Bob's comment as the target.

## Conformance

**Senders**

- Send mentions only for posts they publish; for submissions, only as the server that republishes them, after acceptance and moderation, with the republished item as `source`. Never send mentions for an item in an author feed submitted under Feed Submissions.
- Find handles as in [Handles](#handles), and reply authors as in [Replies](#replies). Notify each account at most once per post, never the post's own author, and at most about 20 accounts per post.
- Send no reply mention for an answered item with `notifyReplies: false` ([Opting out](#opting-out)). As a Feed Submissions server, store and republish the flag of submitted items.
- For replies, use the mention endpoint that the answered item's feed declares, if any. Otherwise, and for mentions by name, discover endpoints through `host-meta.json`, over HTTPS, with caching; send nothing to domains without the link.
- Send `source` and `target` as defined, after the post is publicly visible, asynchronously. Retries are optional; if any, only for network errors, `5xx` and `429`, for at most a day.
- After an edit, should notify accounts that only the new version mentions. Sending again to accounts notified before, and after deletes, is optional. Edits never raise the limit of about 20 accounts per post.

**Receivers**

- Publish the endpoint in `host-meta.json` with the relation `https://bigwide.net/ns/mention`, and in the feeds whose items' mentions they receive, as `_mentions` or with an `atom:link` of the same relation; never in comment feeds.
- Accept form-encoded webmentions, answer `400` for invalid requests and `202` otherwise, and send `Access-Control-Allow-Origin: *`.
- Verify asynchronously by fetching the source: the handle for mentions by name; `inReplyTo` equal to the target, and the target being the owner's item, for replies. Accept RSS 2.0 and JSON Feed sources, and should accept HTML.
- Keep one mention per source and target; update or remove it when a repeated webmention shows a change, a `404`, a `410` or a missing item. Accept that mentions may be stale.
- Fetch with limits, refuse private addresses, and limit the rate per source host.
- Show the post without its actions: leave out `_actions` and the [Feed Actions](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Feed-Actions.md) fallback HTML (`class="without-extension-actions"`) from the content or excerpt. They belong to the system the post comes from.
- Answer webmentions with `via` with `403 sender_not_allowed`, synchronously, unless `via`'s host is in the owner's list of allowed senders; verify accepted ones as `via`'s receiver would, and record `via` with the mention. Receivers that take no forwarded mentions answer `400` or `403`.

**Forwarders**

- Forward only webmentions that passed their own cheap checks, with the same `source` and `target` and `via` set to their domain's root URL; never forward a webmention that arrived with `via`.
- Stop forwarding to a recipient that answers `403 sender_not_allowed`, until a probe succeeds. Retry only network errors, `5xx` and `429`, for at most a day.
- Limit the webmentions taken per source host and in total.

## Open questions

- **The link relation.** `https://bigwide.net/ns/mention` is a placeholder. Should it be a registered relation, or should the relation `webmention` itself be allowed in `host-meta.json`?
- **Fallback to Webmention discovery.** Should senders, for domains without the link, fall back to standard Webmention discovery on `https://<host>/` or on the answered item's page? That would reach many existing sites, but notify pages, not people.
- **Permalinks as `inReplyTo`.** rss.chat and others reply to permalinks, not to feed items. Should senders find the author of an HTML page, e.g. through its `h-entry` or a `source:account` in the feed that contains it, and send reply mentions for those too?
- **Proving the sender.** Should a sender be able to attach an identity token (Identity Tokens), so that a receiver can filter by the sending domain before it fetches anything?
- **Mentions of groups.** Should a group handle, e.g. `@twowavesandadot.blog`, notify the group's moderators, or its members? A group's receiver can do either with [Forwarded mentions](#forwarded-mentions), sending each mention to the accounts it chooses; whether groups should do so by default is open.

## License

This RFC is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
