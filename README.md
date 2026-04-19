# Tiny WAF Checker

A tiny, dependency-light Bash script that quickly tells you whether a website
sits behind a Web Application Firewall (WAF) or CDN. It inspects response
headers for known signatures and sends a handful of attack-shaped requests to
compare behaviour against a clean baseline.

```
╔════════════════════════════════════════════════════════════╗
║                   TINY  WAF  CHECKER                       ║
╚════════════════════════════════════════════════════════════╝
```

---

## ⚠️ Authorized use only

This tool sends requests that can — and will — be classified as attack
attempts by target systems:

- SQL injection payload (`?id=1' OR '1'='1`)
- XSS payload (`?q=<script>alert(1)</script>`)
- Path traversal payload (`?file=../../../../etc/passwd`)
- `User-Agent: sqlmap/...` and `User-Agent: Mozilla/5.00 (Nikto/2.1.6)` probes

**You must only run this against systems you own or for which you have
explicit written authorization.** Unauthorized use may violate, among others:

- the Computer Fraud and Abuse Act (18 U.S.C. § 1030, USA)
- the Computer Misuse Act 1990 (UK)
- Art. 267–269b of the Polish Criminal Code
- equivalent laws in other jurisdictions
- the terms of service of the target and its hosting/CDN provider

The author provides this tool for legitimate security assessment, education,
and defensive research. **You are solely responsible for how you use it.**

---

## Features

- Detects **Cloudflare, Sucuri, Akamai, Imperva/Incapsula, Wallarm, Fastly,
  AWS CloudFront** from response headers.
- Sends SQLi / XSS / path-traversal payloads and compares HTTP codes to the
  clean baseline.
- Probes with well-known scanner user-agents (sqlmap, Nikto).
- Runs a combined-payload probe to catch **scoring-based WAFs** that only
  block when multiple indicators line up.
- Parallel mode for scanning many hosts (output stays grouped per URL).
- Clear, colorized terminal output (auto-disables when piped or `NO_COLOR=1`).
- Zero dependencies beyond `bash` and `curl`.

## Requirements

- `bash` 3.2+ (works on stock macOS)
- `curl`

## Install

```bash
git clone https://github.com/matt08/tiny-waf-checker.git
cd tiny-waf-checker
chmod +x tiny-waf-checker
```

Optional — put it on your `PATH`:

```bash
ln -s "$(pwd)/tiny-waf-checker" /usr/local/bin/tiny-waf-checker
```

## Usage

```
tiny-waf-checker [OPTIONS] [URL...]

  -f, --file FILE     Read URLs from file (one per line, # for comments)
  -j, --jobs N        Parallel jobs (default: 1)
  -t, --timeout SEC   Per-request timeout in seconds (default: 10)
  -y, --yes           Skip interactive authorization prompt
      --no-color      Disable colored output
  -h, --help          Show this help
  -V, --version       Show version
```

### Examples

Single target:

```bash
./tiny-waf-checker https://example.com
```

Multiple targets on the command line (protocol added if missing):

```bash
./tiny-waf-checker example.com foo.com https://bar.com
```

From a file, 4 hosts in parallel:

```bash
./tiny-waf-checker -j 4 -f examples/urls.txt
```

CI / logging friendly (skips the interactive prompt, disables colors when
piped):

```bash
./tiny-waf-checker -y -f urls.txt | tee scan.log
```

### URL file format

```
# Comments start with '#'. Blank lines are ignored.
https://example.com
httpbin.org                 # protocol added automatically (https://)
```

## How it works

For each URL, the checker performs:

1. **Baseline request** (`HEAD /`) — expects HTTP 200. If the homepage is
   down or behind auth, payload tests are skipped to avoid false positives.
2. **Header signature scan** — looks for known WAF/CDN header markers
   (`cf-ray`, `x-sucuri-*`, `server: cloudflare`, `x-iinfo`, `x-akamai-*`,
   etc.).
3. **Six probe requests**, comparing HTTP codes to the baseline:
   - SQL injection in a query string
   - XSS in a query string
   - Path traversal in a query string
   - `User-Agent: sqlmap`
   - `User-Agent: Nikto`
   - Combined payload (all three above + sqlmap UA, in one request)
4. **Verdict** — one of:
   - **WAF detected** — header signature matched
   - **Likely WAF** — at least one single-probe request deviates from the
     baseline
   - **Possible scoring-based WAF** — only the combined probe is blocked
   - **No signs of WAF** — all probes match the baseline

## Exit codes

| Code | Meaning                                           |
|------|---------------------------------------------------|
| 0    | Finished (regardless of WAF findings)             |
| 1    | Usage error (bad arguments, missing `curl`, etc.) |
| 2    | Aborted at the authorization prompt               |

## Limitations

- Only probes the homepage at `/`. WAF rules that only apply to
  specific endpoints (e.g. `/login`, `/api/*`) won't be visible.
- Header-based detection misses WAFs that strip their own signatures.
- HTTP-code heuristics can produce false positives when an application
  happens to return 403/500 on weird query strings without any WAF.
- Does **not** attempt to bypass WAFs, fingerprint specific rulesets, or
  probe for vulnerabilities. It's a triage tool, not a scanner.

## Contributing

Issues and small, focused pull requests are welcome — especially:

- additional header signatures for other WAF/CDN vendors,
- shell portability fixes,
- doc improvements.

Please keep the project small and dependency-free.

## License

MIT — see [LICENSE](LICENSE).

## Author

Made by **Mateusz Mazurek** — <https://mateuszmazurek.pl/>
