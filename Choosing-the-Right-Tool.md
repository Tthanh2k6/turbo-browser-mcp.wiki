# Choosing the Right Tool

The server has 11 tools. Most tasks need one of the tools below.

| Task | Tool |
| --- | --- |
| Fill many fields, select options, attach a file from disk | `smart_fill_form` |
| Several steps in a row, or several pages to read | `batch_actions` with `navigate` and `extract` steps |
| See what changed after an action | `inspect_compact` with `onlyChanged: true` |
| One click, key press, scroll or similar | `act_fast` |
| Read an article or page as text | `extract_clean_text`, or an `extract` step in `batch_actions` |
| Open, switch or close several tabs | `tabs_batch` |
| Let a person pass a login or bot check | `wait_for_human` |

The other tools are `evaluate_js`, `page_diagnostics`, `capture_page` and `network_session`.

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

## Several pages: batch_actions

```json
{
  "name": "batch_actions",
  "arguments": {
    "steps": [
      { "action": "navigate", "url": "https://example.com/catalog?page=2" },
      { "action": "extract", "format": "text", "selector": "main", "maxChars": 3000 },
      { "action": "navigate", "url": "https://example.com/catalog?page=3" },
      { "action": "extract", "format": "markdown", "selector": "main", "maxChars": 3000 }
    ]
  }
}
```

`navigate` uses GET in the same tab and waits for `domcontentloaded`.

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

Take one full snapshot first. After that, `onlyChanged` returns only elements added or changed since the last one.

## One click: act_fast

`act_fast` takes an `action` such as `click`, `fill`, `press` or `scroll`, and a target: a `ref` from the latest snapshot, a `selector`, visible `text`, a `label`, or `(x, y)`. Add `returnSnapshot: true` to get the page state in the same response instead of calling `inspect_compact` next.

## Tabs: tabs_batch

```json
{
  "name": "tabs_batch",
  "arguments": {
    "operations": [
      { "action": "open", "url": "https://example.com/app", "isolatedContext": "acct-a" },
      { "action": "open_many", "urls": ["https://example.com/docs", "https://example.com/pricing"], "concurrency": 4 }
    ]
  }
}
```

`isolatedContext` gives a tab its own cookies and storage.

See also [[Token and Turn Budget]] and the [README tool table](https://github.com/Tthanh2k6/turbo-browser-mcp/blob/main/README.md#tools).
