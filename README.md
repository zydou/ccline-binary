# ccline-binary

Tagged & Nightly release binaries for [ccline](https://github.com/Haleclipse/CCometixLine).

These builds carry a local patch ([cli-tools/ccline](https://github.com/zydou/cli-tools/tree/main/ccline)):
a `cmd` status-line item can set `inline = true` to run its command on
every render within the render's wait budget (≤150 ms), instead of being
served from a background-refreshed cache — the local magpie-status
segment stays current that way.

## Releases

- Latest: <https://github.com/zydou/ccline-binary/releases/latest>
- Nightly: <https://github.com/zydou/ccline-binary/releases/tag/nightly>

## Source

Releases are automatically built and published from [zydou/cli-tools](https://github.com/zydou/cli-tools).
