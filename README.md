# directory-discovery

A small Python HTTP path-enumeration exercise using `requests` and a wordlist file.

> **Authorized use only:** Run this script only against web applications you own or have explicit written permission to test (such as a local test server or lab target).

## What it does

- Prompts for a target host (without `http://`) and a wordlist file path.
- Sends sequential HTTP `GET` requests for `<target>/<word>` and prints URLs that return a truthy `requests.Response` object.

## Requirements & usage

```bash
pip install requests
python directorydiscovery.py
```

## Known limitations

This is an introductory exercise, not a replacement for `ffuf` or `gobuster`:

- Hardcodes `http://` and omits request timeouts and HTTPS support.
- `if response:` treats **any** HTTP status below 400 (including empty `200 OK` catch-all pages) as a discovery, so status codes and response sizes should always be inspected separately.
- Does not handle `401`/`403` responses (which are falsy in `requests` even though the path exists).
- Opens the wordlist without a `with` context manager.
