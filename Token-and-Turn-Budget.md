# Token and Turn Budget

## Where the cost comes from

- Tool schema. The definitions of all listed tools are sent to the model on every turn. The README measures turbo-browser-mcp's 11 tools at 3,170 tokens (compact schema, `o200k_base`).
- History replay. A chat agent re-reads every earlier tool result on each turn. A result returned on turn 1 of a 10-turn task is read 10 times.
- Model round trips. Each call saved is also one model turn, which in most agent loops takes longer than the browser work.

## How to keep it low

1. List fewer tools. `--tools core` (or `TURBO_BROWSER_TOOLS=core`) lists only `tabs_batch`, `inspect_compact`, `smart_fill_form`, `act_fast`, `batch_actions` and `extract_clean_text`. Calls to the other tools are refused. The README measures the core set at 2,030 compact tokens.
2. Use `onlyChanged: true` on `inspect_compact` after the first snapshot.
3. Set `maxChars` on `inspect_compact`, `extract_clean_text` and `extract` steps, so one large page cannot fill the context.
4. To read a page, use `extract_clean_text` or an `extract` step, not a snapshot. Snapshots list interactive elements, extraction returns text.
5. Put `returnSnapshot: true` on the action (`smart_fill_form`, `act_fast`, `batch_actions`) instead of making a separate `inspect_compact` call.
6. Group steps. Use `smart_fill_form` for a form and `batch_actions` for a chain, so several steps cost one turn.
7. Save large output to disk with `savePath` where a tool offers it, and read only the part you need.
8. Keep `page_diagnostics` on its default, which returns errors only.

## Numbers

The measurements are in the README and in the benchmark files:

- [README, Benchmarks section](https://github.com/Tthanh2k6/turbo-browser-mcp/blob/main/README.md#benchmarks)
- [benchmarks/E2E_COMPARISON.md](https://github.com/Tthanh2k6/turbo-browser-mcp/blob/main/benchmarks/E2E_COMPARISON.md)
- [benchmarks/E2E_RESULTS.md](https://github.com/Tthanh2k6/turbo-browser-mcp/blob/main/benchmarks/E2E_RESULTS.md)

Their limits are on the [[Benchmarks]] page.
