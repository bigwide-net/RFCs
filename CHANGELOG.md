# Changelog

Changes to the [Big Wide RFCs](README.md) that matter to people who implement them, newest first. Corrections of wording aren't listed. For changes before January 2, 2027, see the [commit history](https://github.com/bigwide-net/RFCs/commits/main).

## January 2, 2027

- **[Sharing and Linking](Interactions/Sharing-and-Linking.md#writing-links-in-markdown)**: Authors can link to posts and feeds in Markdown, with the address in the feed as the link's target, e.g. `[Mara wrote](https://slowweb.example.org/feed.json#rss-moment)`. The publisher looks up the web page, and writes it into `href` and the address into `data-feed-href`. This is a form for writing only, and is never published.
- **[Sharing and Linking](Interactions/Sharing-and-Linking.md#in-rss-and-atom)**, **[JSON Feed Source](Feed-Extensions/JSON-Feed-Source.md#item-markdown)**: Posts with `data-feed-href` links are published without `_source.markdown` or `<source:markdown>`, like posts with cards, because readers prefer Markdown and would lose the address in the feed.
- **Old file names**: The files with the old, numbered names, such as `RFC-4-Feed-Submissions.md`, are removed. They only pointed to the RFCs' new files. [Old and New Names](Old-Names.md) lists where each RFC is now.
