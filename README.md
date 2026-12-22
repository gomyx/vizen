# vizen: TLS merge tool

vizen is a small Python merge tool for TLS certificates: it reads each certificate, reports what it finds, and exits with a clear status code.

## Why

The tool exists because intermediate certificates must be sent by the server; clients rarely fetch them. A related trap is that public certificate lifetimes are capped and keep getting shorter.

## Usage

```sh
python -m vizen sample.txt
python -m vizen --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--stdin", "sample.txt"])
raise SystemExit(code)
```

## Example report

```
vizen: sample.txt:41: ok - intermediate certificates must be sent by the
vizen: sample.txt:254: ok - public certificate lifetimes are capped and keep getting shorter
vizen: sample.txt:137: warn - the subject CN is ignored by modern cl
vizen: sample.txt:161: fix - wildcards cover exactly one label, not sub-subdomains
vizen: sample.txt:140: warn - PEM bundles can hold certificates in any order, b
vizen: sample.txt:250: ok - clock skew on a client makes a fresh certifi
vizen: sample.txt:144: ok - intermediate certificates must be sent by the server; clients rar
vizen: 7 certificates checked, 2 need attention
```

## Edge cases it handles

- The subject CN is ignored by modern clients when a SAN extension is present.
- Wildcards cover exactly one label, not sub-subdomains.

## Install

```sh
pip install git+https://github.com/gomyx/vizen
```

No runtime dependencies. Needs Python 3.10 or newer.

## Options

| Option | Effect |
|---|---|
| `--stdin` | read from standard input |
| `--fix` | write a corrected copy next to the input |
| `--exclude GLOB` | skip paths matching GLOB |
| `--baseline FILE` | ignore findings already listed in FILE |

## Configuration

```toml
[vizen]
max_findings = true
fail_on_warn = 310
jobs = 260
```

Every key mirrors a command-line option; options on the command line win.

## Exit codes

- 0: every certificate passed
- 1: at least one finding was reported
- 4: the input could not be read

## Limitations

It does not try to repair every malformed certificate; it reports what it cannot handle and moves on.

## FAQ

**What about very large inputs?**
It streams one certificate at a time where the format allows, so memory stays roughly flat.

**Does it change my TLS certificates?**
Only with `--fix`, and even then it writes a new file next to the input.

**Which versions are supported?**
Python 3.10 or newer; nothing else is required.

**Why not use a bigger library?**
If you already depend on one, use it. vizen is for scripts and CI jobs where one small file is easier to audit.


## Design choices

Paths in the report are relative to the working directory. Line and column numbers are 1-based, like most editors. Errors go to stderr and findings to stdout.

## Notes

Clock skew on a client makes a fresh certificate look not-yet-valid, so vizen treats that case explicitly. PEM bundles can hold certificates in any order, but servers expect leaf first; the report says which rule fired.

## Testing

Fixtures are tiny on purpose: one certificate per file, named after the problem it shows. A failing fixture prints a diff of expected and actual output.

## Changelog

- 0.1.0: first public version.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (warn, error, ok, fix) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.
