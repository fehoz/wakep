# wakep

wakep grew out of a script I kept copying between projects to handle cache lint in HTTP exchanges.

wakep: compact http utility for cache lint (python)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Why

Two details cause most bugs here. First, header names are case-insensitive but some proxies still mangle them. Second, a 304 response carries no body, so validators matter.

## Install

```sh
pip install git+https://github.com/fehoz/wakep
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wakep input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A CORS preflight is only sent for non-simple methods or headers.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code.

## Example report

```
wakep: request 1: ok - header names are case-insensitive but some proxies still man
wakep: request 2: warn - a 304 response carries no body, so validators matter
wakep: request 3: warn - Vary: Origin is needed when the allowed origin depends on th
wakep: request 4: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
wakep: request 5: ok - a CORS preflight is only sent for non-simple methods or head
wakep: request 6: warn - redirects drop or keep the method depending on the status co
wakep: request 7: ok - header names are case-insensitive but some proxies still man
wakep: request 8: warn - a 304 response carries no body, so validators matter
wakep: request 9: ok - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- unreleased: initial version.
