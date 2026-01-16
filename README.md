# Custom Nuclei Templates Collection

> **⚠️ Disclaimer**: These templates are provided for educational purposes and authorized security testing only. Always obtain proper authorization before testing any systems you do not own.

## Overview

This repository contains 10 custom-built Nuclei templates designed for penetration testing with **different attack vectors** than commonly available templates. Each template focuses on effectiveness, stealth, and modern vulnerability detection techniques.

## 🎯 Templates Overview

### Detection & Information Gathering

#### 1. **Blind SSRF via DNS Out-of-Band** (`detection/blind-ssrf-oob.yaml`)
- **Severity**: High
- **Technique**: DNS-based exfiltration instead of HTTP callbacks
- **Difference**: Stealthier detection using DNS queries, harder to detect by WAFs
- **Targets**: URL parameters, API endpoints, webhooks
- **Payloads**: Interactsh DNS callbacks, subdomain exfiltration

#### 2. **XXE Injection** (`detection/xxe-injection.yaml`)
- **Severity**: Critical
- **Technique**: XML External Entity injection for file disclosure and OOB
- **Targets**: XML parsers, SOAP services, file upload endpoints
- **Features**: Tests both local file inclusion and out-of-band exfiltration
- **Payloads**: Classic XXE, PHP filters, external DTD

### Injection Attacks

#### 3. **Boolean-Based Blind SQLi** (`injection/boolean-based-sqli.yaml`)
- **Severity**: High
- **Technique**: Conditional logic testing rather than error messages
- **Difference**: Detects SQLi via response length/timing differences
- **Targets**: GET parameters, login forms
- **Detection**: Compares true/false condition responses

#### 4. **NoSQL Injection** (`injection/nosql-injection.yaml`)
- **Severity**: High
- **Technique**: MongoDB operator injection
- **Targets**: JSON API endpoints, authentication systems
- **Payloads**: `$ne`, `$gt`, `$regex`, `$where` operators
- **Features**: Authentication bypass and data exfiltration

#### 5. **SSTI Detection** (`injection/ssti-detection.yaml`)
- **Severity**: Critical
- **Technique**: Server-Side Template Injection across multiple engines
- **Engines**: Jinja2, Twig, Freemarker, Velocity, Smarty, Handlebars, ERB
- **Detection**: Math operations, config leaks, RCE indicators
- **Payloads**: Template-specific exploitation strings

#### 6. **Advanced Path Traversal** (`injection/path-traversal-advanced.yaml`)
- **Severity**: High
- **Technique**: File inclusion with encoding bypasses
- **Features**: Unicode encoding, double encoding, null bytes, PHP wrappers
- **Targets**: File parameters, include functions, download endpoints
- **Bypasses**: URL encoding, UTF-8, path normalization tricks

### Authentication & Session Attacks

#### 7. **JWT Vulnerabilities** (`auth/jwt-vulnerabilities.yaml`)
- **Severity**: High
- **Technique**: JWT implementation flaws
- **Tests**: `alg=none`, RS256→HS256 confusion, weak secrets, kid injection
- **Detection**: Token manipulation acceptance, privilege escalation
- **Targets**: API authentication, OAuth implementations

#### 8. **Session Fixation** (`auth/session-fixation.yaml`)
- **Severity**: Medium
- **Technique**: Pre-set session ID acceptance
- **Tests**: Cookie injection, session adoption, URL-based session IDs
- **Detection**: Session persistence after authentication
- **Targets**: Login systems, authentication flows

### Protocol & Client-Side Attacks

#### 9. **HTTP Request Smuggling** (`protocol/http-request-smuggling.yaml`)
- **Severity**: Critical
- **Technique**: HTTP desynchronization attacks (CL.TE, TE.CL)
- **Features**: Conflicting Content-Length/Transfer-Encoding headers
- **Detection**: Response queue poisoning, time delays, access control bypass
- **Targets**: Reverse proxies, load balancers, CDNs

#### 10. **DOM-Based XSS** (`protocol/dom-based-xss.yaml`)
- **Severity**: High
- **Technique**: Client-side JavaScript sink exploitation
- **Sinks**: `document.write`, `innerHTML`, `eval`, `location`, jQuery
- **Detection**: Hash/fragment injection, URL parameter reflection
- **Frameworks**: Also tests Angular, React, Vue.js sinks

## 📁 Repository Structure

```
custom-nuclei-templates/
├── README.md
├── detection/
│   ├── blind-ssrf-oob.yaml
│   └── xxe-injection.yaml
├── injection/
│   ├── boolean-based-sqli.yaml
│   ├── nosql-injection.yaml
│   ├── ssti-detection.yaml
│   └── path-traversal-advanced.yaml
├── auth/
│   ├── jwt-vulnerabilities.yaml
│   └── session-fixation.yaml
└── protocol/
    ├── http-request-smuggling.yaml
    └── dom-based-xss.yaml
```

## 🚀 Usage

### Prerequisites

Install Nuclei:
```bash
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
```

### Running Templates

**Run all templates:**
```bash
nuclei -t custom-nuclei-templates/ -u https://example.com
```

**Run specific category:**
```bash
nuclei -t custom-nuclei-templates/injection/ -u https://example.com
```

**Run single template:**
```bash
nuclei -t custom-nuclei-templates/detection/blind-ssrf-oob.yaml -u https://example.com
```

**Run with list of targets:**
```bash
nuclei -t custom-nuclei-templates/ -l targets.txt -o results.txt
```

**Validate templates:**
```bash
nuclei -validate -t custom-nuclei-templates/
```

### Advanced Usage

**With rate limiting:**
```bash
nuclei -t custom-nuclei-templates/ -u https://example.com -rl 10
```

**With proxy:**
```bash
nuclei -t custom-nuclei-templates/ -u https://example.com -proxy http://127.0.0.1:8080
```

**Only run high/critical severity:**
```bash
nuclei -t custom-nuclei-templates/ -u https://example.com -severity high,critical
```

**With Interactsh for OOB templates:**
```bash
nuclei -t custom-nuclei-templates/detection/ -u https://example.com -interactsh
```

## ⚡ Key Differences from Existing Templates

| Template | Innovation | Why Different |
|----------|-----------|---------------|
| Blind SSRF | DNS-based OOB | Harder to detect than HTTP, bypasses many WAFs |
| XXE Injection | Multiple vectors | Comprehensive XML attack surface coverage |
| Boolean SQLi | Response comparison | Stealthier than error-based, works when errors disabled |
| NoSQL Injection | Operator abuse | Targets modern NoSQL databases vs traditional SQL |
| SSTI | Multi-engine | Tests 7+ template engines in one template |
| Path Traversal | Encoding bypasses | Advanced techniques including unicode, PHP wrappers |
| JWT | Algorithm confusion | Tests implementation flaws not just weak secrets |
| Session Fixation | Cookie adoption | Focuses on session lifecycle vulnerabilities |
| HTTP Smuggling | Desync attacks | Protocol-level exploitation, very rare in templates |
| DOM XSS | Client-side focus | JavaScript sink detection vs reflected XSS |

## 🔒 Responsible Disclosure

- ✅ Only test systems you have **explicit permission** to test
- ✅ Report findings responsibly to affected parties
- ✅ Follow coordinated disclosure timelines
- ❌ Never use these templates maliciously
- ❌ Never test production systems without authorization
- ❌ Never use findings for extortion or harm

## 📚 References

- [OWASP Top 10](https://owasp.org/Top10/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [HackTricks](https://book.hacktricks.xyz/)
- [Nuclei Documentation](https://docs.nuclei.sh/)

## 🤝 Contributing

Contributions are welcome! Please:
1. Ensure templates are tested and validated
2. Follow existing template structure
3. Include clear descriptions and references
4. Avoid duplicating existing public templates

## 📄 License

MIT License - See LICENSE file for details

## ⚠️ Legal Notice

The authors of this repository are not responsible for misuse or damage caused by these templates. By using these templates, you agree to:
- Only perform authorized security testing
- Comply with all applicable laws and regulations
- Accept full responsibility for your actions
- Not hold the authors liable for any consequences

## 🔗 Related Projects

- [nuclei-templates](https://github.com/projectdiscovery/nuclei-templates) - Official ProjectDiscovery templates
- [Interactsh](https://github.com/projectdiscovery/interactsh) - OOB interaction server
- [Nuclei](https://github.com/projectdiscovery/nuclei) - Fast vulnerability scanner

---

**Made with ❤️ for the security community**

*Last updated: January 2026*
