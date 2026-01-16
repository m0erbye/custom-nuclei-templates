# custom-nuclei-templates

10 nuclei templates with different attack vectors focused on stealth and modern exploitation techniques.

## Quick Start

Run all templates:
```bash
nuclei -t custom-nuclei-templates/ -u https://target.com
```

Run with target list:
```bash
nuclei -t custom-nuclei-templates/ -l targets.txt -o results.txt
```

Run specific category:
```bash
nuclei -t custom-nuclei-templates/injection/ -u https://target.com
```

Run high/critical only:
```bash
nuclei -t custom-nuclei-templates/ -u https://target.com -severity high,critical
```

With rate limiting and proxy:
```bash
nuclei -t custom-nuclei-templates/ -u https://target.com -rl 10 -proxy http://127.0.0.1:8080
```

OOB templates require interactsh:
```bash
nuclei -t custom-nuclei-templates/detection/ -u https://target.com -interactsh
```

## Templates

### Detection (2)
- `detection/blind-ssrf-oob.yaml` - DNS-based SSRF using interactsh
- `detection/xxe-injection.yaml` - XML external entity injection

### Injection (4)
- `injection/boolean-based-sqli.yaml` - Time-based blind SQLi with WAF evasion
- `injection/nosql-injection.yaml` - MongoDB operator injection ($ne, $gt, $regex)
- `injection/ssti-detection.yaml` - Template injection (Jinja2, Twig, Freemarker, Velocity, Smarty, Handlebars, ERB)
- `injection/path-traversal-advanced.yaml` - LFI with unicode/double encoding/PHP wrappers

### Auth (2)
- `auth/jwt-vulnerabilities.yaml` - JWT alg=none, RS256→HS256 confusion, weak secrets
- `auth/session-fixation.yaml` - Session ID fixation detection

### Protocol (2)
- `protocol/http-request-smuggling.yaml` - CL.TE and TE.CL desync attacks
- `protocol/dom-based-xss.yaml` - Client-side XSS via JavaScript sinks

## Tags

```
ssrf, blind, oob, dns
xxe, xml, injection
sqli, blind, boolean, stealth
nosql, mongodb, injection
ssti, template, rce
lfi, traversal, path-traversal
jwt, authentication, token, bypass
session, fixation, cookie
http-smuggling, desync, protocol
xss, dom, javascript, client-side
```

## Differences from Existing Templates

| Template | Innovation |
|----------|-----------|
| SSRF | DNS callbacks instead of HTTP (bypasses WAFs) |
| SQLi | Time-based delays vs error messages (stealth) |
| NoSQL | Operator injection for MongoDB/modern DBs |
| SSTI | Multi-engine testing (7+ engines) |
| Path Traversal | Unicode/double encoding/PHP wrappers |
| JWT | Algorithm confusion attacks |
| HTTP Smuggling | CL.TE/TE.CL desync (rare in templates) |
| DOM XSS | Client-side sink detection vs reflected |

## Features

- Stealth payloads with WAF evasion techniques
- Time-based detection instead of error-based
- Multi-engine/multi-database support
- Advanced encoding bypasses
- Protocol-level attacks
- OOB detection via DNS/HTTP callbacks

## Validation

Validate templates:
```bash
nuclei -validate -t custom-nuclei-templates/
```

## License

MIT License with security disclaimer. Only test systems you have authorization to test.

## Author

m0erbye
