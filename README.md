<p align="center">
  <a href="https://ludaxproxy.com/?utm_source=github&utm_medium=profile&utm_campaign=readme"><img src="https://ludaxproxy.com/logo-mark.png" width="84" alt="Ludax Proxy"></a>
</p>

<h1 align="center">Ludax Proxy</h1>

<p align="center">
  <b>Residential proxies that read as real home users, with browser TLS fingerprints built in.</b><br>
  One connection string · no SDK · no subscription · pay per GB
</p>

<p align="center">
  <a href="https://ludaxproxy.com/?utm_source=github&utm_medium=profile&utm_campaign=readme">Website</a> ·
  <a href="https://ludaxproxy.com/docs?utm_source=github&utm_medium=profile&utm_campaign=readme">Docs</a> ·
  <a href="https://ludaxproxy.com/pricing?utm_source=github&utm_medium=profile&utm_campaign=readme">Pricing</a> ·
  <a href="https://ludaxproxy.com/chrome-extension?utm_source=github&utm_medium=profile&utm_campaign=readme">Chrome extension</a> ·
  <a href="https://ludaxproxy.com/tools?utm_source=github&utm_medium=profile&utm_campaign=readme">Free tools</a> ·
  <a href="https://ludaxproxy.com/blog?utm_source=github&utm_medium=profile&utm_campaign=readme">Blog</a>
</p>

---

## Try it in one line

Every product is a plain HTTP proxy: any client that supports a proxy works.

```bash
curl -x "http://resi-USERNAME:PASSWORD-country-us@gw.ludaxproxy.com:7777" https://api.ludaxproxy.com/whoami
```

`whoami` answers with the exit IP, its country and type. Add `?full=1` to see the JA4 and HTTP/2 fingerprint the server saw.

## Products

| Product | Best for | Targeting | Browser TLS fingerprint |
| --- | --- | --- | --- |
| [Residential](https://ludaxproxy.com/products/residential-proxies?utm_source=github&utm_medium=profile&utm_campaign=readme) | Scraping, SEO tracking, price checks | 137 countries, region, city | – |
| [Residential TLS](https://ludaxproxy.com/products/residential-tls-proxies?utm_source=github&utm_medium=profile&utm_campaign=readme) | Sites that block scripts by their TLS handshake | 137 countries, region, city | ✓ 140 profiles |
| [Residential Premium](https://ludaxproxy.com/products/residential-premium-proxies?utm_source=github&utm_medium=profile&utm_campaign=readme) | The hardest targets, multi-account work | 219 countries, state, city, ASN, device | – |
| [Residential Premium TLS](https://ludaxproxy.com/products/residential-premium-tls-proxies?utm_source=github&utm_medium=profile&utm_campaign=readme) | Premium pool plus browser handshakes | 219 countries, state, city, ASN, device | ✓ 140 profiles |

All plans: rotating or sticky IPs (up to 1000 minutes), prepaid per GB, pay in crypto. HTTP on every plan; SOCKS5 on Residential and Residential Premium. [Compare plans →](https://ludaxproxy.com/pricing?utm_source=github&utm_medium=profile&utm_campaign=readme)

## LudaxProxy Switcher: free Chrome extension

<a href="https://github.com/LudaxProxy/ludax-proxy-switcher"><img src="https://raw.githubusercontent.com/LudaxProxy/ludax-proxy-switcher/main/marketing/screenshots/popup-protected-dark.png" width="260" align="right" alt="LudaxProxy Switcher popup: WebRTC OK, time zone OK, TLS 1.3, proxy OK"></a>

A free, open-source proxy switcher for Chrome with a built-in leak test. Works with **any** proxy provider.

- One-click switching and auto switch rules (HTTP, HTTPS, SOCKS, PAC)
- See what websites see: IP, country, connection type, TLS fingerprint
- **WebRTC leak protection** in one click
- **Time zone and language that match the proxy's country**
- Proxy tester, list import, SwitchyOmega / ZeroOmega backup import
- No account, no analytics, passwords stay on your computer

[![Add to Chrome from the Chrome Web Store](https://img.shields.io/badge/Chrome_Web_Store-Add_to_Chrome-7c3aed?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/ludaxproxy-switcher/enkmkgpplmgdpdolflemmnkhkpnmngpi?utm_source=github&utm_medium=profile&utm_campaign=readme) [![Chrome Web Store version](https://img.shields.io/chrome-web-store/v/enkmkgpplmgdpdolflemmnkhkpnmngpi?label=version&color=7c3aed)](https://chromewebstore.google.com/detail/ludaxproxy-switcher/enkmkgpplmgdpdolflemmnkhkpnmngpi?utm_source=github&utm_medium=profile&utm_campaign=readme)

[Add to Chrome](https://chromewebstore.google.com/detail/ludaxproxy-switcher/enkmkgpplmgdpdolflemmnkhkpnmngpi?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Product page](https://ludaxproxy.com/chrome-extension?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Source](https://github.com/LudaxProxy/ludax-proxy-switcher)

<br clear="right">

## Open source

| Repository | What it does |
| --- | --- |
| [ludax-proxy-switcher](https://github.com/LudaxProxy/ludax-proxy-switcher) | Chrome proxy switcher with WebRTC, time zone and IP leak checks. Any proxy, no account. |
| [scraper-leak-check](https://github.com/LudaxProxy/scraper-leak-check) | See your scraper the way a fingerprinting WAF sees it: IP, JA4/JA3 and header order, through any proxy. Pure stdlib. |
| [scraping-blocklist](https://github.com/LudaxProxy/scraping-blocklist) | Block ad and tracking domains in Playwright, Selenium and Puppeteer to spend less proxy traffic. |
| [ludax-proxy-examples](https://github.com/LudaxProxy/ludax-proxy-examples) | Copy-paste setup for curl, Python, Node.js, Playwright, Selenium, Puppeteer and Scrapy. |

## Guides

**Code:** [Python](https://ludaxproxy.com/docs/python?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Node.js](https://ludaxproxy.com/docs/nodejs?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Playwright](https://ludaxproxy.com/docs/playwright?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Puppeteer](https://ludaxproxy.com/docs/puppeteer?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Selenium](https://ludaxproxy.com/docs/selenium?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Scrapy](https://ludaxproxy.com/docs/scrapy?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Proxy authentication](https://ludaxproxy.com/docs/proxy-authentication?utm_source=github&utm_medium=profile&utm_campaign=readme)

**Antidetect browsers:** [AdsPower](https://ludaxproxy.com/docs/adspower?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Multilogin](https://ludaxproxy.com/docs/multilogin?utm_source=github&utm_medium=profile&utm_campaign=readme) · [GoLogin](https://ludaxproxy.com/docs/gologin?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Octo Browser](https://ludaxproxy.com/docs/octo-browser?utm_source=github&utm_medium=profile&utm_campaign=readme) · [BitBrowser](https://ludaxproxy.com/docs/bitbrowser?utm_source=github&utm_medium=profile&utm_campaign=readme) · [All in one place →](https://ludaxproxy.com/anti-detect-browsers?utm_source=github&utm_medium=profile&utm_campaign=readme)

**Use cases:** [Price monitoring](https://ludaxproxy.com/use-cases/price-monitoring?utm_source=github&utm_medium=profile&utm_campaign=readme) · [SEO monitoring](https://ludaxproxy.com/use-cases/seo-monitoring?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Ad verification](https://ludaxproxy.com/use-cases/ad-verification?utm_source=github&utm_medium=profile&utm_campaign=readme) · [Market research](https://ludaxproxy.com/use-cases/market-research?utm_source=github&utm_medium=profile&utm_campaign=readme) · [AI data pipelines](https://ludaxproxy.com/use-cases/ai-data-pipelines?utm_source=github&utm_medium=profile&utm_campaign=readme)

## Free tools

[TLS proxy check](https://ludaxproxy.com/tools/tls-proxy?utm_source=github&utm_medium=profile&utm_campaign=readme) · [IP lookup](https://ludaxproxy.com/tools/ip-lookup?utm_source=github&utm_medium=profile&utm_campaign=readme) · [IPv6 checker](https://ludaxproxy.com/tools/ipv6-checker?utm_source=github&utm_medium=profile&utm_campaign=readme) · [WebRTC leak test](https://ludaxproxy.com/tools/webrtc-leak-test?utm_source=github&utm_medium=profile&utm_campaign=readme)

No sign-up, nothing stored.

## Contact

[Telegram](https://t.me/LudaxProxy) · [X](https://x.com/LudaxProxy) · [Reddit](https://www.reddit.com/user/LudaxProxy/) · [LinkedIn](https://www.linkedin.com/company/ludaxproxy) · [DEV](https://dev.to/ludaxproxy) · [Medium](https://medium.com/@ludaxproxy) · [Support](https://ludaxproxy.com/support?utm_source=github&utm_medium=profile&utm_campaign=readme)
