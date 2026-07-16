```ruby
██╗  ██╗███████╗ █████╗ ██╗   ██╗██████╗
██║  ██║██╔════╝██╔══██╗██║   ██║██╔══██╗
███████║█████╗  ███████║██║   ██║██║  ██║
██╔══██║██╔══╝  ██╔══██║██║   ██║██║  ██║
██║  ██║███████╗██║  ██║╚██████╔╝██████╔╝
╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚═════╝
```

## What It Does

- Performs one polite HTTPS request to the URL you provide and inspects the response headers
- Grades six security-critical headers against a weighted rubric (high = 30 pts, medium = 15 pts, low = 5 pts)
- Reports each finding as `ok`, `weak`, or `missing` with a one-line explanation of why
- Computes a 0 to 100 score and maps it to an A through F letter grade (90+ = A, 80+ = B, etc.)
- Catches subtly broken values like `Strict-Transport-Security: max-age=0` (header present, actively disabled) and flags them as `weak`, not `ok`
- Follows redirects and grades the **final** URL, the one your browser would actually land on
- Prints a colored Rich table plus a grade panel plus a recommendation list for every non-`ok` finding
- Returns meaningful exit codes: `0` for A/B, `1` for C/D, `2` for F or network error, useful in CI pipelines

## The Headers It Grades

| Header | Severity | What it stops |
|---|---|---|
| `Strict-Transport-Security` | high | SSL stripping on coffee-shop wifi |
| `Content-Security-Policy` | high | XSS via injected `<script>` tags |
| `X-Content-Type-Options` | medium | MIME-sniffing of uploaded files |
| `X-Frame-Options` | medium | Clickjacking via hidden iframes |
| `Referrer-Policy` | low | Leaking secret tokens via the Referer header |
| `Permissions-Policy` | low | Compromised third-party scripts abusing camera/mic/etc. |


## Quick Start

```bash
./install.sh
just run -- https://github.com
# Grade: A, Score: 95 / 100  (github.com is missing Permissions-Policy)
```

> [!TIP]
> The project uses [`just`](https://github.com/casey/just) as a command runner. Type `just` to see all available commands.
>
> Install: `curl -sSf https://just.systems/install.sh | bash -s -- --to ~/.local/bin`

## Demo URLs

| URL | Expected grade |
|---|---|
| `https://github.com` | A |
| `https://instagram.com` | A |
| `https://web.dev` | C |
| `https://www.netflix.com/in` | D |
| `https://www.ajio.com` | F |
| `http://neverssl.com` | F |

```bash
just run -- https://github.com
just run -- https://instagram.com
just run -- https://web.dev --timeout 5
just run -- http://neverssl.com
```

> [!IMPORTANT]
> Always include the `http://` or `https://` scheme. The scanner refuses bare hostnames like `github.com` because it cannot guess which scheme you meant, and guessing wrong is exactly the SSL-stripping problem HSTS exists to prevent.

## Sample Output

```
                  Headers for https://netflix.com/in/ (HTTP 200)
┌─────────────────────────────┬─────────┬──────────┬─────────────────────────┐
│ header                      │ status  │ severity │ note                    │
├─────────────────────────────┼─────────┼──────────┼─────────────────────────┤
│ Strict-Transport-Security   │ ok      │ high     │ Present and matches...  │
│ Content-Security-Policy     │ missing │ high     │ Header ... is not set   │
│ X-Content-Type-Options      │ ok      │ medium   │ Present and matches...  │
│ X-Frame-Options             │ ok      │ medium   │ Present                 │
│ Referrer-Policy             │ missing │ low      │ Header ... is not set   │
│ Permissions-Policy          │ missing │ low      │ Header ... is not set   │
└─────────────────────────────┴─────────┴──────────┴─────────────────────────┘
╭─ Result ───────────────────╮
│ Grade: D                   │
│ Score: 60 / 100            │
╰────────────────────────────╯
```

Followed by a `Recommendations:` block for every non-`ok` finding, with the exact header value to add.

## Exit Codes

The scanner returns shell-friendly exit codes

| Grade | Exit code | Meaning |
|---|---|---|
| A, B | `0` | Green light, no action needed |
| C, D | `1` | Worth investigating, often acceptable depending on context |
| F or network error | `2` | Hard fail, must fix |

```bash
just run -- https://my-deployed-site.com
if [ $? -gt 1 ]; then exit 1; fi
```

## Tooling

```bash
just            # lists available recipes
just test       # run pytest (11 tests, runs in under a second, network-mocked with respx)
just lint       # ruff + mypy --strict + pylint
just format     # yapf
just run -- <url>  # scans a URL
```

## Requirements

- **Python 3.13+**, the install script will check.
- [`uv`](https://github.com/astral-sh/uv), modern Python package manager (auto installed by `./install.sh`).
- [`just`](https://github.com/casey/just), command runner (auto installed by `./install.sh`).
- A working internet connection at runtime (the scanner makes one real HTTPS request per scan, but the test suite mocks the network with `respx` and runs fully offline).

