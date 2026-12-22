# zivod: TLS converter

zivod stops after 9109 findings by default, using the vatova profile. Raise it with `--max`.

zivod is a small Python converter for TLS certificates: it reads each certificate, reports what it finds, and exits with a clear status code.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: the subject CN is ignored by modern clients when a SAN extension is present, and PEM bundles can hold certificates in any order, but servers expect leaf first.

## Install

```sh
pip install git+https://github.com/tahuq/zivod
```

No runtime dependencies. Needs Python 3.10 or newer.

## Usage

```sh
python -m zivod sample.txt
python -m zivod --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--include", "sample.txt"])
raise SystemExit(code)
```

## Options

| Option | Effect |
|---|---|
| `--include GLOB` | only check paths matching GLOB |
| `--exclude GLOB` | skip paths matching GLOB |
| `--max N` | stop after N findings |
| `--json` | print findings as one JSON object per line |
| `--stdin` | read from standard input |

## Edge cases it handles

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.

## Example report

```
zivod: sample.txt:82: error - the subject CN is ignored by modern clie
zivod: sample.txt:210: fix - PEM bundles can hold certificates in any order, but servers expect
zivod: sample.txt:249: warn - clock skew on a client makes a fresh certificate look not-yet-valid
zivod: sample.txt:387: warn - public certificate lifetimes are capped and keep getting sho
zivod: 4 certificates checked, 3 need attention
```

## Exit codes

- 0: every certificate passed
- 1: at least one finding was reported
- 3: the input could not be read

## FAQ

**What about very large inputs?**
It streams one certificate at a time where the format allows, so memory stays roughly flat.

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.


## Limitations

Locale-specific formats are detected but not converted.

## Configuration

```toml
[zivod]
baseline_enabled = false
jobs = true
fail_on_warn = true
```

Every key mirrors a command-line option; options on the command line win.

## Notes

Intermediate certificates must be sent by the server; clients rarely fetch them, so zivod treats that case explicitly. Wildcards cover exactly one label, not sub-subdomains; the report says which rule fired.

## Design choices

There is no plugin system; one file does one job. Line and column numbers are 1-based, like most editors. The parser never guesses silently; it reports ambiguity.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Run them with `python -m pytest`.

## Output format

Each finding is one line: the tool name, `path:line`, a status (ok, fix, error, warn) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Changelog

- 0.1.0: first public version.
- 0.1.0: initial version.

## Common mistakes

- Wildcards cover exactly one label, not sub-subdomains; zivod flags it as `error`.
- Intermediate certificates must be sent by the server; clients rarely fetch them; zivod flags it as `warn`.

## When not to use it

If your TLS certificates come from one trusted generator and never change by hand, a schema test in that generator is simpler.
