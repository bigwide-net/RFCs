# RFC: Restricted Feeds - Feeds for a List of Domains

Dec 25, 2026 · @timjansen.id

Latest version on GitHub: [RFC-18-Restricted-Feeds.md](https://github.com/bigwide-net/RFCs/blob/main/RFC-18-Restricted-Feeds.md) · [Change history](https://github.com/bigwide-net/RFCs/commits/main/RFC-18-Restricted-Feeds.md)

## Summary

This proposal adds feeds that only some domains can read, for small groups such as a family or a circle of friends. It is a small JSON Feed extension, designed specifically for [Personal Upload Servers (PUPS, RFC-6)](https://github.com/bigwide-net/RFCs/blob/main/RFC-6-Personal-Upload-Server.md): the feed file names its readers in `_access`.

```json
"_access": {
  "about": "https://github.com/bigwide-net/RFCs/blob/main/RFC-18-Restricted-Feeds.md",
  "level": "restricted",
  "domains": ["alice.example.com", "bob.example.net"]
}
```

The owner's app writes the list into the feed, like the feed's title. That one place serves two purposes:

- **The server knows whom to let in.** It serves the feed only to the owner and the listed domains, which prove who they are with the tokens of [Identity Tokens (RFC-10)](https://github.com/bigwide-net/RFCs/blob/main/RFC-10-Identity-Tokens.md).
- **The members see each other.** Everyone who can read the feed can read the list, and knows who else is in the group.

**Not for large groups.** The design assumes a group in which people know each other. It isn't intended for groups with hundreds of members: these will be implemented differently.

**Why now.** RFC-10 defines how a reader fetches a feed as its user, and how a feed says that it needs that. It leaves open who may read a feed: that is the server's own decision. On a PUPS server there was no such decision to make, because every feed was public. This document adds it, for the feeds that a PUPS server keeps ([RFC-7](https://github.com/bigwide-net/RFCs/blob/main/RFC-7-Feed-Publishing-with-PUPS.md)).

## Goals and non-goals

**Goals**

- An owner can restrict a feed to a list of domains with any app that edits the feed's fields. There is no second place to configure.
- Members read the feed with any reader that supports RFC-10. They need a domain, but no account and no secret URL.
- Members see who else reads the feed.
- A mistake, an old app or an interrupted write never makes a restricted feed public.

**Non-goals**

- **Large groups.** The whole list is in the feed file, every member sees it and downloads it with the feed, and one person maintains it. That suits a family or friends, not a club or a community with hundreds of members.
- **Servers other than PUPS.** The rules build on kept feeds and on the server's own access tokens.
- **Encryption.** Whoever runs the server or its hosting can read the feed. "Restricted" means that the server doesn't give it to others.
- **Secret groups.** The list is visible to all its members, on purpose.
- **Different content per member.** All members get the same feed. Feeds that differ per reader are RFC-10's `personal` feeds.
- **Protecting media.** Images and attachments aren't protected, see [What is not protected](#what-is-not-protected).
- **Requests to join and invitations.** Members agree on them by other means.

## New and reused

| | Defined by |
| --- | --- |
| `_access` in the feed file | **new**, this RFC |
| `restricted_feeds` in the PUPS configuration document | **new**, this RFC |
| Read tokens, the check of a token, the challenge `identity="required"` | [RFC-10](https://github.com/bigwide-net/RFCs/blob/main/RFC-10-Identity-Tokens.md) |
| The link property `https://bigwide.net/ns/access` | [RFC-15](https://github.com/bigwide-net/RFCs/blob/main/RFC-15-Site-Profiles.md#link-properties) |
| Kept feeds, their archives and comment feeds | [RFC-7](https://github.com/bigwide-net/RFCs/blob/main/RFC-7-Feed-Publishing-with-PUPS.md), [RFC-13](https://github.com/bigwide-net/RFCs/blob/main/RFC-13-JSON-Feed-Archives.md) |

## The `_access` object

`_access` is a top-level field of the feed file. The server also writes a short form of it into the feed's [archives and comment feeds](#in-archives-and-comment-feeds).

| Field | Type | Meaning |
| --- | --- | --- |
| `level` | string | **Required.** `restricted`: only the owner and the domains in `domains` may read the feed. `public`: everybody may. |
| `domains` | array of strings | **Required** with `restricted` in the feed file. The host names of the members' domains. May be empty: then only the owner can read the feed. |
| `autoApprove` | boolean | Whether the members' [comments](#comments-and-reactions) are published without the owner's approval. Default: `true`. Has no effect with `public`. |
| `about` | string | Should be the URL of this document. **This is not its final location**, so apps and servers ignore the value. |

- **A domain** is a host name as in the `sub` of an identity token: lowercase, IDNs in their ASCII form (`xn--…`), at least two labels, without scheme, port, path or trailing dot, and not an IP address. Entries match exactly: `example.com` includes neither `www.example.com` nor any other subdomain.
- **The owner** always has access and needn't be in the list.
- **The order** has no meaning. Apps don't list a domain twice; servers ignore duplicates. A list has at most 100 domains, because these feeds are for [small groups](#goals-and-non-goals).
- **No `_access`** means that the feed is public, as before. `"level": "public"` means the same, and is how an app [opens a restricted feed](#changing-the-access).
- **Unknown levels** count as `restricted`: a server or reader that finds an `_access` whose `level` it doesn't know, or that isn't valid, never treats the feed as public.
- **Unknown fields** are kept, as in all of RFC-7.

A reader takes `_access` as information about the feed, not as a permission. Whether the user can read the feed is up to the server.

### In archives and comment feeds

Archives and comment feeds have the access of the feed they belong to. In a restricted feed, the server marks each of them, without the list:

```json
"_access": { "level": "restricted" }
```

- **The list is in the feed file only.** A copy in an archive would keep naming members who left. A reader finds the current list in the feed file, for an archive at `_archive.updates_url`.
- **The feed file decides** who may read them, whatever the mark says. The mark counts only if the feed file is missing or isn't a JSON object, e.g. because it was deleted or damaged outside PUPS: a marked file then is for the owner only, instead of becoming public.
- **Public feeds** have no marks.

## On the PUPS server

A server that supports this document has `"restricted_feeds": true` in its [configuration document](https://github.com/bigwide-net/RFCs/blob/main/RFC-6-Personal-Upload-Server.md#configuration-document). It supports it for [kept feeds](https://github.com/bigwide-net/RFCs/blob/main/RFC-7-Feed-Publishing-with-PUPS.md), which carry `"pupsControlled": true`.

### Writing

The server checks `_access` in every `PUT` of a feed file, before it stores anything:

| Request | Answer |
| --- | --- |
| `_access` isn't an object, `level` is neither `restricted` nor `public`, or `domains` is missing with `restricted`, too long, or has an entry that isn't a domain, or `autoApprove` isn't a boolean | `400`, `invalid_access` |
| `_access` with `restricted`, in a feed file without the `_pups` marker | `400`, `invalid_access`: the server restricts only the feeds it keeps |
| `_access` with `restricted`, but the server can't protect the feed, e.g. because its public URL is on a CDN that serves the files without PUPS | `409`, `access_unsupported` |
| `_access` with `restricted` for a feed that isn't restricted yet, while the feed links to an [archive that the server didn't make](#archives-the-server-didnt-make) | `409`, `access_unsupported`, with the archive's URL in the message |
| the stored feed is restricted, and the new file has no `_access` or no marker | `409`, `access_missing` |
| there is no valid feed file, but the feed's oldest archive has the mark, and the new file has no `_access` or no marker | `409`, `access_missing` |

The last two rules protect the members: an app that doesn't know the extension and drops the field would otherwise publish the whole feed, or what is left of it.

`POST` of an item doesn't change `_access`.

**Restricting takes effect first.** If a write restricts a feed that is new or was public, the server makes the restriction effective before it stores any new item where it could be read, also if the write is interrupted.

#### Archives the server didn't make

A feed can have archives from the time before the server kept it. An app wrote them, under names of its own. The server protects only the archives it keeps itself, `feed.NNNNNN.json` in the feed's directory ([RFC-7](https://github.com/bigwide-net/RFCs/blob/main/RFC-7-Feed-Publishing-with-PUPS.md)): for any other file, it can't tell which feed it belongs to.

It therefore refuses to restrict a feed as long as `next_url` or `_archive.archive_url`, in the stored feed file, the new one or the feed's oldest archive, leads to another file on this server that exists. The app moves the items of these archives into the feed and deletes the files first. Archives on other hosts aren't the server's to protect. It doesn't refuse the feed because of them; the app tells the owner that they stay public.

### Reading

The server protects:

- the feed file;
- its archives;
- its comment feeds ([RFC-7](https://github.com/bigwide-net/RFCs/blob/main/RFC-7-Feed-Publishing-with-PUPS.md#publishing-comments)).

It checks each `GET` and `HEAD` of these files, at every URL where it serves them. The file system may be case-insensitive; the check then is as well.

| Request | Answer |
| --- | --- |
| no `Authorization: Bearer` | `401` with `WWW-Authenticate: Bearer identity="required"` |
| an identity token that isn't valid ([RFC-10, Checking a token](https://github.com/bigwide-net/RFCs/blob/main/RFC-10-Identity-Tokens.md#checking-a-token)) | `401` with `WWW-Authenticate: Bearer error="invalid_token"` |
| a valid identity token of the owner or a listed domain | the file |
| a valid identity token of another domain | `403` |
| a valid access token of this server whose scope allows writing the feed file | the file, as a [fresh read](https://github.com/bigwide-net/RFCs/blob/main/RFC-6-Personal-Upload-Server.md#fresh-reads) |
| another valid access token of this server, e.g. with `identify` only | `403` with `WWW-Authenticate: Bearer error="insufficient_scope"` |
| an access token that is invalid, expired or revoked | `401` with `WWW-Authenticate: Bearer error="invalid_token"` |

- **Both kinds of identity token** are accepted, read tokens and tokens for a single request. The audience is the origin of the feed's public URL.
- **Telling the tokens apart.** An identity token is a JWT, with two dots. The server's own access tokens never look like this.
- **The current list counts.** The server reads `_access` from the stored feed file with every request. A domain that was removed gets `403` from then on, also with a read token that it already has.
- **Without a valid feed file**, an archive or comment feed with the [mark](#in-archives-and-comment-feeds) is served as if the list were empty: to the owner, and to apps whose scope allows writing the feed file.
- **The check comes first.** The server answers `401` and `403` whether or not the archive or comment feed exists. It checks an identity token completely, signature included, before it looks at the list: otherwise, anybody could find out with made-up tokens who is a member.
- **Never cached.** All these responses have `Vary: Authorization` and `Cache-Control: no-store` (`private, no-store` with a file). A CDN that ignores these headers must bypass its cache for the feed's files.
- **CORS headers** as RFC-10 requires, on `401` and `403` too, so that readers in a browser can read the challenge.

### In `host-meta.json`

The link to a restricted feed carries the property that announces it, [as in RFC-10](https://github.com/bigwide-net/RFCs/blob/main/RFC-10-Identity-Tokens.md#announcing-a-feed):

```json
{
  "rel": "https://bigwide.net/ns/feed", "type": "application/feed+json", "href": "https://tim.example.com/feed/family.json",
  "titles": { "default": "Family" },
  "properties": { "https://bigwide.net/ns/access": "restricted", "https://bigwide.net/ns/pups#client": "https://app.example/oauth/client.json" }
}
```

**The server sets it, not the app.** Apps register the feed as before (RFC-7), without the property.

- When an app adds a feed link for a restricted feed, the server adds the property.
- When a write restricts a feed, the server adds the property to every link with the feed relation and the feed's URL, also to a link that the owner wrote by hand. When a write makes the feed public, the server removes it.
- `host-meta.json` isn't what protects the feed. If the server can't change it, e.g. because it isn't valid JSON, the write of the feed still succeeds.
- Neither the list nor the number of members is ever in `host-meta.json`.

`host-meta.json` is public, and so is the existence, the URL and the title of a registered feed. An app offers the owner to leave a restricted feed unregistered, and to give members the URL instead.

### Changing the access

- **Adding and removing members** is a `PUT` of the feed file with the changed list. The app reads the feed file with its token first and writes it back with `If-Match`, as for every field.
- **Opening a feed** is a `PUT` with `"level": "public"`. It makes **everything** public that was ever posted to the feed, archives and comments included. The app says so and asks the owner before it does this.
- **The marks follow.** After a feed was restricted or opened, the server updates the marks of its archives and comment feeds. It may do this in several steps, as long as it finishes them later: until then, the feed file decides.
- **Restricting a public feed** protects it from now on. Copies that readers, caches and archives of the web have already made remain. The app says this too.
- **Deleting a restricted feed.** With the feed file, the server loses the list. On `DELETE` of a restricted feed file, it therefore deletes the feed's archives and comment feeds as well, and what it stored about the reactions and shares of its posts, the feed file last. Media files stay; the app deletes them.

### WebSub

A restricted feed isn't a topic of the server's WebSub hub: a subscriber couldn't fetch it, and pings would tell others when something is posted. The server writes no `hubs` into the feed file and sends no WebSub `Link` header for it. The hub refuses the feed as a topic, and sends no more pings to those who subscribed while the feed was public.

### Comments and reactions

A restricted feed can accept comments and reactions like any other ([RFC-4](https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md), [RFC-16](https://github.com/bigwide-net/RFCs/blob/main/RFC-16-Reactions.md)).

- **Members only.** The server accepts them only from the owner and the listed domains. Everybody else's fail with RFC-4's code `restricted`, after the server has fetched and checked the source, so that an answer never tells who is a member.
- **No approval by default.** The members of a family or a group of friends talk to each other, and the owner chose each of them. The server publishes their comments at once, if they follow the feed's policy, and doesn't have them rated by a model. The same goes for edits. An owner who wants to approve comments first sets `"autoApprove": false`; then the server treats them like those on a public feed. The server may tell the owner about published comments, and lets them remove any.
- **Published for members.** Comment feeds are protected like the feed.
- **No mentions.** The server doesn't notify others about comments in a restricted feed ([RFC-11](https://github.com/bigwide-net/RFCs/blob/main/RFC-11-Mentions.md)): they couldn't read them, and would learn who comments there.
- **The author's copy.** In RFC-4, a comment is first published in the author's own feed, which usually is public. If the restricted feed's `_submissions` announce `encryption`, a client publishes the comment encrypted, so that only the receiver can read it ([RFC-19](https://github.com/bigwide-net/RFCs/blob/main/RFC-19-Encrypted-Submissions.md)). Otherwise, it refuses to send the comment, or warns the user before it publishes anything that everybody can read the comment and the URL of the post it answers.

### What is not protected

Images, attachments and other files in the feed's directory stay public files. RFC-10 readers send no token with them, browsers can't, and a server doesn't know which of a directory's files belong to which feed. A person who has the URL can open the file.

Apps therefore give the media of a restricted feed names that can't be guessed, with at least 128 random bits, e.g. `/feed/family/media/9fK2vQxT7mLcR4bWnZs8Yd.jpg`, and tell the owner about it. Members can pass such a URL on, as they can pass on the image.

### Owner pages

Where the server shows the owner a list of the feeds, it also shows who can read each of them: everyone, or only the owner and the domains in the list. The owner can then check the lists without the app that wrote them.

## Apps

An app that offers restricted feeds:

- checks `restricted_feeds` in the configuration document first. A server without it would store `_access` and serve the feed to everybody;
- shows clearly whether a feed is public or restricted, when it is set up and wherever the owner posts;
- tells the owner that all members see the list;
- lets the owner choose whether comments need approval (`autoApprove`), with no approval as the default;
- offers restricted feeds for families, friends and similar small groups, not for large ones;
- turns what the owner enters (`@Alice.example.com`, `https://alice.example.com/`) into a domain, and may check that the domain has a link to identity keys in its `host-meta.json`. A member without one can't read the feed;
- keeps `_access` unchanged when it changes something else.

## Readers

A reader treats a restricted feed as RFC-10 describes for `restricted` feeds: it offers *Subscribe as @tim.example.com*, and fetches the feed with a read token.

- **Archives and comment feeds.** With the subscription, the reader also sends the read token with its fetches of the feed's archives and comment feeds, if they are on the origin of the feed URL.
- **The members.** The reader may show the domains of `_access`, e.g. as *Restricted to 12 domains*, with the list on request. It should add the owner's domain.
- **Shared copies.** A reader with several users doesn't show what it fetched as one of them to another, and doesn't offer a restricted feed's content through public pages, exports or search.
- **Sharing.** Before the user shares or quotes a post of a restricted feed ([RFC-17](https://github.com/bigwide-net/RFCs/blob/main/RFC-17-Sharing-and-Linking.md)), the reader warns that others will see it.

Readers without support for RFC-10 get `401` and show that the feed can't be loaded.

## Security considerations

- **Fail closed.** Every doubt counts as restricted: an unknown level, an `_access` that isn't valid, an app that forgot the field, archives whose feed file is gone.
- **Archives that nothing links to.** The server finds app-made archives by the feed's links. A file that no link leads to, or an old copy of the feed under another name, stays public without a warning.
- **Every copy counts.** The files are protected at every URL of the server. If a website, a CDN or a public bucket serves the storage without PUPS, the server can't protect the feed and must refuse to restrict it.
- **Who can change the list.** Any app that may write the feed can also open it. The scopes of RFC-6 don't distinguish between them, and the main feed's scope includes all named feeds.
- **Control of a domain is membership.** Who takes over a member's domain, or its host, can read the feed. When a domain changes hands, the owner removes it.
- **Discovery.** A server that checks identity tokens fetches documents from hosts that strangers name. RFC-10's rules for the fetches, the caches and the limits apply. Someone may exhaust the limit on discoveries; members whose keys are cached aren't affected.
- **No backdating.** Removing a domain ends its access to the server, not to what it has already read.

## Privacy considerations

- Every member sees the domains of all others, and a domain often is a person's name. Apps tell the owner, and owners should tell the members before adding them.
- The feed's server sees which member fetches the feed, and when. A member's issuer sees that they read something at the owner's origin.
- The feed's existence is visible: its URL answers `401`, and a registered feed is in `host-meta.json`, with its title. Owners shouldn't put anything confidential into names and titles.
- Answers don't tell strangers who the members are.

## Relation to other specs

- **RFC-4** has `restricted` policies: who may *submit* to a feed. `_access` is about who may *read* it. In a restricted feed on PUPS, only those who may read may comment.
- **RFC-6 and RFC-7** get restricted feeds as an addition to kept feeds. The [private areas](https://github.com/bigwide-net/RFCs/blob/main/RFC-6-Personal-Upload-Server.md#private-areas) are something else: only the owner's own apps can read those.
- **RFC-10** defines the tokens and how feeds announce that they need them. Its `restricted` level is the one this document gives a list of domains.
- **RFC-13** archives of a restricted feed have the feed's access.
- **[RFC-19](https://github.com/bigwide-net/RFCs/blob/main/RFC-19-Encrypted-Submissions.md)** encrypts the comments that members send to a restricted feed.
- **RSS** has no equivalent. Kept feeds are always JSON Feeds.

## Example

Tim creates a feed for the family. His app sends:

```http
PUT /feed/family.json HTTP/1.1
Host: tim.example.com
Authorization: Bearer <access token>
Content-Type: application/json
If-None-Match: *

{
  "version": "https://jsonfeed.org/version/1.1",
  "title": "Family",
  "_pups": { "about": "https://github.com/bigwide-net/RFCs/blob/main/RFC-7-Feed-Publishing-with-PUPS.md", "pupsControlled": true },
  "_access": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/RFC-18-Restricted-Feeds.md",
    "level": "restricted",
    "domains": ["alice.example.com", "bob.example.net"]
  },
  "items": []
}
```

Alice's reader fetches `https://tim.example.com/feed/family.json`:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer identity="required"
Cache-Control: no-store
Vary: Authorization
```

It offers *Subscribe as @alice.example.com*. When she agrees, it gets a read token for `https://tim.example.com` from her own server, and repeats the request with it. Tim's server finds the keys of `alice.example.com` through her `host-meta.json`, checks the token, finds the domain in the list, and answers with the feed. Carol, who isn't in the list, gets `403`.

Later, Tim removes `bob.example.net` from the list. From Bob's next fetch on, the server answers `403`.

## Conformance

**Servers**

- The configuration document has `"restricted_feeds": true`.
- `PUT` with an invalid `_access` → `400`; `restricted` without the marker → `400`; a file without `_access` or without the marker over a restricted feed → `409`. In each case, nothing is stored.
- The feed file, an archive and a comment feed of a restricted feed, with `GET` and `HEAD`: no token → `401` with `identity="required"`; an invalid identity token (bad signature, other audience, expired) → `401` with `error="invalid_token"`; a listed domain and the owner → `200`; another domain → `403`; an access token that covers the feed file → `200`; an `identify`-only one → `403`. An archive that doesn't exist gives the same `401` and `403`.
- All these responses carry `Vary: Authorization`, `no-store` and CORS headers.
- A token with an invalid signature gets the same answer for a listed domain and for another.
- After a domain is removed from the list, its unexpired read token gets `403`.
- The archives and comment feeds of a restricted feed contain `"_access": { "level": "restricted" }` without `domains`, also those from before it was restricted. After the feed was opened, they don't contain `_access`.
- With the feed file removed from the storage, an archive with the mark: no token → `401`; a former member → `403`; the owner → `200`. A `PUT` of a new feed file without `_access` → `409`.
- Restricting a feed with a `next_url` to an existing file on the server that isn't one of the feed's archives → `409`; after that file was deleted → success.
- Links to the feed in `host-meta.json` have `https://bigwide.net/ns/access` = `restricted` after the feed was restricted or the link was added, and don't have it after the feed was opened. Apps can't set the property.
- The feed file has no `hubs`, its responses have no WebSub `Link` header, and the hub refuses it as a topic.
- A comment from a domain that isn't listed isn't published, and doesn't get into the inbox.
- A member's comment is published without approval if `autoApprove` is missing or `true`, and waits for the owner with `false`. In a feed that was opened, comments need approval as in every public feed.
- A list with more than 100 domains → `400`; an `autoApprove` that isn't a boolean → `400`.
- After `DELETE` of a restricted feed file, its archives and comment feeds are gone.
- `"level": "public"` makes the feed file, its archives and its comment feeds readable without a token.

**Apps**

- `_access` survives every change that an app makes to a feed.
- No app restricts a feed on a server without `restricted_feeds`.
- Opening a restricted feed needs a confirmation by the owner that names the consequences.

**Readers**

- A feed is fetched with a token only after the user subscribed as themselves; its archives and comment feeds on the same origin get the same token.

## Open questions

- **Protected media.** Could readers fetch images with a read token, or could the server sign media URLs for a limited time?
- **Several feeds with one list.** An owner with many restricted feeds maintains the same list several times. Should `_access` be able to refer to a list elsewhere, e.g. a group in the owner's contacts?
- **Roles.** Should the list say who may post, for feeds in which the members write as well?
