# RFC: Encrypted Submissions - Private Comments and Posts with Webmention

Dec 29, 2026 · @timjansen.id

Latest version on GitHub: [Encrypted-Submissions.md](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Encrypted-Submissions.md) · [Change history](https://github.com/bigwide-net/RFCs/commits/main/Interactions/Encrypted-Submissions.md)

## Summary

This proposal lets an author send a comment, post or reaction that only the receiving server can read. It extends [Feed Submissions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md), mainly for the feeds of [Restricted Feeds](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md).

The author still publishes the comment on their own domain first, but encrypted with a key that is used only once. The webmention carries the key:

```
source=https://bob.example.net/appdata/app.example/encrypted/Vb3kQ9xT2mLr7WcZ5nYd8A.json#c-17
target=https://tim.example.com/feed/family.json#p-42
source_key=AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8
```

It adds three things:

- **`encryption` in the feed's `_submissions`** says that the receiver can decrypt submissions.
- **An encrypted author feed**: an ordinary RSS or JSON feed with one item, encrypted as a [JWE (RFC 7516)](https://www.rfc-editor.org/rfc/rfc7516) with AES-256-GCM.
- **`source_key`**, a third parameter of the webmention.

After decrypting, the server treats the submission like any other: the same rules, checks, status page, edits and deletes.

**Why now.** Restricted Feeds restricts who can read a feed, its archives and its comment feeds. A comment on such a feed, however, must first be published at a public URL, so that the server can fetch it. Whoever knows or guesses that URL reads the comment, and in the layout that [PUPS Feeds](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Feeds.md#comment-feeds) recommends, the URL can be computed from the target's host and the hour. The group is private, but what its members write in it isn't.

## Why it still proves the author

Feed Submissions needs no login because publishing is the proof: only whoever controls a domain can put a file there. Encryption doesn't change that. The server fetches the encrypted file from the author's domain itself, so it knows who published it.

- **The key proves nothing about the author**, and doesn't need to. It only opens the file. Whoever sends the webmention, the author is the domain that serves the file.
- **The receiver can't forge comments.** It knows the key and could encrypt another text with it, but it can't publish the result on the author's domain.
- **The receiver can't pass a comment on as if it was sent elsewhere.** The item's `inReplyTo`, which must equal the `target`, is inside the encrypted feed. Another server that gets the same source and key with another target rejects it (`in-reply-to-mismatch`).

What others lose is the public record: only the receiver can verify the original.

## Goals and non-goals

**Goals**

- Nobody but the receiver can read a submission, even with its URL.
- The author needs only a place for static files, as in Feed Submissions. No token endpoint and no access control.
- Clients know before publishing whether a comment stays private.
- Servers and clients that don't know this RFC fail safely: nothing is published in the clear by accident.

**Non-goals**

- **End-to-end encryption among the readers.** The receiver decrypts the comment, stores it, and republishes it for those who may read the feed. Whoever runs the receiver or its hosting can read it.
- **Hiding that something was sent.** See [What others can see](#what-others-can-see).
- **Private replies in a public feed.** Encryption protects the way to the server. What the server publishes is up to the feed: a comment on a public feed with `republish: full` becomes public.
- **Classic webmentions and [mentions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Mentions.md).** Only submissions to the `url` of `_submissions` can be encrypted.
- **Media.** Images and attachments stay unencrypted files, as in [Restricted Feeds](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md#what-is-not-protected).

## Announcing support: `encryption`

A receiver that can decrypt submissions says so in the feed's `submissions`, next to `url`:

```json
"_submissions": {
  "about": "https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md",
  "url": "https://tim.example.com/pups/comments",
  "encryption": ["A256GCM"],
  "policies": { "comments": { "maxLength": 4000, "requireSocialSpec": true } },
  "republish": "full"
}
```

```xml
<rm:submissions>
  <rm:url>https://rm.example.org/groups/twowaves/comment</rm:url>
  <rm:encryption>A256GCM</rm:encryption>
  …
</rm:submissions>
```

- **The value** lists the content encryption algorithms that the receiver supports, by their JWE `enc` names: an array of strings in JSON, a list separated by spaces in RSS. This RFC defines only `A256GCM`, and every receiver that announces `encryption` must support it. The list allows a later version to add another algorithm.
- **It covers everything the feed accepts**: posts, comments, replies to comments, and [reactions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md#reactions).
- **HTTPS only.** The key travels in the webmention, so `url` must be `https`. A client ignores `encryption` with an `http` URL.
- **No support:** the field is missing, has another type, or names no algorithm that the client knows.
- **Where to look.** Kept feeds of a PUPS server have `_submissions` only in the feed file, not in archives and comment feeds. For an item found there, the client takes it from the feed file, as in [PUPS Feeds](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Feeds.md#receiving-comments).

### What clients do

The client decides **before it publishes anything**, since a published comment can't be taken back:

| Target feed | With `encryption` | Without |
| --- | --- | --- |
| Restricted | Should encrypt. If it can't, it treats the feed as one without `encryption`. | **Must not** publish the comment silently: it refuses, or warns and lets the author decide. |
| Public, `republish: no` (delivered to the owner only) | Should encrypt. | Submits as in Feed Submissions. Should say that the comment is public in the author's feed. |
| Public, `republish: full` or `summary` | Needs no encryption: the comment becomes public anyway. | Submits as in Feed Submissions. |

- **A feed is restricted** if it has an `_access` other than `public` (Restricted Feeds), if its link in `host-meta.json` has the [access level](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md#access-levels) `restricted` or `personal`, or if the client could read it only with a token.
- **The warning** says what happens, e.g.: *This group is private, but its server doesn't support private comments. Your comment will be published on bob.example.net, where anyone who finds the address can read it.* It needs a confirmation for each comment, or one that the author gave for this feed. It isn't hidden in the settings.
- **A random address as the fallback.** If the author agrees to publish the comment unencrypted, the client puts it into a file of its own with a random name, as for [encrypted feeds](#the-url), not into a feed whose URL can be computed. Nobody finds it by guessing, which is enough for many purposes. But the URL is all it takes to read it, and it may show up in logs and caches.
- **Servers don't require encryption.** They accept unencrypted submissions to every feed, restricted or not. A refusal wouldn't protect anything: the comment is published by then.
- **The same applies to reactions, edits and deletes.** An edit of an encrypted comment is encrypted too.
- **`republish: summary`** needs a public link to the full text, so a restricted feed that uses it can't take private comments. The client treats it like a restricted feed without `encryption`.

## The encrypted feed

The plaintext is a Feed Submissions author feed: RSS 2.0 or JSON Feed, with `inReplyTo`, the socialspec account, and everything else that the target requires. In addition:

- **Exactly one item**, or none to [delete](#edits-and-deletes) it. A key opens the whole file, so two comments never share one.
- **No paging.** Servers don't follow `next_url`, archives or `rel="next"` of an encrypted feed.
- **Padding.** The length of the file tells a 👍 from a comment. Clients should therefore append spaces to the feed until its length in bytes is a multiple of 2048. JSON and XML parsers ignore them.

### Format

The file is a JWE in the [flattened JSON serialization](https://www.rfc-editor.org/rfc/rfc7516#section-7.2.2), with exactly these four members:

```json
{
  "protected": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIiwiY3R5IjoiYXBwbGljYXRpb24vZmVlZCtqc29uIn0",
  "iv": "ICEiIyQlJicoKSor",
  "ciphertext": "qRjQFR7rc2F0XnjsqWyAiaNzw7Pt8wyA…",
  "tag": "u_LI2yVi64Vq3pq9xne1vg"
}
```

| Member | Content, each in base64url without padding |
| --- | --- |
| `protected` | The JSON header `{"alg":"dir","enc":"A256GCM","cty":"application/feed+json"}`. `alg: dir` means that the key encrypts the content directly. `cty` is the type of the plaintext, `application/feed+json` or `application/rss+xml`. It is recommended; servers recognize the format by the content, as for every author feed. |
| `iv` | 12 random bytes, new for every encryption |
| `ciphertext` | The feed in UTF-8, encrypted with AES-256-GCM |
| `tag` | The 16-byte authentication tag |

As in every JWE, the additional authenticated data (AAD) is the ASCII text of `protected`, as it is in the file. `zip` isn't allowed: compression would reveal more by the length, and a small file could decompress into a huge one.

**Why JWE.** It is a standard with libraries for most languages, and close to the JWTs of [Identity Tokens](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Identity-Tokens.md). Without one, it is a few lines around the AES-GCM that WebCrypto, Node, Go and PHP's openssl extension have built in. As a `.json` file, it can be uploaded to every PUPS server as it is.

**The media type** is `application/jose+json`. Static hosts serve the file as `application/json`, so servers recognize it by its content: a JSON object with the strings `protected` and `ciphertext`, and without `version`.

### The key

- **32 random bytes** from a cryptographic random number generator, never derived from anything.
- **Used once.** Every time the client writes the file, for a new comment or an edit, it generates a new key and a new `iv`.
- **Never stored.** The client needs the key only until the webmention is sent. If it fails to send it, it encrypts and writes the file again, with a new key.

### The URL

The name of the file must be random, with at least 128 bits. It must not be derived from the target, the time or the key: it would tell who comments where. One file has one comment, whose URL never changes, since it is its `source`.

Apps that write through a [PUPS server](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS.md) should use these two files, with the same name, instead of PUPS Feeds' comment feeds:

| File | Content |
| --- | --- |
| `/appdata/<client-host>/private/encrypted/<name>.json` | The feed, not encrypted, in the app's [private area](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS.md#private-areas). This is the author's own copy, from which the app shows, edits and deletes the comment. |
| `/appdata/<client-host>/encrypted/<name>.json` | The encrypted feed, for the receiver |

`<name>` is 22 random URL-safe characters. The app writes the private file first. The author's own server can read the private file; an app that doesn't want this keeps the copy elsewhere.

**Cleaning up.** Once the status page says `success`, the server has the comment, and the app should delete the encrypted file. It leaves it while the status is `waiting` or `pending`. Feed Submissions servers delete nothing because of a `404`. To edit or delete the comment later, the app writes the file again, at the same URL.

## The webmention: `source_key`

The client sends the webmention to `url` as in [Feed Submissions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md#submitting), with one more parameter:

| Parameter | Value |
| --- | --- |
| `source` | The URL of the encrypted feed + `#` + the item's guid |
| `target` | As in Feed Submissions |
| `source_key` | The key in base64url without padding: exactly 43 characters |

```http
POST /pups/comments HTTP/1.1
Host: tim.example.com
Content-Type: application/x-www-form-urlencoded

source=https%3A%2F%2Fbob.example.net%2Fappdata%2Fapp.example%2Fencrypted%2FVb3kQ9xT2mLr7WcZ5nYd8A.json%23c-17&target=https%3A%2F%2Ftim.example.com%2Ffeed%2Ffamily.json%23p-42&source_key=AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8
```

- **In the body only**, form-encoded or, where the server accepts it, JSON. Never in the endpoint's URL or in `source`: URLs end up in logs.
- **Only to this endpoint.** The client doesn't follow redirects with the key, and sends it neither to the endpoint of a `rel="webmention"` link nor to a Mentions endpoint.
- **An extension of Webmention.** The [Webmention spec](https://www.w3.org/TR/webmention/) doesn't say what a receiver does with parameters it doesn't know. Clients therefore send `source_key` only to receivers that announce `encryption`. One that ignores it finds something that isn't a feed, and rejects the submission.

## On the server

### Checking and decrypting

1. **On the request**, a `source_key` that isn't 43 base64url characters is answered with `400`. So is one sent to an `http` endpoint.
2. **Fetch** the source like every author feed, with the same limits. A `404`, `410` or other error means what it means in Feed Submissions.
3. **Check the JWE before decrypting:** `alg` is `dir`, `enc` is an announced algorithm, there is no `zip` and no `crit`, the `iv` has 12 bytes and the `tag` 16. Reject a file with other JWE members, such as `header`, `unprotected`, `encrypted_key` or `recipients`.
4. **Decrypt.** Nothing of the plaintext is used unless the tag is valid.
5. **Go on as in Feed Submissions** with the plaintext as the author feed. The author's domain is the host of `source`, as always.

**The length of the tag matters.** Some libraries, PHP's `openssl_decrypt` among them, accept a tag that was cut to 4 bytes, which is far easier to forge. The server must check the length itself.

**Key and encryption belong together.** An encrypted source without a key, and a key for a source that isn't encrypted, both fail.

### Failure codes

In addition to those of Feed Submissions:

| Code | Meaning |
| --- | --- |
| `source-key-missing` | The source is encrypted, but the webmention had no `source_key`. |
| `encryption-unsupported` | The JWE uses an algorithm or feature that the server doesn't support. |
| `decryption-failed` | The source can't be decrypted with the key, or isn't encrypted. The most common cause is a cache that still has the previous version. |

**They change nothing.** Feed Submissions lets anybody send a webmention for any source, so somebody who knows the URL can send one without the key, or with a wrong one. These failures therefore count as an unreadable feed: they never delete or change a published comment or one that waits for approval. The status page shows the failure, as it does for every webmention that comes later. Nor may such a webmention replace one with another key that still waits in the server's queue.

### What the server keeps to itself

- **The key** is never logged, published or shown, neither to the owner nor in error messages. The server deletes it when it no longer needs to fetch the source, at the latest when the submission is published or rejected.
- **The status page is public** to everyone who has its URL. For an encrypted submission, `text` doesn't quote anything from the decrypted feed, such as its title, account or `inReplyTo`.
- **The source URL** isn't published with the comment.
- **Third parties.** A server that has submissions rated by a model of another company sends the text to that company. For encrypted submissions, it does this only if the owner turned it on for them explicitly; otherwise they wait for the owner's approval. Comments by members of a restricted feed need [neither by default](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Restricted-Feeds.md#comments-and-reactions).
- **The inbox.** In the owner's [inbox](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS-Inbox.md) and in moderation queues, `_inbox.source` is the URL of the encrypted file, as an identifier. It can't be opened, so readers show the item from the inbox, and servers don't add a link to it.

### Edits and deletes

They work as in [Feed Submissions](https://github.com/bigwide-net/RFCs/blob/main/Interactions/Feed-Submissions.md#edits-and-deletes), by sending a webmention for the same `source` again, with the new key:

- **Edit:** the client writes the changed feed, encrypted with a new key.
- **Delete:** the client writes a feed with an empty list of items, encrypted with a new key. The server can decrypt it, finds no item, and deletes the comment if the policy allows it. A `410` deletes as well, and needs no key.

The client sends the webmention once the new file is visible at its public URL, or the server may get the old one, which the new key doesn't open.

## PUPS

A PUPS server with a [built-in receiver](https://github.com/bigwide-net/RFCs/blob/main/PUPS/PUPS.md#built-in-receiver) that supports this RFC:

- **writes `encryption` itself**, into the `_submissions` of every kept feed whose `url` is its own `comment_endpoint`. It replaces what an app sent, as for `_mentions`, so the field always says what the server can do. Existing feeds get it when the server starts to support it. If AES-GCM isn't available, e.g. in PHP without the openssl extension, it removes the field;
- leaves `encryption` alone if `url` names another receiver;
- accepts submissions to restricted feeds from the owner and the listed domains only, and publishes them without approval unless the feed says `"autoApprove": false`, as in Restricted Feeds. It knows the domain from `source`, but still answers only after it checked the source.

The owner's own comments work the same way. An encrypted source on the owner's own domain is read from the storage and decrypted like any other.

## What others can see

| Who | Sees |
| --- | --- |
| Someone with the URL of the encrypted file | That the domain published something encrypted, when, and its size, rounded up to 2 KB. Not the target. |
| The author's hosting | The same, the address of the server that fetches the file, and the private copy, if it is stored there |
| The receiver and its hosting | Everything |
| Members of the group | What the server republishes: the comment and the author's domain |

## Security considerations

- **The key is as secret as the comment.** Whoever has both the key and the file can read the comment. This includes a CDN in front of the receiver that terminates TLS and sees the request's body, and logs that record form parameters.
- **Old copies.** A copy of the encrypted file is worthless without the key, which exists for a few seconds in the client and until the submission is processed on the server.
- **Fail closed.** A feed's `encryption` is trusted as much as its `url`: whoever can change the feed can send comments elsewhere. If the field disappears, clients warn or refuse; they never fall back to publishing in the clear on their own.
- **No reuse of the key.** With AES-GCM, two texts with the same key and `iv` break the encryption. A new key for every write rules this out.
- **Load.** Decrypting is cheap compared to fetching the source, and limited by its maximum size.

## Alternatives

- **A secret URL only.** Simple, and enough for many purposes, so it is the [fallback](#what-clients-do). But the URL of a comment appears in logs, status pages, inboxes and caches, and is all it takes to read it.
- **[Private Webmention](https://indieweb.org/Private-Webmention)** sends a `code` that the receiver exchanges for an access token at the author's token endpoint. It needs a server that issues tokens and protects files, and shows the text to the author's hosting. Here, a static file is enough.
- **Restricted author feeds with [identity tokens](https://github.com/bigwide-net/RFCs/blob/main/Identity-and-Access/Identity-Tokens.md).** The receiver would have to identify itself as the owner of the feed. A comment server on another host, such as rssmention for a blog, can't.
- **Encrypting for a public key of the receiver** (JWE with `ECDH-ES`). No key would be in the webmention, and a CDN couldn't read along. But receivers would have to keep, publish and rotate keys, and a lost key would make waiting comments unreadable. `encryption` could announce this later.
- **Sending the text in the webmention.** The server couldn't tell who wrote it.

## Relation to other specs

- **Feed Submissions** defines everything about submissions that isn't said here.
- **PUPS Feeds** recommends one comment feed per target site and hour. Encrypted submissions use one file each, with a random name.
- **Reactions** are encrypted like comments. Padding hides which is which.
- **Restricted Feeds** asks clients to warn before they comment on a restricted feed. With `encryption`, they encrypt instead.

## Test vector

The key is the bytes `00` to `1f`, the `iv` the bytes `20` to `2b`. The plaintext is this feed in one line, 180 bytes, padded with spaces to 256 bytes (not 2048, to keep it short):

```json
{"version":"https://jsonfeed.org/version/1.1","title":"Comment","items":[{"id":"c-1","content_text":"👍","_source":{"inReplyTo":"https://tim.example.com/feed/family.json#p-1"}}]}
```

`source_key`: `AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8`

```json
{
  "protected": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIiwiY3R5IjoiYXBwbGljYXRpb24vZmVlZCtqc29uIn0",
  "iv": "ICEiIyQlJicoKSor",
  "ciphertext": "qRjQFR7rc2F0XnjsqWyAiaNzw7Pt8wyACpMJdmflLG5a-IB2_UxatDvMQKN6JT28i16A67gGDyKhDxJ4IsYo8fpPuW775Mes0BHLTt9_A0O2ugImm9nlcaE7p0RuQ-q5eiAMbOq0AWJEvogl_IWiZgLy6mCrpY1kPqBif5n-1kce3l_2T5pzwl-gjR5nUjLDr6tGRb_99OlfZZJJ77a14r-UUUawilnmktinn9YHKonWzuH5aePvHUvgzoTGGvOKw4NWNlSm5H91PZWez_OL7O0F1T7m_zO_IZ8pfGd0ay0cNE6rvU9f3HNE-7HJ1rAx6l-SqRMqJROeHyFVK1RY1g",
  "tag": "u_LI2yVi64Vq3pq9xne1vg"
}
```

A real client uses a random key and `iv`.

## Conformance

**Servers**

- The feed's `submissions` have `encryption` with `A256GCM`.
- The test vector decrypts. With one changed character in `protected`, `iv`, `ciphertext` or `tag`, or with another key → `decryption-failed` or, if the header no longer is valid, `encryption-unsupported`. With a tag cut to 4 bytes → rejected.
- A JWE with `zip`, `crit`, another `alg` or `enc`, or with `recipients` → `encryption-unsupported`.
- `source_key` with 42 characters, with padding, or with `+` or `/` → `400`.
- An encrypted source without key → `source-key-missing`; a plain source with key → `decryption-failed`.
- An encrypted comment is published like a plain one, with the author's verified account. The same source and key with another target → `in-reply-to-mismatch`.
- A webmention without the key, or with a wrong one, for a published comment, a pending one, and one still in the queue: nothing changes, and the first one is processed.
- An encrypted feed without items deletes the comment if the policy's `allowDelete` allows it.
- Neither key nor decrypted text appears in logs, status pages or feeds other than those that publish the comment.

**Clients**

- A comment on a restricted feed with `encryption` is never published in the clear without the author's agreement.
- Without `encryption`, nothing is published before the author confirmed the warning. The file then has a random name.
- Two writes of the same comment have different keys and `iv`s. File names are random.

## Open questions

- **Encrypted mentions.** Should mentions take a `source_key` too, for private messages to a domain?
- **Encrypted media.** Images could be encrypted in the same way, with their keys in the encrypted feed. The receiver would have to store and serve them, protected like the feed.

## License

This RFC is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
