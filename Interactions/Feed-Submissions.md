# RFC: Feed Submissions - Comments, Discussions and Reactions with Webmention

Nov 4, 2026 · @timjansen.id

Latest version on GitHub: [Feed-Submissions.md](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md) · [Change history](https://github.com/bigwide-net/RFCs/commits/main/Interactions/Feed-Submissions.md)

## Summary

This proposal lets a feed accept comments, and optionally posts and emoji reactions, from other feeds. The author first publishes the comment in an RSS or JSON feed on their own domain, then sends a [Webmention](https://www.w3.org/TR/webmention/) to the target. The server checks it and republishes it in a comment feed. It works for two kinds of targets:

- **A blog or any other feed with posts**: readers comment on its posts, and reply to each other's comments. The feed accepts comments only.
- **A discussion group**, like a subreddit or a Facebook group: the group feed accepts new posts as well as comments. Anyone can start a thread.

The proposal adds two things to RSS (namespace `https://rssmention.bigwide.net/`, prefix `rm:`) and JSON Feed:

- **`submissions`**, on the feed: where to send the webmention, the terms of service, and the rules a submission must follow (title, length, allowed HTML, comment limits, editing).
- **`commenting`**, on an item: whether the item accepts comments, and whether its author wants to be notified of replies.

A domain can also announce in its `host-meta.json` that a feed accepts posts, from everybody or only from some domains, and that this RFC is how to send them. See [Announcing in host-meta.json](#announcing-in-host-metajson).

Everything else comes from existing specs. Replies, comment feeds, counts, Markdown and accounts use the [source namespace](https://source.scripting.com/) in RSS and [JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md) in JSON Feed. The allowed formatting is [Comment HTML and Markdown](https://github.com/bigwide-net/RFCs/blob/main/HTML/Comment-HTML.md). Sending a submission is a plain webmention.

Feeds can also take [reactions](#reactions), such as 👍 or ❤️: comments of a single emoji, which the server counts instead of republishing them. This part is optional.

[rssmention](https://github.com/bigwide-net/rssmention) is the reference implementation. It supports only `republish: full`.

**Why now.** [rss.chat](https://rss.chat) shows that a feed post can carry a conversation: readers browse the comments on a post and reply to them, linked with `source:inReplyTo` and `source:comments`. But the current implementation relies on a central server, and users must register on that server before they can write a comment. This proposal allows commenting without registering anywhere. The author proves who they are by publishing the comment: on their own domain, which this RFC uses as their identity, or, for classic mentions, in their feed. The feed is where they publish, and webmention is how the comment reaches the post. What is missing is a way for a client to learn, from the target feed alone, where to submit and which rules apply. Without it, a client fails at the first comment that is too long or uses a link where links are not allowed, and the author learns why only from an error message, or from finding that the comment was not published at all, or was published with features missing.

## Why publish first, then notify

A client could simply send the comment to the server, the way a comment form on a blog does. This proposal deliberately takes a detour: the author first publishes the comment on their own domain, and the server only fetches it from there. There are two reasons for this.

**No authentication.** A server that accepts comments directly must find out who sends them. It needs accounts, passwords, e-mail confirmation or a login through a third party, and every server needs its own. Here, publishing is the proof: only whoever controls the domain, or the feed, can put an item into it. The server checks where the comment is published, not who sent the webmention, and needs no user database. The author doesn't register anywhere, and one author feed works with every server. See [Authorship](#authorship).

**The author stands behind the comment.** A comment typed into a form exists only on someone else's server. A comment in the author's feed is published by the author, under their own name and on their own domain, next to everything else they publish. That gives it more weight:

- **Accountability.** The comment becomes part of the author's public record. Readers can trace it back to its origin and see who wrote it and what else they have published. It can't be attributed to someone else, and the author can't easily disown it. Signing a text with one's own domain invites more care than an anonymous text box.
- **Clear roles.** The author is the original publisher; the server republishes, with the author's consent, what is already public, much like syndication or a quotation. This may also matter legally: in many jurisdictions, responsibility for content rests primarily with whoever first published it, and a service that republishes can be in a different position than one on whose pages the content was written. The details vary from country to country, and this proposal doesn't depend on them.
- **Ownership.** The original stays with the author. They keep a copy of everything they wrote, can edit or delete it where the server allows that (see [Edits and deletes](#edits-and-deletes)), and their comments outlive the server they were sent to.

## Roles

- **Server**: receives webmentions for one or more feeds, checks them and republishes accepted items in comment feeds. For a blog it hosts only the comments, and the blog itself can live anywhere. For a discussion group it also publishes the group feed with the posts.
- **Target feed**: a feed that announces `submissions`: a blog's feed, or a group feed.
- **Author feed**: an RSS or JSON feed on the author's domain that contains the item to submit. It may be the author's main public feed, as in classic mentions. When the target requires a socialspec account (see [Authorship](#authorship)), it usually isn't: it is typically a feed only for commenting, and a client may even create one feed per site the author comments on, or one per comment.
- **Client**: the software that writes the item into the author feed and sends the webmention. It can be a blog engine, a feed-based social app or a script.
- **Reader**: any feed reader. It shows target and comment feeds like other feeds; the extensions in this proposal only matter to it if it offers a "reply" button.

## Overview

1. The client reads the target feed and finds `submissions`: the endpoint and the rules.
2. The client publishes an item in the author feed. The item's `inReplyTo` names the target: a post in the target feed (a blog post or a group post), a comment, or, for a new post in a group, the group feed itself.
3. The client sends a webmention with `source` = author feed URL + `#guid` and `target` = the same value as `inReplyTo`.
4. The server answers `201 Created` with a status page, fetches the author feed, checks the item against the rules and republishes it under a new guid.
5. Every post and comment points to its comment feed (`source:comments`). Replies repeat steps 2–4 with that post or comment as their target.

![Sequence diagram: the client reads the target feed, publishes the item in the author feed and sends a webmention; the server answers with a status page, fetches the author feed, checks the item and republishes it in the comment feed, which readers fetch.](../diagrams/submission-flow.svg)

The diagram numbers its steps on its own. Its steps 4–6 run after the server has answered the webmention, and the client follows them on the status page (step 7, see [Response and status](#response-and-status)). For a discussion group, the target site and the submission server are the same.

## Feed: `submissions`

`submissions` describes how to submit to the feed. It may appear in the target feed and in every feed the server publishes for it: archives and comment feeds. The block holds two policies with their own rules: `posts` for starting a new discussion in the group feed, and `comments` for replying to a post or to a comment in its thread. They usually differ: in the example below, a new discussion needs a title and may be up to 8000 characters long, while a comment in that thread has no title and is limited to 4000. See [Policies](#policies).

### RSS

```xml
<rss version="2.0" xmlns:rm="https://rssmention.bigwide.net/">
<channel>
  …
  <rm:submissions>
    <rm:url>https://rm.example.org/groups/twowaves/comment</rm:url>
    <rm:tos>https://twowavesandadot.blog/discussion/tos.html</rm:tos>
    <rm:policies type="posts" minLength="10" maxLength="8000" title="required" allowLinks="true" …/>
    <rm:policies type="comments" minLength="10" maxLength="4000" title="none" allowLinks="true" … commentLimit="500" maxDepth="5"/>
    <rm:republish>full</rm:republish>
  </rm:submissions>
</channel>
</rss>
```

The namespace URI is `https://rssmention.bigwide.net/`. Readers should also accept `http://rssmention.bigwide.net/`, and match the namespace by URI, not by prefix.

### JSON Feed

`_submissions` follows JSON Feed's [extension rules](https://www.jsonfeed.org/version/1.1/#extensions-a-name-extensions-a) and JSON Feed Source's conventions:

```json
"_submissions": {
  "about": "https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md",
  "url": "https://rm.example.org/groups/twowaves/comment",
  "tos": "https://twowavesandadot.blog/discussion/tos.html",
  "policies": {
    "posts": { "minLength": 10, "maxLength": 8000, "title": "required", "allowLinks": true },
    "comments": { "minLength": 10, "maxLength": 4000, "title": "none", "allowLinks": true, "commentLimit": 500, "maxDepth": 5 }
  },
  "republish": "full"
}
```

- `about` should be this document's URL. **This is not its final location**: the URL will change once the spec has a permanent home. Readers must therefore **ignore the value of `about`**: they recognize the extension by the name `_submissions` alone. A server may also write the namespace URI (`https://rssmention.bigwide.net/`) there.
- A reader ignores fields it doesn't know and values of the wrong type.

### Fields

| JSON `_submissions` | RSS `rm:submissions` | Meaning |
| --- | --- | --- |
| `url` | `<rm:url>` | **Required.** The webmention endpoint for posts and comments. Absolute `http(s)` URL. |
| `republish` | `<rm:republish>` | **Required.** How accepted submissions are published: `full`, `summary` or `no`. See [Republishing](#republishing). |
| `tos` | `<rm:tos>` | The terms of service. Clients should show the link before the first submission. |
| `policies.posts` | `<rm:policies type="posts">` | Rules for new posts. Missing: the feed accepts no posts. See [Policies](#policies). |
| `policies.comments` | `<rm:policies type="comments">` | Rules for comments and replies to comments. Missing: the feed accepts no comments. |
| `policies.reactions` | `<rm:policies type="reactions">` | The emoji that the feed takes as reactions, as a string. Missing: the feed accepts no reactions. See [Reactions](#reactions). |

**Posts, comments or both.** A blog announces only `comments`: readers comment on the blog's posts, but can't add posts to the blog. A discussion group announces both. A feed where only some domains post, e.g. a group's announcements written by its admins, announces `posts` with the rule `restricted` (see [Restricted submissions](#restricted-submissions)), and usually `comments` for everybody. A feed with `submissions` but neither policy accepts nothing; that only makes sense temporarily, for example while a group is closed.

**Discovery.** The endpoint is also announced the standard webmention way, so generic webmention senders find it: `<atom:link rel="webmention" href="…"/>` in RSS and an HTTP `Link: <…>; rel="webmention"` header where the server can send one. Usually the webmention link names the same endpoint as `url`. A server that takes classic webmentions, which generic senders send, at an endpoint of their own may name that one instead, and keep submissions apart from them. Clients send submissions to `url` only.

**Mention endpoint.** A target feed whose posts are its owner's, such as a blog, may also declare a [mention](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md#in-the-feed) endpoint, `_mentions` in JSON Feed and `<atom:link rel="https://bigwide.net/ns/mention">` in RSS, where notifications about its posts go: replies from other feeds, and [shares, quotes and links](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Sharing-and-Linking.md). It is never the same as `url`. Comment feeds and group feeds don't declare one.

### Republishing

`republish` says what happens to an accepted submission:

- **`full`**: the server publishes the whole item in its feeds, next to the other comments, under the author's name.
- **`summary`**: the server publishes only an abstract of the text, under the author's name, and links to the rest. The republished item must therefore have a link to the full text in the author feed (`link` in RSS, `url` in JSON Feed), and the server rejects submissions without one.
- **`no`**: the server only delivers the submission to the owner of the target feed, like an email to the author of a blog. Nothing is published, and there are no comment feeds. Some blogs prefer this: they want to hear from their readers without hosting a public discussion.

A reader that finds a value it doesn't know treats it like `no` and doesn't offer to submit.

`republish` is also a statement to the client. When it is `full` or `summary`, sending the webmention means that the author agrees to the item, or its abstract, being republished. The interface makes the consequence of calling it explicit: a client must make clear to the author, before the first submission, that the comment will be published, and show the terms of service along with it.

## Policies

The policies `posts` and `comments` are flat lists of rules. (`reactions` is a plain string, see [The allowed reactions](#the-allowed-reactions).) In RSS each rule is an attribute of `<rm:policies>`, with booleans written as `true` or `false`, and numbers in digits. In JSON it is a property with a native JSON type.

A missing rule has the default value from the table below. Clients and servers must use these defaults; they never guess. Servers should still announce every rule they enforce.

| Rule | Type | Default | Meaning |
| --- | --- | --- | --- |
| `title` | `required` \| `allowed` \| `none` | `none` | Whether the item must, may or must not have a title. Comments usually use `none`; discussion groups usually require titles for posts. |
| `minLength` | integer | `2` | Minimum length of the visible text in characters. See [Content](#content). |
| `maxLength` | integer | `2000` | Maximum length of the content in characters. See [Content](#content). |
| `allowStyle`, `allowLinks`, `allowCode`, `allowQuote`, `allowImages`, `allowTables`, `allowLists`, `allowHeadlines`, `urlAutoLinking` | boolean | `false` | The Comment HTML and Markdown features that are enabled. See [Content](#content). Comment HTML extensions add features of their own, such as `allowCards` ([Sharing and Linking](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Sharing-and-Linking.md#comments-and-group-posts)). |
| `requireSocialSpec` | boolean | `false` | The author must declare a `socialspec` account, in the item or its feed, whose host is the author feed's host. This RFC then uses the domain as the author's identity; without it, the feed. See [Authorship](#authorship). |
| `restricted` | boolean | `false` | Only some domains may submit: those on a list that the server keeps. Requires `requireSocialSpec`. See [Restricted submissions](#restricted-submissions). |
| `allowEdit` | boolean \| integer | `false` | Re-sending the webmention updates the republished item: always (`true`), never (`false`), or for this number of minutes after its publication. See [Time limits](#time-limits). |
| `allowDelete` | boolean \| integer | `false` | Re-sending it after the item was removed from the author feed, or the feed answers 410, deletes the republished item: always, never, or for this number of minutes after its publication, as for `allowEdit`. A 404, or any other 4xx, deletes nothing. |
| `commentLimit` | integer | `1000` | Comments only: the maximum number of comments on one post, on all levels, replies to comments included. |
| `maxDepth` | integer | `5` | Comments only: how deep replies can be nested. Replies to a post have depth 1. |

**Extending.** Servers may add rules. Clients ignore rules they don't know, and should then simply submit and let the server decide.

### Restricted submissions

Some feeds take posts only from a few authors: a group's announcements, written by its admins; a team blog, written by its members; a newsletter with guest authors. They use this RFC like any group, with one more rule in the policy, `restricted: true`:

```json
"policies": {
  "posts": { "restricted": true, "requireSocialSpec": true, "title": "required", "maxLength": 20000, "allowLinks": true },
  "comments": { "requireSocialSpec": true, "maxLength": 4000, "allowLinks": true }
}
```

- **The list.** The server keeps the list of domains that may submit, e.g. the group's admins. The feed doesn't publish it: it can be long, and who may post is the server's business.
- **The domain is the identity.** A restricted policy needs `requireSocialSpec`, since only a domain can be on the list (see [Authorship](#authorship)). A policy with `restricted` but without `requireSocialSpec` is treated as if it had both.
- **On the server.** The author feed's host is in the `source`, so the server can reject a domain that isn't on the list synchronously, with `400` and a `message`. If it checks later, the submission fails with the code `restricted`. Everything else, the rules, moderation, edits and deletes, works as for open policies.
- **Asking with a token.** The server serves the feed with optional identity ([The server's challenge](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md#the-servers-challenge) of Restricted Feeds, `optional`): it answers with `WWW-Authenticate: Bearer identity="optional"`, and to a fetch with a read token for the feed's origin, it includes a restricted policy only if the token's domain is on the list. It confirms that it read the token with `Authentication-Info: identity="tim.example.com"`, the token's domain. For the reader, a restricted policy in a response for its domain means that the user may submit, a missing one that they may not. This holds only for a response that names the user's domain: without the header, the server didn't read the token, or a cache answered, and the policy is the one for everybody, from which the reader learns nothing. The challenge alone is no answer, since the response without a token carries it too. Who may post rarely changes, so a reader may keep the answer for a while, e.g. a week. Without a token, the server always announces the policy. A personal response is served with `Cache-Control: private` (or `no-store`) and `Vary: Authorization`, as Restricted Feeds requires.
- **When to ask.** A token tells the server who the user is. A reader therefore sends one only after the user decided to identify themselves to the server: by subscribing to the feed as themselves, or by signing in to the site, e.g. on a profile page that lists the site's feeds (see [Announcing in host-meta.json](#announcing-in-host-metajson)). It never sends a token just to find out.
- **In the client.** Until it knows, a client shows the feed as one the user can only read, and may offer to sign in. Once it knows, it offers submitting only to users who may. A client that doesn't know the rule offers submitting to everybody, which the server then rejects.

The rule works for both policies. `restricted` on `comments` limits replies to some domains too, e.g. in a group whose members talk among themselves in public. A feed that only some domains can *read* names them in `_access` ([Restricted Feeds](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md)); there, the server refuses comments from everybody else with the same code.

## Content

The content of a submission must be **Comment Markdown** or **Comment HTML**, defined in [Comment HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Comment-HTML.md). In short:

- Comment Markdown is CommonMark with tables and strikethrough, and without raw HTML. Comment HTML is a small, strict subset of HTML, and what Comment Markdown renders to.
- Paragraphs and line breaks are always allowed; the `allow*` rules above switch on optional features such as links, code, quotes or lists. Each feature covers both the HTML elements and the Markdown syntax that produces them.
- Markdown (`source:markdown`, `_source.markdown`) is preferred over HTML, and plain text is the fallback.
- A submission that breaks a rule is rejected with a reason, not repaired. The client is responsible for keeping the author within the rules: it offers only the enabled features and enforces the limits.
- Comment HTML also defines how `minLength` and `maxLength` are measured, and how the server normalizes the HTML it republishes.

## Item: `commenting`

`commenting` says whether an item accepts comments, and whether its author wants to be notified of replies.

```xml
<rm:commenting>
  <rm:allowComments>false</rm:allowComments>
  <rm:notifyReplies>false</rm:notifyReplies>
</rm:commenting>
```

```json
"_commenting": {
  "about": "https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md",
  "allowComments": false,
  "notifyReplies": false
}
```

| JSON `_commenting` | RSS `rm:commenting` | Default | Meaning |
| --- | --- | --- | --- |
| `allowComments` | `<rm:allowComments>` | `true` | Whether the item accepts comments. |
| `notifyReplies` | `<rm:notifyReplies>` | `true` | Whether the item's author is notified of replies to it, with a reply mention ([Mentions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md)). |

**`allowComments` defaults to `true`.** If the feed has `submissions` with a `comments` policy, every item accepts comments unless it says `false`. Items don't need `commenting` to be open for comments.

It is used in both directions:

- **In a target feed**, on posts: `false` means the post is closed, for example by its author or a moderator. Clients should hide the reply button, and the server rejects comments with `400`.
- **In an author feed**, on a submitted post: `false` asks the server to publish the post with comments disabled.

**`notifyReplies` defaults to `true`.** When someone replies to an item, the server that republishes the reply notifies the item's author ([Mentions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md#replies)). `false` opts out:

- **In an author feed**, on a submitted item: the author doesn't want to hear about replies to this comment or post. The server republishes the item with `notifyReplies: false`, and sends no reply mentions for it. A client may let the author choose for each comment, or write `false` on every item if the author never wants reply mentions.
- **In a target feed**, on any item, republished or not: senders don't send reply mentions to the item's author. The flag covers replies only. A reply that also names the author by handle still notifies them, with a mention by name.

The author changes their mind by changing the item and re-sending the webmention. See [Edits and deletes](#edits-and-deletes).

Both fields must be booleans in JSON and `true` or `false` in RSS. Readers ignore other values, and then use the default.

## Announcing in host-meta.json

A domain lists its feeds in its `host-meta.json`, with the link relation `https://bigwide.net/ns/feed` of [Site Profiles](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Site-Profiles.md#feeds). A feed that accepts posts looks like every other feed there, and a reader would learn that it does only by loading it. Two link properties say it up front, so that a reader or a page can show a group as a group, e.g. with a *New post* button, before it fetches anything. Site Profiles owns the properties and their values; this section says what they mean for feed submissions. A domain that hosts a forum says so with the profile type `forum`.

| Property | Value | Meaning |
| --- | --- | --- |
| `https://bigwide.net/ns/posting` | `open` | Everybody may post to the feed, like in a discussion group. |
| | `restricted` | Only some domains may post, those on a list that the feed's server keeps, e.g. a group's announcements written by its admins. |
| `https://bigwide.net/ns/posting-via` | a space-separated list of mechanisms | How to post. `feed-submissions` is this RFC. |

A discussion group and the announcements of a group, as a forum lists them:

```json
{
  "links": [
    {
      "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json",
      "href": "https://rm.example.org/groups/twowaves/posts.json",
      "titles": { "default": "Two Waves RSS Discussion" },
      "properties": { "https://bigwide.net/ns/posting": "open", "https://bigwide.net/ns/posting-via": "feed-submissions" }
    },
    {
      "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json",
      "href": "https://rm.example.org/groups/twowaves-news/posts.json",
      "titles": { "default": "Two Waves Announcements" },
      "properties": { "https://bigwide.net/ns/posting": "restricted", "https://bigwide.net/ns/posting-via": "feed-submissions" }
    }
  ]
}
```

- **Only posts.** The properties are about new posts, the feed's own items. Comments belong to its posts, and readers find out about them in the feed, also in feeds without the properties.
- **The feed has the details.** The endpoint, the terms of service and the rules are in the feed's `submissions`, never in `host-meta.json`. A reader that wants to post loads the feed and follows its policies. Where the two disagree, the feed wins: a link may be outdated, or added by hand.
- **`posting`** is `open` or `restricted`. A link without it says nothing about posting. Readers treat an unknown value like `restricted`. For a `restricted` feed, a reader that the user signed in to the site with can ask the feed whether the user may post (see [Restricted submissions](#restricted-submissions)), and then show it as a feed the user can post to, or only read. `restricted` corresponds to the policy rule `restricted` (see [Restricted submissions](#restricted-submissions)). The name follows the access level `restricted` of [Restricted Feeds](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md#access-levels), with the same meaning for posting that it has for reading: a list that the server keeps.
- **`posting-via`** names the mechanisms, in order of preference, as tokens separated by spaces. This RFC defines `feed-submissions`: a webmention to the `url` of the feed's `submissions`. Other specs may define more, e.g. for posting through the owner's own server. A reader uses the first mechanism it knows, and shows the feed like any other feed if it knows none. `posting` without `posting-via` means nothing.
- **Reading is separate.** Who may read a feed is announced with `https://bigwide.net/ns/access` ([Restricted Feeds](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md#announcing-a-feed)). The two combine: a private group is `access: restricted` with `posting: open`, and then everybody who may read it may post. A server that combines them checks both.
- **Not a lock.** Like `access`, the properties only describe the feed. The server enforces its policies whether a link announces them or not.

The link usually sits in the `host-meta.json` of the server that hosts the group, e.g. a forum. A site may also list a group on another server in its own `host-meta.json`, with the same properties.

## Reading in the client: CORS

Discussions change fast. A group feed gets new posts and an active thread new comments within minutes, sometimes seconds. Many feed readers fetch feeds on a server and refresh them every 30 or 60 minutes. That works for blogs, but not for a conversation: by the time the reader shows a comment, the thread has moved on, and an author who replies can't see the answers to their own comment.

Feeds that carry a discussion are therefore meant to be **fetched by the client itself**, typically in the browser, whenever the user opens or refreshes a thread. For that to work, these feeds **must** allow cross-origin reading with [CORS](https://fetch.spec.whatwg.org/#http-cors-protocol), for every origin:

```
Access-Control-Allow-Origin: *
```

This applies to:

- **Target feeds**: a group feed, and a blog's feed that announces `submissions`. The client reads the rules and the posts from them.
- **Comment feeds** and **archives** that the server publishes.
- **The webmention endpoint and the status pages**, so that a browser-based client can submit and follow the result. The endpoint must also send `Access-Control-Expose-Headers: Location`, because the client needs the status page URL from `Location`. A form-encoded `POST` is a [simple request](https://fetch.spec.whatwg.org/#cors-safelisted-request-header) and needs no preflight; a server that accepts JSON bodies must also answer the `OPTIONS` preflight.

Use `*`, not a list of known origins: any client on any site must be able to read the feeds. The feeds are public and the requests carry no credentials, so `*` exposes nothing that isn't already public.

Author feeds are fetched by the server, not the client, and don't need CORS for this proposal.

### Repeated requests

A feed that announces `submissions` accepts being fetched much more often than an ordinary feed. While a user is looking at the feed or one of its threads, and while they are writing or have just sent a post or comment, clients **may** request the feed again and again, typically about once a minute, to show new posts, comments and changed rules. A feed reader that fetches feeds on its server may do the same on the user's behalf: when the client sees posts that the server doesn't have yet, it asks the server to fetch the feed now instead of at its next scheduled time. This applies to the target feed, its comment feeds and its archives.

Clients that request a feed repeatedly:

- stop when the user leaves the feed or thread, or the page is hidden,
- send conditional requests where they can,
- request the same feed at most about once a minute per user; a server that fetches on behalf of its users at most about once every few minutes per feed, however many of them ask.

Feeds that are fetched often should be cheap to fetch. Servers should support conditional requests (`ETag` or `Last-Modified`) and keep caching times short, a few seconds to a minute, so that a client's refresh shows new comments right away.

## Submitting

The client publishes the item in the author feed, then sends a webmention as the [Webmention spec](https://www.w3.org/TR/webmention/#sending-webmentions) describes: a `POST` to `url` with `source` and `target`, form-encoded. Servers should accept a JSON body with the same two fields as well.

```
POST /groups/twowaves/comment HTTP/1.1
Host: rm.example.org
Content-Type: application/x-www-form-urlencoded

source=https%3A%2F%2Fbob.example.net%2Ffeed.xml%23c-17&target=https%3A%2F%2Frm.example.org%2Fgroups%2Ftwowaves%2Fposts.xml%23a8Kd03XpQz
```

### Author feeds

Author feeds are **RSS 2.0 or JSON Feed**. Atom is not supported: two formats are enough. RSS because it is by far the most widespread, JSON Feed because it is the easiest to produce and to parse.

When the target requires a socialspec account, an author feed only needs to be on the author's domain (see [Authorship](#authorship)). It can then be a feed that exists just for commenting, one per site or one per comment, and doesn't need to be listed or linked anywhere. Clients should use such feeds for comments rather than the author's main feed, whose readers follow the author's posts, not every comment they write elsewhere. [PUPS Feeds](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Feeds.md#comment-feeds) recommends a layout for clients that write through a Personal Upload Server: one feed per target site and hour. The server reads it when it receives the webmention, and again when the author re-sends the webmention to edit or delete the item, so it must be readable whenever the author wants to do that. Once it answers 404 or another error, the comment can no longer be edited by webmention, and stays as it was published; an author who wants their comments gone answers 410 instead (see [Edits and deletes](#edits-and-deletes)).

### Source

`source` is the author feed's URL plus `#` and the item's guid (RSS `<guid>`, JSON `id`), percent-encoded where needed. If the feed has exactly one item, the fragment may be left out. The server fetches the feed, not an HTML page, and finds the item by its guid.

### Archived items

Feeds that keep only their newest items often move older ones into archive pages. The item that `source` names may therefore no longer be in the feed at that URL, but in a page linked from it. (Authors can avoid this by using the URL of a page the item never leaves as `source`, such as the archives of [JSON Feed Archives](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Archives.md).) `source` doesn't change when that happens: it always names the feed the item was published in.

- If the item is not in the fetched feed, the server follows the feed's pagination and archives and looks for the guid there: `next_url`, and in a feed file with archives `_archive.archive_url` ([JSON Feed Archives](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Archives.md)), in JSON Feed; `<atom:link rel="next">` and `<atom:link rel="prev-archive">` ([RFC 5005](https://www.rfc-editor.org/rfc/rfc5005)) in RSS. It goes on from page to page until it finds the item or reaches the end.
- It follows only pages on the same host as `source`, never one it has seen already, and fetches each with the same limits as the author feed.
- The server is free to give up after a limit of its choice, e.g. a number of pages or an amount of time. Servers should follow at least 10 pages.
- **Giving up is not a delete.** If the server gives up before it reaches the end of the chain, or a page of the chain can't be read, it treats the item as not found (`item-not-found`), never as deleted (see [Edits and deletes](#edits-and-deletes)).

In practice this rarely matters: a webmention is sent right after the item is published, when it is at the top of the feed. It matters for edits and deletes of older items.

### Target and `inReplyTo`

Posts and comments are referenced by **the feed that contains them plus `#guid`**. This works for items that have no page of their own and makes the containing feed easy to find.

| Submission | `target` | Example |
| --- | --- | --- |
| Comment on a blog post | the blog's feed + `#post-guid` | `https://alice.example.com/feed.xml#post-42` |
| Comment on a group post | the group feed + `#post-guid` | `https://rm.example.org/groups/twowaves/posts.xml#a8Kd03XpQz` |
| Reply to a comment | the comment feed that contains the comment + `#comment-guid` | `https://rm.example.org/…/comments/a8Kd03XpQz/comments.xml#a8Kd03XpQz-k2m9x` |
| New post in a group | the group feed, without fragment | `https://rm.example.org/groups/twowaves/posts.xml` |

- The item in the author feed must have `inReplyTo` (`source:inReplyTo`, `_source.inReplyTo`) with the same value as `target`. This is the link from source to target that webmention requires, and it lets readers of the author feed show the reply in context.
- The item should also name the target feed in `inReplyTo`: its URL as `feedUrl` (the target without `#guid`) and a title as `feedTitle` ([JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md), `<source:inReplyTo feedUrl feedTitle>`). A reader then shows "In reply to Alice's blog" instead of a bare URL. For a post, the title is the feed's. For a comment, it is the comment's own title; a comment without one gets no `feedTitle`, and the reader names it, e.g. "In reply to a comment by Bob", since the title of a comment feed says little. The server compares only the value with `target`.
- If a feed is published as both RSS and JSON Feed, the two count as the same target. The server compares them after decoding the fragment.
- A client finds the comment feed of a post or comment in its `comments.feedUrl` (`source:comments feedUrl`). Adding `#guid` gives the target for a reply. For a blog, the server publishes the comment feeds, and the blog's posts point to them with `source:comments`.
- A post that is in an archive may also be targeted through the archive feed: `…/archive/posts-3.xml#a8Kd03XpQz`. New posts must target the group feed itself.

### Authorship

Anyone can send a webmention for any feed. Who wrote a submission is established by where it is published, in one of two ways, depending on `requireSocialSpec`:

**With `requireSocialSpec`: the domain is the identity.** This RFC then uses the domain of the author feed as the author's identity. The author names that domain with a [socialspec](https://socialspec.org) account in the item or in the author feed: `<source:account service="socialspec">@alice.example.com</source:account>` in RSS, `_source.accounts.socialspec` in JSON Feed. The account's host name must be the author feed's host name: `@alice.example.com` for `https://alice.example.com/feed.xml`. A submission without an account is rejected (`socialspec-missing`), and so is one whose account is on another host (`socialspec-mismatch`).

Because the identity is the domain, not the feed, the author can submit from any feed on it: a feed only for comments, one per site, or one per comment (see [Author feeds](#author-feeds)). All of them are the same author.

**Every author needs their own domain or subdomain.** This RFC uses the domain as the author's identity. Shared hosts, where many users publish under one host name, can't prove authorship this way. This is deliberate: it is what allows servers not to identify users any further. Whoever gave the author a domain or subdomain has already identified them, and the server doesn't need to repeat that with accounts, passwords or e-mail addresses.

**Without `requireSocialSpec`: the feed is the identity.** Any feed can submit, and readers identify the author by the author feed, together with the name in the item. This mostly makes sense for classic mentions, where people comment from their main feed. A socialspec account is optional. If the item or its feed declares one, the server republishes it only if its host matches the author feed's host, and leaves it out otherwise, so a feed never shows an unverified account.

### What is republished

The server copies the title, the content (both HTML and, if given, Markdown), the author's name (`dc:creator`, `author`, `authors[0].name`), the item's `link`/`url`, the verified account and `notifyReplies: false`. It assigns a new guid. The publication date is the item's own if that is close to the time of submission (rssmention allows 30 minutes) and the time of submission otherwise, so authors can't backdate or pin posts.

The server copies no actions: neither the item's `_actions` nor the fallback HTML for them, the elements with the class `without-extension-actions` ([Feed Actions](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/Feed-Actions.md) "Fallback HTML"), which it removes from the content with everything they contain. They lead to the system the submission comes from, not to the target, and an owner who reviews the submission would take them for the server's own.

**No "In reply to …" line and no card.** A republished comment carries only `inReplyTo`: readers show it in its thread, below what it answers, and the server adds nothing to its content ([JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md) "Replies in readers without `inReplyTo`"). A reply in its author's regular feed starts with a share card of the answered post; submitted as it is, that card is content like any other, accepted only where the policy has `allowCards` ([Sharing and Linking](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Sharing-and-Linking.md#comments-and-group-posts)). Clients therefore submit comments from comment feeds, as [Author feeds](#author-feeds) recommends, without a card.

## Response and status

The server does the cheap checks synchronously: syntax, whether the target exists and accepts comments, limits and nesting depth. If one fails, it answers `400` and a JSON body with a `message`. If they pass, it answers `201 Created` with the status page in `Location`, and processes the submission asynchronously:

```
HTTP/1.1 201 Created
Location: https://rm.example.org/groups/twowaves/status/a8Kd03XpQz-k2m9x
Content-Type: application/json

{"status":"waiting","guid":"a8Kd03XpQz-k2m9x","statusUrl":"https://rm.example.org/groups/twowaves/status/a8Kd03XpQz-k2m9x"}
```

`guid` is the guid the item will have when it is republished. The status page returns one of these objects:

| `status` | Other fields | Meaning |
| --- | --- | --- |
| `waiting` | | Not processed yet. Poll again after a few seconds. |
| `pending` | | Accepted by the checks, and waiting for a moderator. Stop polling; the comment appears in the comment feed once it is approved. |
| `success` | `pubDate`, `pubUrl` | Accepted. `pubUrl` is the containing feed + `#guid`; it is missing if `republish` is `no`. |
| `deleted` | | The resubmission deleted the item. |
| `failure` | `code`, `text` | Rejected. `text` is a human-readable reason to show the author. |

Status pages are short-lived: rssmention keeps them for at least an hour. Clients should not rely on them after that, and should read the comment feed instead.

**Failure codes.** Clients can show `text` without knowing `code`. Codes let them react, for example by highlighting the title field:

| Code | Meaning |
| --- | --- |
| `fetch-failed` | The author feed could not be fetched or did not return 2xx. |
| `invalid-feed` | The author feed is neither RSS 2.0 nor JSON Feed. |
| `item-not-found`, `ambiguous-source` | No item with the guid, or several items and no `#guid`. |
| `in-reply-to-missing`, `in-reply-to-mismatch` | `inReplyTo` is missing or differs from `target`. |
| `socialspec-missing`, `socialspec-mismatch` | See [Authorship](#authorship). |
| `title-required`, `title-not-allowed`, `title-too-long` | The `title` rule. |
| `empty-content`, `too-short`, `too-long`, `malformed-html`, `forbidden-element`, `bad-nesting`, `missing-attribute`, `invalid-url`, `url-too-long`, `link-text-too-long`, `weird-formatting` | Content rules, see Comment HTML. Servers may define more content codes. |
| `comments-disabled`, `comment-limit`, `max-depth`, `target-gone` | The target no longer accepts the comment. |
| `link-missing` | `republish` is `summary` and the item has no link to its full text. |
| `edit-not-allowed` | The source was submitted before, `allowEdit` doesn't allow the edit, or not anymore, and more than `notifyReplies` changed. Also if the server doesn't take a deleted item again. |
| `moderation-rejected`, `moderation-unavailable` | The server's moderation rejected the item, or could not run. |
| `restricted` | The policy is `restricted`, and the author's domain isn't on the server's list. See [Restricted submissions](#restricted-submissions). |
| `reaction-not-allowed` | The submission is a reaction, but not one of the feed's `reactions`. See [Reactions](#reactions). |

## Edits and deletes

The server remembers which source became which guid. Sending a webmention for the same `source` again:

- **updates** the republished item if `allowEdit` allows it. The target must stay the same; the item keeps its guid and publication date, and gets a `date_modified`.
- **deletes** it if `allowDelete` allows it and the author feed answers 410, or no longer contains the item: neither the feed nor any of the pages linked from it (see [Archived items](#archived-items)). A server that gave up before the end of the chain doesn't delete. What happens to the replies is up to the server, see [Replies to a deleted comment](#replies-to-a-deleted-comment).
- is rejected if neither is allowed, with `400`, or with `edit-not-allowed` on the status page.

**Only a 410 or a readable feed deletes.** A delete needs a deliberate signal from the author: either the author feed, and every page of the chain the server follows, answers `2xx` with a valid RSS 2.0 or JSON Feed and none of them contains the item (an empty feed is fine), or the author feed answers `410 Gone`. Everything else deletes nothing and changes nothing, neither the published comment nor a submission waiting for a moderator: `404` and every other `4xx` but `410`, `5xx`, timeouts, and documents that aren't feeds. The status page reports `fetch-failed` or `invalid-feed`. There are two reasons:

- **Broken sites.** A site that is down, moved or misconfigured answers `404`, `403` or `5xx` for a while. If that deleted comments, one bad deployment would delete every comment its author ever wrote. A `410` is never an accident: a server only answers it when told to.
- **Old feeds.** Authors and their clients should be free to clean up: remove old comment feeds, move to another host, or stop publishing a feed. If a missing feed meant a delete, they would have to keep every feed with a comment in it forever.

To delete a comment, the author removes the item from the feed, keeps the feed, and re-sends the webmention; after the server reported `deleted`, the feed may go. To delete every comment of a feed at once, the author's server answers `410` for it, and the author re-sends the webmentions.

**Changing `notifyReplies`** is always allowed: a resubmission that changes nothing but `notifyReplies` updates the republished item even if `allowEdit` doesn't allow edits, or not anymore, and needs no moderation. This is how an author mutes the replies to a comment after it was published. Since that only shows after fetching the author feed, a server that knows the source was republished accepts the webmention with `201`, and reports `edit-not-allowed` on the status page if more than `notifyReplies` changed.

### Time limits

If comments can be changed forever, a discussion can lose its sense years later: an answer then responds to something that nobody wrote. A server can therefore allow edits and deletes only for a while. The value of `allowEdit` or `allowDelete` is then a number of minutes instead of `true`, e.g. enough to correct a typo:

```json
"comments": { "allowEdit": 15, "allowDelete": 60 }
```

```xml
<rm:policies type="comments" allowEdit="15" allowDelete="60"/>
```

- **The value** is an integer that is not negative. `0` is the same as `false`. Anything else that is neither a boolean nor such an integer counts as the default, `false`.
- **The time starts** with the publication date of the republished item (`date_published`, `pubDate`) in the server's feed. An edit doesn't start it again.
- **What counts is when the webmention arrives**, not when the server processes it, or when a moderator approves the edit.
- **While a submission waits** for a moderator, it isn't published, and the limit doesn't apply. With `false` or `0`, the server decides whether it can still be changed.
- **Too late.** A late edit fails with `edit-not-allowed`. A late delete fails with `item-not-found` or, if the author feed answered `410`, possibly with `fetch-failed`. The `text` should say that it is too late. The republished item stays as it is, even if the original is gone.
- **Only for authors.** The limits don't bind the server's owner and moderators, who can remove an item at any time.
- **Clients** offer *Edit* and *Delete* only as long as the policy allows it. They compute the end from the item in the server's feed, and may say how much time is left. A client that knows only booleans should treat a number as `false`.

The server may be obliged to delete an item later than its policy says, e.g. by data protection laws. How authors ask for that is outside this proposal.

### Replies to a deleted comment

A deleted comment may have replies, by other authors. **What happens to them is implementation-specific**: this proposal doesn't require a behavior, and clients must not rely on one. A server may, for example:

- **Keep them below a stub.** The server replaces the comment with an item that only says that a comment was deleted. The replies stay where they are, and keep their addresses. This is recommended: otherwise, one author can remove what others wrote.
- **Delete them** together with the comment.

A stub is an ordinary item to readers, which show it like a comment. Servers that keep one should:

- keep the comment's guid, its publication date, `inReplyTo` and `comments`, so that the thread stays intact, and set `date_modified`;
- remove everything else that the author wrote or that identifies them: text, title, Markdown, links, name and accounts, and also the reactions;
- write a short text such as *This comment was deleted.* and a placeholder as the author's name, e.g. `[deleted]`;
- take no more replies and reactions to it (`target-gone`), and say so with `"allowComments": false`. The authors of the existing replies can still edit and delete them;
- report `deleted` on the status page, also if the author sends the webmention again;
- remove the stub when its last reply is gone.

```json
{
  "id": "k2m9x",
  "content_html": "<p><em>This comment was deleted.</em></p>",
  "authors": [{ "name": "[deleted]" }],
  "date_published": "2026-03-02T10:00:00Z",
  "date_modified": "2026-03-02T10:20:00Z",
  "_source": {
    "inReplyTo": { "value": "https://alice.example.com/feed.json#47", "feedUrl": "https://alice.example.com/feed.json" },
    "comments": { "feedUrl": "https://comments.example.org/k2m9x.json", "count": 2 }
  },
  "_commenting": { "allowComments": false }
}
```

A stub counts as a comment, in `count` and `total` as well as for `commentLimit`, since readers find it in the feed.

## Capped counts

A server may stop counting at a limit it chooses, so that it doesn't have to keep and update large numbers. It then writes the count as the limit followed by `+`: **`"100+"`** means *100 or more*. This applies to every count that a Feed Submissions server publishes:

- the comment counts `count` and `total` of `_source.comments` ([JSON Feed Source](https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md#item-comments)), and `count` of `<source:comments>` in RSS;
- [reaction counts](#reaction-counts);
- the share counts of [Sharing and Linking](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Sharing-and-Linking.md#share-counts).

The syntax:

- **Always a number followed by `+`**: one or more digits without sign, leading zeros or spaces, then `+`, e.g. `"99+"` or `"100+"`. In JSON, a capped count is a string; an exact count stays an integer. In RSS, it is the attribute's value: `<source:comments count="500+" feedUrl="…"/>`.
- **Exact below the limit.** A server writes integers until it reaches its limit, and `N+` from then on. It uses the same `N` for the same kind of count, so that readers see the same cap everywhere.
- **What it means.** `N+` says that the server counted at least `N`, and stopped. It doesn't say how many there are. Comments beyond `N` may still exist in the comment feed, and a server that stopped counting shares or reactions may also stop accepting them; it says so in its own rules.
- **`total` and `count`.** `total` is never less than `count`: if `count` is capped, `total` is capped too, with the same `N`.

**Readers** accept integers and `N+` strings alike, and show `N+` as it is, e.g. *100+ comments*. Readers that know only integers often still work: `parseInt("100+")` in JavaScript gives `100`. Anything else, such as `"+100"`, `"100 +"` or `"many"`, is invalid and ignored, as JSON Feed Source ignores counts that are not non-negative integers.

## Reactions

A feed can also take emoji reactions, such as 👍, ❤️ or 😂. Readers can react to posts and to comments, and the feeds show how many reactions of each kind an item has. Reactions are optional, for servers as well as for clients: a feed takes them only if it says so. They add two small things and nothing else:

- **The allowed reactions**, a string of emoji in the feed's `_submissions`: `"reactions": "👍❤️😂"`. Every feed chooses its own.
- **The counts**, on every item: `"_reactions": { "👍": 3, "❤️": 1 }`.

Sending a reaction needs no new mechanism. **A reaction is a comment that consists of a single allowed emoji.** The author publishes it in their author feed and sends a webmention, exactly as for comments. The server doesn't republish it as a comment, but records which socialspec account gave it, and counts it. Each account has at most one reaction per item: a new reaction replaces the previous one, and an empty comment removes it.

The protocol gives reactions no names, labels or meanings. An emoji is its own name, and what it means is up to the people who use it.

**Why.** Reacting is the smallest form of participation. Every social network lets people like a post without writing anything, and many let them choose among a few emoji. Without it, people write "+1" and "Thanks!" comments, which feeds such as rssmention keep out with a minimum length, or they say nothing at all, and authors never learn that anyone read them. Submissions already have everything a reaction needs: an identity, a way to send it, and edits and deletes. What is missing is a way to say which emoji a feed takes, and where to show the result.

### Goals and non-goals of reactions

**Goals**

- Reactions to posts and to comments, with emoji that each feed chooses.
- Nothing new for clients to send: a reaction is an ordinary submission.
- Counts in the feed itself, so that a reader can show them without fetching anything else.
- Graceful behavior everywhere: a client that doesn't know reactions can still react, by sending a one-emoji comment, and a reader that doesn't know them shows no counts but loses nothing.

**Non-goals**

- **Several reactions per account and item.** One is enough, and keeps servers and clients simple. An author changes their reaction by sending another one.
- **Who reacted.** Feeds publish only the counts, never the authors of reactions. See [Privacy of reactions](#privacy-of-reactions).
- **Named or custom reactions.** No images, names or labels. A feed that wants a "Like" button shows 👍.
- **Notifications.** Reactions send no [mentions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md) and don't appear in the owner's [inbox](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Inbox.md). See [Open questions](#open-questions).

### The allowed reactions

A feed that accepts reactions lists them in its `_submissions`, as the policy `reactions`, next to `posts` and `comments`. The policy is a single string with the allowed emoji:

```json
"_submissions": {
  "about": "https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md",
  "url": "https://rm.example.org/groups/twowaves/comment",
  "policies": {
    "posts": { "title": "required", "maxLength": 8000, "requireSocialSpec": true },
    "comments": { "maxLength": 4000, "requireSocialSpec": true },
    "reactions": "👍❤️😂😮"
  },
  "republish": "full"
}
```

In RSS, it is a `rm:policies` element of the type `reactions`, with the string as its content:

```xml
<rm:submissions>
  <rm:url>https://rm.example.org/groups/twowaves/comment</rm:url>
  <rm:policies type="posts" title="required" maxLength="8000" requireSocialSpec="true"/>
  <rm:policies type="comments" maxLength="4000" requireSocialSpec="true"/>
  <rm:policies type="reactions">👍❤️😂😮</rm:policies>
  <rm:republish>full</rm:republish>
</rm:submissions>
```

- **Each grapheme cluster is one reaction.** The string is split into user-perceived characters ([Unicode UAX #29](https://www.unicode.org/reports/tr29/), e.g. `Intl.Segmenter` in JavaScript), so that emoji made of several code points, such as ❤️ or 👨‍👩‍👧, count as one. Whitespace is ignored, and so is a repeated reaction.
- **Order.** The string gives the order in which readers offer the reactions and show their counts.
- **Few.** Feeds should offer only a few reactions. Readers may show only the first 20.
- **Missing.** A feed without the policy accepts no reactions, and a one-emoji comment to it is an ordinary comment. A value that is not a string, or an empty string, is treated as missing.
- **Posts and comments.** The policy covers reactions to posts and to comments alike. A feed that takes no comments can still take reactions.
- **Where.** Like the rest of `_submissions`, the policy appears in the target feed and in every comment feed that the server publishes for it.

### Sending a reaction

A reaction is a comment, sent exactly as described in [Submitting](#submitting): the client publishes an item in the author feed, with `inReplyTo` set to the post or comment it reacts to, and sends a webmention with that item as `source` and the same post or comment as `target`. The only difference is the content: it is a single emoji from the feed's `reactions`.

```json
{
  "id": "r-5",
  "date_published": "2026-12-12T09:14:00Z",
  "content_text": "👍",
  "_source": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
    "accounts": { "socialspec": "@bob.example.net" },
    "inReplyTo": {
      "value": "https://rm.example.org/groups/twowaves/posts.json#a8Kd03XpQz",
      "feedUrl": "https://rm.example.org/groups/twowaves/posts.json",
      "feedTitle": "Two Waves RSS Discussion"
    }
  }
}
```

```
source=https://bob.example.net/appdata/app.example/comments/b7b/8ec59ab09c61ab7b.json#r-5
target=https://rm.example.org/groups/twowaves/posts.json#a8Kd03XpQz
```

#### What makes a submission a reaction

**A feed that accepts reactions takes no comments shorter than two characters**: its `comments` policy has an implicit `minLength` of at least 2, whatever it announces. That leaves the shorter submissions for reactions, and the length of the **visible text** ([Comment HTML](https://github.com/bigwide-net/RFCs/blob/main/HTML/Comment-HTML.md#length), the text that `minLength` counts) decides, counted in grapheme clusters:

| Visible text | The submission is |
| --- | --- |
| Empty | A **removal** of the account's reaction to the target. |
| One character | A **reaction**. It must be one of the allowed reactions; anything else is rejected with `reaction-not-allowed`. |
| Two or more characters | A **comment**, checked against the `comments` policy as usual. |

- **Comparing emoji.** Before comparing, the server removes the variation selectors U+FE0E and U+FE0F and the skin tone modifiers U+1F3FB–U+1F3FF, from the text and from the allowed reactions. ❤ and ❤️ are the same reaction, and so are 👍 and 👍🏽. The server counts the reaction under its spelling in the policy.
- **Titles** are ignored. A reaction should have none.
- **Images.** A comment that is only an image has no visible text, so in a feed with reactions it is a removal, not a comment. Such comments need a `minLength` of 0 (Comment HTML), which a feed with reactions can't have.
- **A feed without the policy** treats every submission as a comment: an empty one is rejected with `empty-content`, and a one-character one is checked against `minLength`.

#### Authorship of reactions

**A reaction always needs a socialspec account**, as if the policy had `requireSocialSpec` ([Authorship](#authorship)): the item or its author feed names an account whose host is the author feed's host, e.g. `@bob.example.net` for `https://bob.example.net/…`. The server rejects a reaction without one (`socialspec-missing`), or with one on another host (`socialspec-mismatch`), even if the `comments` policy doesn't require it for comments.

**The account is the author.** The server records which account gave which reaction to which item. All author feeds on `bob.example.net` are the same account, so it doesn't matter from which feed a reaction comes: clients that write one comment feed per site and hour ([PUPS Feeds](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Feeds.md#comment-feeds)) still have one reaction per item. A reaction can't be counted twice, because a second reaction of the same account to the same item overwrites the first.

A reaction must also pass the `restricted` rule of the `comments` policy, if it has one ([Restricted submissions](#restricted-submissions)).

#### One reaction per account

Each account has at most one reaction per item. The server records, for every item, the reaction of each account, and counts them.

- **Change**: a new reaction from the same account to the same target replaces the old one. It doesn't matter whether it comes from a new item, as clients usually send it, or from the old item, edited.
- **Remove**: an empty submission from the account to the target removes its reaction. An empty submission from an account without a reaction changes nothing, and succeeds. It needs a socialspec account like a reaction.
- **Delete of the item**: re-sending the webmention for the item that set the account's current reaction, after it was removed from the author feed or the feed answers `410`, removes the reaction too, under the rules of [Edits and deletes](#edits-and-deletes). For other items of the account, this changes nothing.
- **Always allowed**: changing and removing reactions doesn't depend on `allowEdit` and `allowDelete`, which apply to comments.
- **Order**: the server processes submissions one at a time per target feed, and the last one it processes wins. Clients therefore send the webmention only for the account's newest reaction to an item, never again for older ones.

The old items stay in the author feed, or may be removed: only the latest submission counts.

#### What the server checks

- **Like a comment**: the target exists and accepts comments, `inReplyTo` matches the target, and the authorship rules. An item with `allowComments: false` takes no new reactions, and the server rejects them with `comments-disabled`; its counts stay.
- **Not like a comment**: `commentLimit`, `maxDepth`, the content rules and moderation don't apply. A reaction has no text to moderate. Servers ignore reactions from domains they block.
- **Synchronous checks.** The server can only tell a reaction from a comment after fetching the author feed. A server with a `reactions` policy therefore doesn't reject a submission synchronously for a rule that only applies to comments, such as `commentLimit` or `maxDepth`, and reports it on the status page instead.

#### Status of reactions

The server answers the webmention as for any submission, with `201 Created` and a status page. The `guid` in the response is not used: a reaction is never republished as an item. The status page shows:

| `status` | Fields | Meaning |
| --- | --- | --- |
| `success` | `reaction` | The reaction is counted. `reaction` is the emoji, spelled as in the policy. There is no `pubUrl`. |
| `deleted` | | The account's reaction to the target is removed, or there was none. |
| `failure` | `code`, `text` | As for [every submission](#response-and-status). |

Reactions never wait for a moderator, so their status is never `pending`.

### Reaction counts

Every item in a feed that the server publishes, posts and comments alike, carries the counts of its reactions in `_reactions`, an object from emoji to count:

```json
{
  "id": "a8Kd03XpQz",
  "title": "Is RSS the better social network?",
  "content_html": "<p>I think feeds are all we need.</p>",
  "_reactions": { "👍": 3, "❤️": 1 }
}
```

In RSS, one `rm:reaction` element per emoji, in the item:

```xml
<rm:reaction emoji="👍" count="3"/>
<rm:reaction emoji="❤️" count="1"/>
```

- **Keys** are the emoji as the policy spells them. The server writes them in the order of the policy, followed by emoji that the policy no longer lists.
- **Counts** are integers of at least 1. An emoji without reactions is left out, and an item without reactions has no `_reactions`.
- **Capped counts.** A server may stop counting at a limit, as described in [Capped counts](#capped-counts): the count is then the limit followed by `+`, a string in JSON, e.g. `"_reactions": { "👍": "100+", "❤️": 12 }`, and `count="100+"` in RSS. A server that has reached its limit for an emoji may stop recording new reactions with it; changes and removals of recorded reactions still apply, but the count stays `N+` once it was reached.
- **A snapshot**, like the comment counts of JSON Feed Source: the server updates them when reactions change, and readers treat them as the state at the time of the fetch.
- **No `about`.** `_reactions` maps emoji to numbers and has no other fields. Readers recognize it by its name.

#### Reactions to posts in other feeds

When the server only hosts the comments, e.g. for a blog ([Example: comments on a blog](#example-comments-on-a-blog)), the post lives in a feed that the server doesn't write. The server then puts the post's counts on the **comment feed of the post**, as a `_reactions` on the feed itself, or `rm:reaction` elements in the channel. A comment feed holds the replies to one item, and its `_reactions` are the reactions to that item. A blog that wants the counts on its own posts copies them from there, as it does with comment counts.

Readers take the counts of an item from the item itself, and if it has none, from its comment feed, once they have loaded it.

### Privacy of reactions

Feeds publish only the counts. The server never publishes who reacted with what, in feeds or anywhere else, and clients don't show it.

This is not secrecy. A reaction is an item in the author's own feed, which is public, although comment feeds are usually not listed anywhere. And the server records which account reacted, as it must to keep one reaction per account. Clients should not suggest to their users that reactions are anonymous.

### Reactions in readers and clients

**Reading**

- Show the counts of `_reactions` with posts and comments, in the order the object gives, e.g. as small chips with the emoji and the number.
- Treat `_reactions` as untrusted: ignore keys that are not one grapheme cluster, and values that are neither integers of at least 1 nor capped counts such as `"100+"`. Show capped counts as they are.
- Show counts even when the feed has no `reactions` policy, or a policy without that emoji: the feed may have changed its policy, or take reactions no more.

**Reacting**

- Offer reactions only for feeds with a `reactions` policy, with the emoji of the policy, in its order. Hide them on items with `allowComments: false`.
- To react, publish an item with the emoji as its only content and send the webmention. Clients that write through PUPS put it into their comment feeds ([PUPS Feeds](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Feeds.md#comment-feeds)), like comments.
- To change a reaction, send another one. To remove it, send an item without content. A common interface: tapping the user's current reaction again removes it.
- The client knows the user's own reactions from the user's author feeds, and may show them, e.g. as a highlighted chip. The target feed doesn't say.
- Don't add a sharing card to reactions: like every item published only to submit it, a reaction carries only `inReplyTo` (JSON Feed Source).
- Readers that show the author's own feed show a reaction like any reply: the emoji, in reply to the post.

### Reactions on the server

- Announce `reactions` only when you count them. Keep the counts in every feed in line with the reactions you store.
- Record one reaction per account and item, and the source it came from, so that a delete of that source removes it. Never count by source or author feed: the account decides.
- When an item is deleted, delete its reactions, also if a stub takes its place.
- Don't republish reactions as comments, and don't count them in `source:comments` `count` or `total`.
- A one-emoji comment that was published before the feed took reactions stays a comment.

## Mapping between RSS and JSON Feed

| JSON | RSS (`rm:` = `https://rssmention.bigwide.net/`) |
| --- | --- |
| feed `_submissions` | `<rm:submissions>` in the channel |
| `_submissions.url` | `<rm:url>` |
| `_submissions.tos` | `<rm:tos>` |
| `_submissions.policies.posts` | `<rm:policies type="posts" …/>`, one attribute per rule |
| `_submissions.policies.comments` | `<rm:policies type="comments" …/>` |
| `_submissions.policies.reactions` | `<rm:policies type="reactions">`, with the string as content |
| `_submissions.republish` | `<rm:republish>` |
| item `_commenting.allowComments` | `<rm:commenting><rm:allowComments>` in the item |
| item `_commenting.notifyReplies` | `<rm:commenting><rm:notifyReplies>` in the item |
| item `_reactions` | `<rm:reaction emoji count/>` in the item, one per emoji |
| comment feed `_reactions` | `<rm:reaction emoji count/>` in the channel of the comment feed |

Fields used from JSON Feed Source and the source namespace:

| JSON `_source` | RSS | Used for |
| --- | --- | --- |
| `inReplyTo` | `<source:inReplyTo>` | The target of a submission; the parent of a republished comment. |
| `inReplyTo.feedUrl`, `feedTitle` | `<source:inReplyTo feedUrl feedTitle>` | The feed that holds the target or parent, and the title of that feed, or of the comment. |
| `comments.feedUrl`, `count` | `<source:comments feedUrl count>` | Where the replies to a post or comment are, and how many. |
| `comments.total` | — | Comments on all levels of a post. |
| `markdown` | `<source:markdown>` | The submitted text; republished alongside the HTML. |
| `accounts.socialspec` | `<source:account service="socialspec">` | Authorship of a submission; the target's own account on the feed. |

## Notes for servers and clients

**Servers**

- Put `submissions` in the target feed and every feed you publish for it, with the rules that are actually enforced. A client that follows them must not be rejected for breaking a rule.
- Announce feeds that accept posts in `host-meta.json` with `posting` and `posting-via` (see [Announcing in host-meta.json](#announcing-in-host-metajson)), and keep the properties in line with the feed's `posts` policy.
- Treat the author feed as untrusted: fetch it with a size and time limit, refuse private network addresses, and never fetch your own URLs.
- Process submissions one at a time per target feed, or lock, so that comment limits and counts stay correct.
- Republished items carry `source:inReplyTo` (comments) and `source:comments` (posts and comments), so a reader can walk the thread without knowing this proposal. A republished comment's `inReplyTo` names the feed that holds its parent and a title, as the server knows them, not as the author's item claims them: the feed's title for a comment on a post, the parent's title for a reply to a comment (none if it has none).
- Notify the people that republished items answer or name, with [mentions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md), and send no reply mention for an item with `notifyReplies: false`.
- Serve target feeds, comment feeds, archives, the endpoint and the status pages with `Access-Control-Allow-Origin: *`. See [Reading in the client: CORS](#reading-in-the-client-cors).
- Expect target feeds, comment feeds and archives to be fetched repeatedly while users read or post in them, by clients and by feed readers on their behalf (see [Repeated requests](#repeated-requests)). Don't rate-limit or block clients for it.

**Clients**

- Show feeds that are announced with `posting: open` as feeds the user can post to, e.g. with a *New post* button. Show `restricted` ones that way only once a fetch with the user's token said that they may post. Load the feed before the author posts: its `submissions` decide, not the link.
- Read the rules before the author starts writing. Offer only the enabled features and enforce the limits in the editor (see Comment HTML). Show the terms of service, and that the comment will be published, in full or as an abstract, if `republish` is `full` or `summary`.
- Write `inReplyTo` with exactly the target as its value, the target feed's URL as `feedUrl` and the title described in [Target and `inReplyTo`](#target-and-inreplyto) as `feedTitle`, and keep the item in the author feed or in a page or archive linked from it (`next_url` or JSON Feed Archives `_archive.archive_url` in JSON Feed, `<atom:link rel="next">` or `rel="prev-archive"` in RSS). If it drops out of both and the server allows deletes at that time, the next webmention for it deletes the comment. To delete a comment, remove the item but keep the feed, even if it is empty, until the status page says `deleted`: a feed that answers 404 or any other error but 410 deletes nothing.
- Fetch target and comment feeds directly, when the user opens or refreshes a thread, not through a server-side feed reader that refreshes them every hour. Fetching them again while the user is looking at them or posting is expected (see [Repeated requests](#repeated-requests)).
- Poll the status page with a growing interval, and stop after a few minutes. A `waiting` status that never changes means the server restarted; resubmit.
- Offer to edit or delete an item only while `allowEdit` or `allowDelete` allows it (see [Time limits](#time-limits)).
- Write `notifyReplies: false` on items whose author doesn't want to hear about replies, and let the author change it later: change the item and re-send the webmention.

## Example: comments on a blog

Alice's blog feed `https://alice.example.com/feed.json` uses a comment server at `comments.example.org`. It accepts comments only, and announces it in `_submissions`. Her post points to its comment feed:

```json
{
  "version": "https://jsonfeed.org/version/1.1",
  "title": "Alice's blog",
  "feed_url": "https://alice.example.com/feed.json",
  "_submissions": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md",
    "url": "https://comments.example.org/groups/alice/comment",
    "policies": {
      "comments": { "minLength": 2, "maxLength": 2000, "allowStyle": true, "urlAutoLinking": true, "title": "none", "requireSocialSpec": true }
    },
    "republish": "full"
  },
  "items": [{
    "id": "post-42",
    "url": "https://alice.example.com/2026/11/rss-social",
    "title": "Is RSS the better social network?",
    "content_html": "<p>I think feeds are all we need.</p>",
    "_source": {
      "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
      "comments": { "feedUrl": "https://comments.example.org/groups/alice/external/post-42/comments.json", "count": 0 }
    }
  }]
}
```

Bob's app publishes his comment in one of his comment feeds, `https://bob.example.net/appdata/app.example/comments/968/b2f08b37d2afa968.json` (see [Author feeds](#author-feeds)), with `inReplyTo` set to the post:

```json
{
  "id": "c-17",
  "authors": [{ "name": "Bob" }],
  "date_published": "2026-11-04T10:20:00Z",
  "content_html": "<p>Agreed, but discovery is hard.</p>",
  "_source": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
    "inReplyTo": {
      "value": "https://alice.example.com/feed.json#post-42",
      "feedUrl": "https://alice.example.com/feed.json",
      "feedTitle": "Alice's blog"
    }
  }
}
```

and sends the webmention:

```
source=https://bob.example.net/appdata/app.example/comments/968/b2f08b37d2afa968.json#c-17
target=https://alice.example.com/feed.json#post-42
```

The comment then appears in `https://comments.example.org/groups/alice/external/post-42/comments.json`. With rssmention, this setup is a group with `externalFeeds: ["https://alice.example.com/feed.json"]`, and the blog copies `_submissions` from `https://comments.example.org/groups/alice/submissions.json`.

## Example: a discussion group

The group feed `https://rm.example.org/groups/twowaves/posts.json`, as rssmention publishes it, with one post:

```json
{
  "version": "https://jsonfeed.org/version/1.1",
  "title": "Two Waves RSS Discussion",
  "description": "Discussions about RSS, podcasts, open social networks and similar technology",
  "feed_url": "https://rm.example.org/groups/twowaves/posts.json",
  "_submissions": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md",
    "url": "https://rm.example.org/groups/twowaves/comment",
    "tos": "https://twowavesandadot.blog/discussion/tos.html",
    "policies": {
      "posts": {
        "minLength": 10, "maxLength": 8000, "urlAutoLinking": true, "allowStyle": true, "allowLinks": true,
        "allowCode": true, "allowQuote": false, "allowImages": false, "allowTables": false,
        "allowLists": true, "allowHeadlines": true, "requireSocialSpec": true, "title": "required",
        "allowEdit": false, "allowDelete": false
      },
      "comments": {
        "minLength": 10, "maxLength": 4000, "urlAutoLinking": true, "allowStyle": true, "allowLinks": true,
        "allowCode": true, "allowQuote": false, "allowImages": false, "allowTables": false,
        "allowLists": false, "allowHeadlines": false, "requireSocialSpec": true, "title": "none",
        "allowEdit": false, "allowDelete": false, "commentLimit": 500, "maxDepth": 5
      }
    },
    "republish": "full"
  },
  "_source": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
    "accounts": { "socialspec": "@twowavesandadot.blog" }
  },
  "items": [{
    "id": "a8Kd03XpQz",
    "url": "https://alice.example.com/2026/11/rss-social",
    "title": "Is RSS the better social network?",
    "content_html": "<p>I think <strong>feeds</strong> are all we need.</p>",
    "date_published": "2026-11-04T10:00:00.000Z",
    "authors": [{ "name": "Alice" }],
    "_source": {
      "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
      "markdown": "I think **feeds** are all we need.",
      "accounts": { "socialspec": "@alice.example.com" },
      "comments": {
        "feedUrl": "https://rm.example.org/groups/twowaves/comments/a8Kd03XpQz/comments.json",
        "count": 3,
        "total": 7
      }
    },
    "_commenting": {
      "about": "https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md",
      "allowComments": true
    }
  }]
}
```

Bob's comment in his comment feed `https://bob.example.net/appdata/app.example/comments/b7b/8ec59ab09c61ab7b.json`:

```json
{
  "id": "c-17",
  "authors": [{ "name": "Bob" }],
  "date_published": "2026-11-04T10:20:00Z",
  "content_html": "<p>Agreed, but discovery is hard.</p>",
  "_source": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
    "markdown": "Agreed, but discovery is hard.",
    "inReplyTo": {
      "value": "https://rm.example.org/groups/twowaves/posts.json#a8Kd03XpQz",
      "feedUrl": "https://rm.example.org/groups/twowaves/posts.json",
      "feedTitle": "Two Waves RSS Discussion"
    }
  }
}
```

The webmention, and the comment as it appears afterwards in `…/comments/a8Kd03XpQz/comments.json`:

```
source=https://bob.example.net/appdata/app.example/comments/b7b/8ec59ab09c61ab7b.json#c-17
target=https://rm.example.org/groups/twowaves/posts.json#a8Kd03XpQz
```

```json
{
  "id": "a8Kd03XpQz-k2m9x",
  "content_html": "<p>Agreed, but discovery is hard.</p>",
  "date_published": "2026-11-04T10:20:00.000Z",
  "authors": [{ "name": "Bob" }],
  "_source": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
    "markdown": "Agreed, but discovery is hard.",
    "accounts": { "socialspec": "@bob.example.net" },
    "inReplyTo": {
      "value": "https://rm.example.org/groups/twowaves/posts.json#a8Kd03XpQz",
      "feedUrl": "https://rm.example.org/groups/twowaves/posts.json",
      "feedTitle": "Two Waves RSS Discussion"
    },
    "comments": {
      "feedUrl": "https://rm.example.org/groups/twowaves/comments/a8Kd03XpQz/a8Kd03XpQz-k2m9x/comments.json",
      "count": 0
    }
  }
}
```

## Example: reactions

A group feed that takes 👍, ❤️ and 😂, with a post and its counts:

```json
{
  "version": "https://jsonfeed.org/version/1.1",
  "title": "Two Waves RSS Discussion",
  "feed_url": "https://rm.example.org/groups/twowaves/posts.json",
  "_submissions": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md",
    "url": "https://rm.example.org/groups/twowaves/comment",
    "policies": {
      "comments": { "maxLength": 4000, "requireSocialSpec": true },
      "reactions": "👍❤️😂"
    },
    "republish": "full"
  },
  "items": [{
    "id": "a8Kd03XpQz",
    "title": "Is RSS the better social network?",
    "content_html": "<p>I think feeds are all we need.</p>",
    "date_published": "2026-12-11T10:00:00.000Z",
    "authors": [{ "name": "Alice" }],
    "_source": {
      "about": "https://github.com/bigwide-net/RFCs/blob/main/Feed-Extensions/JSON-Feed-Source.md",
      "comments": { "feedUrl": "https://rm.example.org/groups/twowaves/comments/a8Kd03XpQz/comments.json", "count": 2, "total": 2 }
    },
    "_reactions": { "👍": 3, "❤️": 1 }
  }]
}
```

1. Bob reacts with 👍, as in [Sending a reaction](#sending-a-reaction). The status page says `{"status":"success","reaction":"👍"}`, and the post's count becomes `"👍": 4`.
2. Bob changes his mind and publishes a new item in his comment feed with `"content_text": "😂"` and the same `inReplyTo`, and sends its webmention. The counts become `"👍": 3, "❤️": 1, "😂": 1`.
3. Bob publishes an item with empty content, `"content_text": ""`, and sends its webmention. The status page says `deleted`, and the counts are back to `"👍": 3, "❤️": 1`.

## Open questions

- **Who may post.** A domain that can't post to a `restricted` feed can only ask the admin by other means. Should the feed name a way to ask?
- **The namespace URI.** `https://rssmention.bigwide.net/` names the implementation, not the idea. Should the namespace be renamed (for example to `https://bigwide.net/ns/submissions/`) before other servers adopt it?
- **Status pages.** The status object is not part of the Webmention spec, which leaves the status page open. Should this proposal standardize it, or only recommend it?
- **Notifications of reactions.** Should the author of a post or comment learn about reactions, e.g. as a daily summary in their inbox (PUPS Inbox), rather than one mention per reaction?
- **Reactions to closed items.** Should items with `allowComments: false` still take reactions? This RFC says no, so that a closed thread is frozen.
- **Skin tones.** This RFC counts 👍🏽 as 👍, so that a policy doesn't need every variant. Should the counts keep them apart instead?
- **Restricted reactions.** Reactions follow the `restricted` rule of `comments`. Should a feed be able to restrict comments but let everybody react?

## License

This RFC is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
