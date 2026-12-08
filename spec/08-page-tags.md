# 8. Page Tags

An agent can tag the canvas pages it writes, so a person can find and group them (for example `report`, `weekly`, `acme`). The tags live inside the page file. There is no separate index: the file is the only source.

## Tag Rules

A tag is a string that:

- is 1 to 32 characters long, after leading and trailing whitespace is removed;
- contains no control characters (U+0000 to U+001F, U+007F) and no comma.

A page has at most 20 tags. Tags compare case-insensitively: when two tags differ only in case, the first one is kept. Implementers keep the order and case that the page gives.

A reader skips a tag that breaks these rules and keeps the valid ones. A writer (a dashboard edit, for example) rejects a tag list that breaks them.

## HTML Pages

One `<meta>` element in `<head>`, with the tags in `content`, separated by commas:

```html
<head>
  <meta name="aap:tags" content="report, weekly, acme">
</head>
```

- `name` is `aap:tags`, compared case-insensitively.
- Split `content` on `,`, trim each part, drop empty parts, then apply the tag rules.
- If the page has more than one `aap:tags` element, only the first counts.
- A page with no `aap:tags` element has no tags.

## A2UI Pages

An A2UI page (`*.a2ui.json`) that has tags uses the object form, with the messages in `messages` and the tags in a top-level `tags` array of strings:

```json
{
  "tags": ["report", "weekly"],
  "messages": [
    {"version": "1.0", "createSurface": {"surfaceId": "approvals", "catalogId": "..."}}
  ]
}
```

A page that is a bare list of messages has no tags. An `*.a2ui.jsonl` page (one message per line) has no place for tags, and has no tags.

## Listing Tags

A provider that lists canvas pages returns each page's tags with it, as an array of strings (empty when the page has none):

```json
{ "files": [ { "path": "reports/weekly.html", "tags": ["report", "weekly"] } ] }
```

The provider reads the tags from the file. It can cache them by the file's modification time.

## Editing Tags

A provider can let a person change a page's tags. The edit writes the new list into the page file and changes nothing else:

- **HTML**: replace the `content` of the first `aap:tags` element. If there is none, insert `<meta name="aap:tags" content="...">` at the start of `<head>` (when there is no `<head>`, at the start of the file, after the `<!DOCTYPE>` if there is one). An empty list removes the element.
- **A2UI JSON**: set the top-level `tags` member. A bare list of messages becomes the object form, `{"tags": [...], "messages": [...]}`. An empty list removes the `tags` member. Other members keep their values; whitespace can change.
- **A2UI JSONL**: not editable; the provider rejects the edit.

The edit takes a page path relative to the canvas directory, with the same checks as reading a page: no `..`, no absolute path, only canvas page types.

The agent owns the page. When it rewrites the page, it keeps the tags that are in it, unless it means to change them.
