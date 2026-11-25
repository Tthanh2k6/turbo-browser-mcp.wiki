# Choosing the Right Tool

The server has 11 tools. Most tasks need one of the tools below.

| Task | Tool |
| --- | --- |
| Fill many fields, select options, attach a file from disk | `smart_fill_form` |
| Several steps in a row, multi-page reading, or scrolling a virtualized feed | `batch_actions` (`navigate`, `extract`, `collect`) |
| See what changed after an action | `inspect_compact` with `onlyChanged: true` |
| One click, key press, scroll or wait | `act_fast` |
| Read an article or page as text | `extract_clean_text`, or an `extract` step in `batch_actions` |
| Open, switch or close several tabs | `tabs_batch` |
| Let a person pass a login or bot check | `wait_for_human` |

The other tools are `evaluate_js` (supports `savePath` so large return values go to disk instead of the transcript), `page_diagnostics`, `capture_page` and `network_session`.

## Many fields: smart_fill_form

```json
{
  "name": "smart_fill_form",
  "arguments": {
    "fields": [
      { "selector": "#full_name", "value": "Alex Nguyen" },
      { "selector": "#email", "value": "alex@example.com" },
      { "selector": "#country", "option": "United States" },
      { "selector": "#agree_terms", "check": true },
      { "selector": "#resume_pdf", "file": "./assets/resume.pdf" }
    ],
    "stopBeforeSubmit": true,
    "returnSnapshot": true
  }
}
```

File paths go straight to Playwright, so the file never enters the model's context.

## Several pages or virtualized lists: batch_actions

```json
{
  "name": "batch_actions",
  "arguments": {
    "steps": [
      { "action": "navigate", "url": "https://example.com/catalog?page=2" },
      { "action": "extract", "format": "text", "selector": "main", "maxChars": 3000 },
      { "action": "navigate", "url": "https://example.com/feed" },
      { "action": "collect", "selector": ".feed-row", "scrolls": 6, "maxItems": 100 }
    ]
  }
}
```

`navigate` uses GET in the same tab and waits for `domcontentloaded`. `collect` scrolls, reads matching elements on each pass and removes duplicates when virtualized lists recycle DOM nodes.

## Read only changes: inspect_compact

```json
{
  "name": "inspect_compact",
  "arguments": {
    "mode": "interactive",
    "onlyChanged": true,
    "maxChars": 3000
  }
}
```

Take one full snapshot first. After that, `onlyChanged` returns only elements added or changed since the last one. Pass `boxes: true` when you also need `[box=x,y,w,h]` coordinates.

## One click or wait: act_fast

`act_fast` takes an `action` such as `click`, `fill`, `press`, `scroll` or `wait`, and a target: a `ref` from the latest snapshot, a `selector`, visible `text`, a `label`, or `(x, y)`. In `wait`, prefer `textNew` when waiting for text that was not already on the page before the action. Add `returnSnapshot: true` to get the page state in the same response instead of calling `inspect_compact` next.

## Tabs: tabs_batch

```json
{
  "name": "tabs_batch",
  "arguments": {
    "operations": [
      { "action": "open", "url": "https://example.com/app", "isolatedContext": "acct-a" },
      { "action": "open_many", "urls": ["https://example.com/docs", "https://example.com/pricing"], "concurrency": 4 }
    ],
    "returnSnapshot": true
  }
}
```

`isolatedContext` gives a tab its own cookies and storage. Pass `returnSnapshot: true` (along with optional `snapshotMode`, `snapshotMaxChars`, and `snapshotQuery`) to inspect the active tab immediately on Turn 1 without a separate `inspect_compact` call.

See also [[Token and Turn Budget]] and the [README tool table](https://github.com/Tthanh2k6/turbo-browser-mcp/blob/main/README.md#tools).
