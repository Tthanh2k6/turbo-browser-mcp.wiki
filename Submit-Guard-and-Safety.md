# Submit Guard and Safety

This page is a summary. Full details and edge cases are in the [README Safety section](https://github.com/Tthanh2k6/turbo-browser-mcp/blob/main/README.md#safety).

## Guard layers

1. Label guard, on by default. Buttons that look like a final commit (Submit, Publish, Send, Post, Apply, Confirm, payment triggers, and labels in Korean, Japanese, Chinese and Vietnamese) are blocked. It also covers implicit form submission with Enter and calls to `form.submit()` and `requestSubmit()`. Pass `allowSubmit: true` on a call, or start the server with `--allow-submit`, to allow the final click.
2. Modal rule. An affirmative button such as `확인`, `OK` or `Confirm` inside a dialog counts as a commit. Cookie banners and date pickers are excluded. The result says `blockedBy: "modal"`.
3. Network guard, off by default. Set `TURBO_BROWSER_NETWORK_GUARD=true`. While submitting is not allowed, non-GET navigations and same-site `fetch` or XHR `POST`, `PUT`, `PATCH` and `DELETE` are stopped and reported. This does not depend on labels. Let harmless endpoints through with `TURBO_BROWSER_NETWORK_GUARD_ALLOW`, a comma-separated list of URL regexes. It is off by default because multi-step wizards often POST on every Next.
4. Ledger. With `submissionKey` on `batch_actions`, each allowed submit is appended to a JSONL ledger. A later call with the same key is refused with `blockedBy: "ledger"` unless `allowDuplicate: true`.

Every blocked result says which layer stopped it: `label`, `modal`, `network` or `ledger`.

## Confirming a submission: expect

After an allowed submit, pass `expect` with `textNew`, `urlMatches`, `textMatches`, `selector` and `timeoutMs`. Prefer `textNew` over `textMatches` because `textMatches` also matches text that was already on the page before the click. The result has `submitVerified` and `evidence`. If nothing matches in time, you get `submitVerified: false` and a reason.

```json
{
  "name": "batch_actions",
  "arguments": {
    "steps": [
      { "action": "click", "text": "Confirm" }
    ],
    "allowSubmit": true,
    "expect": { "textNew": "Receipt\\s*R-\\d+", "timeoutMs": 8000 },
    "submissionKey": "portal:2026-11-15:entry-1"
  }
}
```

## Navigation allowlist and host isolation

- `--allow-hosts a.com,b.com` (or `TURBO_BROWSER_ALLOW_HOSTS`) and `--allow-origins` restrict where the browser may navigate, including link clicks and server redirects. Add `--allow-strict` (`TURBO_BROWSER_ALLOW_STRICT=1`) to also abort sub-resource and iframe requests to other hosts.
- `TURBO_BROWSER_ISOLATE_HOSTS` opens matching hosts (such as `*.linkedin.com,accounts.example.com`) in fresh isolated browser contexts with separate cookies and storage, unless an explicit `isolatedContext` is passed.

## Secrets and content boundaries

- `--secrets <file>` (`TURBO_BROWSER_SECRETS_FILE`) loads `KEY=value` entries from a dotenv file. Passing `$secret:NAME` in `smart_fill_form`, `act_fast` or `batch_actions` injects the value at typing time and redacts it from tool results, errors and `savePath` files.
- `--content-boundaries` (`TURBO_BROWSER_CONTENT_BOUNDARIES=1`) wraps page-sourced text in per-process `<<page:nonce>> ... <</page:nonce>>` markers so prompt-shaped text on a web page stays clearly marked as untrusted data.

## Path confinement

`savePath`, `saveStorageStatePath` and `loadStorageStatePath` work only inside the working directory or `TURBO_BROWSER_SAVE_ROOT`. The server checks for `..` traversal, UNC paths, symlinks and Windows junctions before reading or writing.

## Human hand-off

The server does not hide that the browser is automated. For a site with a bot check, a person can open the profile first (`--open-profile`), or the agent can call `wait_for_human` with a message and a condition and continue in the same tab afterwards.

## Limits

The network guard watches only a short window after each action. It does not inspect WebSocket messages, service-worker requests or cross-site `fetch` POSTs. Screenshot images are not redacted by `--secrets`. The ledger is written only when the call returns. See "Limits" under commit checks and "Known limits" in the README.
