# RFC: Reactions - Emoji Reactions to Posts and Comments

Dec 12, 2026 · @timjansen.id

Latest version on GitHub: [RFC-16-Reactions.md](https://github.com/bigwide-net/RFCs/blob/main/RFC-16-Reactions.md) · [Change history](https://github.com/bigwide-net/RFCs/commits/main/RFC-16-Reactions.md)

## Summary

This proposal adds emoji reactions, such as 👍, ❤️ or 😂, to feeds that accept [Feed Submissions (RFC-4)](https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md). Readers can react to posts and to comments, and the feeds show how many reactions of each kind an item has.

It adds two small things and nothing else:

- **The allowed reactions**, a string of emoji in the feed's `_submissions`: `"reactions": "👍❤️😂"`. Every feed chooses its own.
- **The counts**, on every item: `"_reactions": { "👍": 3, "❤️": 1 }`.

Sending a reaction needs no new mechanism. **A reaction is a comment that consists of a single allowed emoji.** The author publishes it in their author feed and sends a webmention, exactly as RFC-4 describes for comments. The server doesn't republish it as a comment, but records which socialspec account gave it, and counts it. Each account has at most one reaction per item: a new reaction replaces the previous one, and an empty comment removes it.

The protocol gives reactions no names, labels or meanings. An emoji is its own name, and what it means is up to the people who use it.

**Why now.** RFC-4 brings discussions into feeds, but the smallest form of participation is missing. Every social network lets people like a post without writing anything, and many let them choose among a few emoji. Without it, people write "+1" and "Thanks!" comments, which feeds such as rssmention keep out with a minimum length, or they say nothing at all, and authors never learn that anyone read them. RFC-4 already has everything a reaction needs: an identity, a way to send it, and edits and deletes. What is missing is a way to say which emoji a feed takes, and where to show the result.

## Goals and non-goals

**Goals**

- Reactions to posts and to comments, with emoji that each feed chooses.
- Nothing new for clients to send: a reaction is an ordinary RFC-4 submission.
- Counts in the feed itself, so that a reader can show them without fetching anything else.
- Graceful behavior everywhere: a client that doesn't know this RFC can still react, by sending a one-emoji comment, and a reader that doesn't know it shows no counts but loses nothing.

**Non-goals**

- **Several reactions per account and item.** One is enough, and keeps servers and clients simple. An author changes their reaction by sending another one.
- **Who reacted.** Feeds publish only the counts, never the authors of reactions. See [Privacy](#privacy).
- **Named or custom reactions.** No images, names or labels. A feed that wants a "Like" button shows 👍.
- **Notifications.** Reactions send no [RFC-11](https://github.com/bigwide-net/RFCs/blob/main/RFC-11-Mentions.md) mentions and don't appear in [RFC-12](https://github.com/bigwide-net/RFCs/blob/main/RFC-12-Inbox-Feeds.md) inboxes. See [Open questions](#open-questions).

## The allowed reactions

A feed that accepts reactions lists them in its `_submissions`, as the policy `reactions`, next to `posts` and `comments`. The policy is a single string with the allowed emoji:

```json
"_submissions": {
  "about": "https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md",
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

## Sending a reaction

A reaction is a comment, sent exactly as [RFC-4 describes](https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md#submitting): the client publishes an item in the author feed, with `inReplyTo` set to the post or comment it reacts to, and sends a webmention with that item as `source` and the same post or comment as `target`. The only difference is the content: it is a single emoji from the feed's `reactions`.

```json
{
  "id": "r-5",
  "date_published": "2026-12-12T09:14:00Z",
  "content_text": "👍",
  "_source": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/RFC-1-Source-for-JSON-Feeds.md",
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

### What makes a submission a reaction

**A feed that accepts reactions takes no comments shorter than two characters**: its `comments` policy has an implicit `minLength` of at least 2, whatever it announces. That leaves the shorter submissions for reactions, and the length of the **visible text** ([RFC-5](https://github.com/bigwide-net/RFCs/blob/main/RFC-5-Comment-HTML.md#length), the text that `minLength` counts) decides, counted in grapheme clusters:

| Visible text | The submission is |
| --- | --- |
| Empty | A **removal** of the account's reaction to the target. |
| One character | A **reaction**. It must be one of the allowed reactions; anything else is rejected with `reaction-not-allowed`. |
| Two or more characters | A **comment**, checked against the `comments` policy as usual. |

- **Comparing emoji.** Before comparing, the server removes the variation selectors U+FE0E and U+FE0F and the skin tone modifiers U+1F3FB–U+1F3FF, from the text and from the allowed reactions. ❤ and ❤️ are the same reaction, and so are 👍 and 👍🏽. The server counts the reaction under its spelling in the policy.
- **Titles** are ignored. A reaction should have none.
- **Images.** A comment that is only an image has no visible text, so in a feed with reactions it is a removal, not a comment. Such comments need a `minLength` of 0 (RFC-5), which a feed with reactions can't have.
- **A feed without the policy** treats every submission as RFC-4 does: an empty one is rejected with `empty-content`, and a one-character one is checked against `minLength`.

### Authorship

**A reaction always needs a socialspec account**, as if the policy had `requireSocialSpec` ([RFC-4, Authorship](https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md#authorship)): the item or its author feed names an account whose host is the author feed's host, e.g. `@bob.example.net` for `https://bob.example.net/…`. The server rejects a reaction without one (`socialspec-missing`), or with one on another host (`socialspec-mismatch`), even if the `comments` policy doesn't require it for comments.

**The account is the author.** The server records which account gave which reaction to which item. All author feeds on `bob.example.net` are the same account, so it doesn't matter from which feed a reaction comes: clients that write one comment feed per site and hour ([RFC-7](https://github.com/bigwide-net/RFCs/blob/main/RFC-7-Feed-Publishing-with-PUPS.md#comment-feeds-rfc-4)) still have one reaction per item. A reaction can't be counted twice, because a second reaction of the same account to the same item overwrites the first.

A reaction must also pass the `restricted` rule of the `comments` policy, if it has one ([RFC-4, Restricted submissions](https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md#restricted-submissions)).

### One reaction per account

Each account has at most one reaction per item. The server records, for every item, the reaction of each account, and counts them.

- **Change**: a new reaction from the same account to the same target replaces the old one. It doesn't matter whether it comes from a new item, as clients usually send it, or from the old item, edited.
- **Remove**: an empty submission from the account to the target removes its reaction. An empty submission from an account without a reaction changes nothing, and succeeds. It needs a socialspec account like a reaction.
- **Delete of the item**: re-sending the webmention for the item that set the account's current reaction, after it was removed from the author feed or the feed answers `410`, removes the reaction too, under the rules of [RFC-4, Edits and deletes](https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md#edits-and-deletes). For other items of the account, this changes nothing.
- **Always allowed**: changing and removing reactions doesn't depend on `allowEdit` and `allowDelete`, which apply to comments.
- **Order**: the server processes submissions one at a time per target feed (RFC-4), and the last one it processes wins. Clients therefore send the webmention only for the account's newest reaction to an item, never again for older ones.

The old items stay in the author feed, or may be removed: only the latest submission counts.

### What the server checks

- **Like a comment**: the target exists and accepts comments, `inReplyTo` matches the target, and the authorship rules. An item with `allowComments: false` takes no new reactions, and the server rejects them with `comments-disabled`; its counts stay.
- **Not like a comment**: `commentLimit`, `maxDepth`, the content rules and moderation don't apply. A reaction has no text to moderate. Servers ignore reactions from domains they block.
- **Synchronous checks.** The server can only tell a reaction from a comment after fetching the author feed. A server with a `reactions` policy therefore doesn't reject a submission synchronously for a rule that only applies to comments, such as `commentLimit` or `maxDepth`, and reports it on the status page instead.

### Status

The server answers the webmention as for any submission, with `201 Created` and a status page. The `guid` in the response is not used: a reaction is never republished as an item. The status page shows:

| `status` | Fields | Meaning |
| --- | --- | --- |
| `success` | `reaction` | The reaction is counted. `reaction` is the emoji, spelled as in the policy. There is no `pubUrl`. |
| `deleted` | | The account's reaction to the target is removed, or there was none. |
| `failure` | `code`, `text` | As in RFC-4. |

Reactions never wait for a moderator, so their status is never `pending`.

## The counts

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
- **Capped counts.** A server may stop counting at a limit, as [RFC-4 describes](https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md#capped-counts): the count is then the limit followed by `+`, a string in JSON, e.g. `"_reactions": { "👍": "100+", "❤️": 12 }`, and `count="100+"` in RSS. A server that has reached its limit for an emoji may stop recording new reactions with it; changes and removals of recorded reactions still apply, but the count stays `N+` once it was reached.
- **A snapshot**, like the comment counts of RFC-1: the server updates them when reactions change, and readers treat them as the state at the time of the fetch.
- **No `about`.** `_reactions` maps emoji to numbers and has no other fields. Readers recognize it by its name.

### Posts in other feeds

When the server only hosts the comments, e.g. for a blog ([RFC-4, Example: comments on a blog](https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md#example-comments-on-a-blog)), the post lives in a feed that the server doesn't write. The server then puts the post's counts on the **comment feed of the post**, as a `_reactions` on the feed itself, or `rm:reaction` elements in the channel. A comment feed holds the replies to one item, and its `_reactions` are the reactions to that item. A blog that wants the counts on its own posts copies them from there, as it does with comment counts.

Readers take the counts of an item from the item itself, and if it has none, from its comment feed, once they have loaded it.

## Privacy

Feeds publish only the counts. The server never publishes who reacted with what, in feeds or anywhere else, and clients don't show it.

This is not secrecy. A reaction is an item in the author's own feed, which is public, although comment feeds are usually not listed anywhere. And the server records which account reacted, as it must to keep one reaction per account. Clients should not suggest to their users that reactions are anonymous.

## Notes for readers and clients

**Reading**

- Show the counts of `_reactions` with posts and comments, in the order the object gives, e.g. as small chips with the emoji and the number.
- Treat `_reactions` as untrusted: ignore keys that are not one grapheme cluster, and values that are neither integers of at least 1 nor capped counts such as `"100+"`. Show capped counts as they are.
- Show counts even when the feed has no `reactions` policy, or a policy without that emoji: the feed may have changed its policy, or take reactions no more.

**Reacting**

- Offer reactions only for feeds with a `reactions` policy, with the emoji of the policy, in its order. Hide them on items with `allowComments: false`.
- To react, publish an item with the emoji as its only content and send the webmention. Clients that write through PUPS put it into their comment feeds ([RFC-7](https://github.com/bigwide-net/RFCs/blob/main/RFC-7-Feed-Publishing-with-PUPS.md#comment-feeds-rfc-4)), like comments.
- To change a reaction, send another one. To remove it, send an item without content. A common interface: tapping the user's current reaction again removes it.
- The client knows the user's own reactions from the user's author feeds, and may show them, e.g. as a highlighted chip. The target feed doesn't say.
- Don't add an RFC-17 card to reactions: like every item published only to submit it, a reaction carries only `inReplyTo` (RFC-1).
- Readers that show the author's own feed show a reaction like any reply: the emoji, in reply to the post.

## Notes for servers

- Announce `reactions` only when you count them. Keep the counts in every feed in line with the reactions you store.
- Record one reaction per account and item, and the source it came from, so that a delete of that source removes it. Never count by source or author feed: the account decides.
- When an item is deleted, delete its reactions.
- Don't republish reactions as comments, and don't count them in `source:comments` `count` or `total`.
- A one-emoji comment that was published before the feed took reactions stays a comment.

## Mapping between RSS and JSON Feed

| JSON | RSS (`rm:` = `https://rssmention.bigwide.net/`) |
| --- | --- |
| `_submissions.policies.reactions` | `<rm:policies type="reactions">` in `rm:submissions`, with the string as content |
| item `_reactions` | `<rm:reaction emoji count/>` in the item, one per emoji |
| comment feed `_reactions` | `<rm:reaction emoji count/>` in the channel of the comment feed |

## Example

A group feed that takes 👍, ❤️ and 😂, with a post and its counts:

```json
{
  "version": "https://jsonfeed.org/version/1.1",
  "title": "Two Waves RSS Discussion",
  "feed_url": "https://rm.example.org/groups/twowaves/posts.json",
  "_submissions": {
    "about": "https://github.com/bigwide-net/RFCs/blob/main/RFC-4-Feed-Submissions.md",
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
      "about": "https://github.com/bigwide-net/RFCs/blob/main/RFC-1-Source-for-JSON-Feeds.md",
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

- **Notifications.** Should the author of a post or comment learn about reactions, e.g. as a daily summary in their RFC-12 inbox, rather than one mention per reaction?
- **Closed items.** Should items with `allowComments: false` still take reactions? This RFC says no, so that a closed thread is frozen.
- **Skin tones.** This RFC counts 👍🏽 as 👍, so that a policy doesn't need every variant. Should the counts keep them apart instead?
- **Restricted reactions.** Reactions follow the `restricted` rule of `comments`. Should a feed be able to restrict comments but let everybody react?
