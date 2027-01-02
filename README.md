# FuriLabs FAQ

The questions and answers behind the FAQ on furilabs.com.

Found a wrong answer? Open the file, click the pencil, fix the text.
See [CONTRIBUTING.md](CONTRIBUTING.md).

| Category | |
| --- | --- |
| [General](faq/01-general.md) | 51 |
| [Network & Connectivity](faq/02-network-connectivity.md) | 33 |
| [Settings](faq/03-settings.md) | 31 |
| [FuriOS / FuriPhone](faq/04-furios-furiphone.md) | 25 |
| [Storage & Recovery](faq/05-storage-recovery.md) | 16 |
| [Android Apps](faq/06-android-apps.md) | 14 |
| [Hardware Features](faq/07-hardware-features.md) | 9 |
| [Support](faq/08-support.md) | 7 |
| [Shopping](faq/09-shopping.md) | 7 |
| [Community & Links](faq/10-community-links.md) | 4 |
| [Shipping](faq/11-shipping.md) | 3 |

## For the website

`python3 tools/build.py` writes `public/faq.json`, 100 KB, 27 KB gzipped. No
dependencies. Build it wherever the site is built and serve it; the page can
then fetch one file and search it in the browser.

```json
{"count": 199,
 "categories": ["General", "..."],
 "entries": [{"slug": "how-do-i-disable-ipv6-on-furios",
              "category": "General",
              "question": "How do I disable IPv6 on FuriOS?",
              "answer": "Go to Settings > Wi-Fi, ...",
              "keywords": ["disable ipv6", "turn off ipv6"]}]}
```

`slug` is built from the question and is unique. Rewording a question changes
it.

`public/` is not committed.
