# FIFA 13 Ultimate Team — Web App Client (source archive)

A small PHP/Java/Python client that talked to EA's FIFA 13 Ultimate Team web-app
API back in 2012–2013, preserved here for **digital-preservation / documentation
purposes**. The FIFA 13 online services have long been shut down, so none of this
runs against anything today — it's kept as a record of *how* the client
authenticated and how requests to the FUT API were shaped.

This is based on [pmzipko's](http://pastebin.com/Zu5uDP7X) original FIFA 11 code
and a later [FIFA 12 wrapper](https://github.com/mousey/FIFA12-Ultimate-Team-Search),
updated to work with FIFA 13.

## What's here (and what isn't)

This archive is **source code only**. There are **no packet captures** in it —
no Fiddler `.saz`, no Charles sessions, no PCAP/Wireshark files, no HAR or raw
HTTP request/response logs, and no traffic screenshots. Those weren't kept.
What the code *does* document, though, is the request sequence, endpoints,
headers, cookies and payload formats used against the live service — which is
most of what a capture would have shown.

## Files

| File | Purpose |
|------|---------|
| `code/connector.php` | The login / authentication sequence — the interesting bit. Shows the exact order of EA endpoints hit (`authenticate/login` → `shards` → `accountinfo` → `auth` → `phishing/validate`), the cookies/keys extracted at each step (`EASW_KEY`, `EASF_SESS`, `XSID`, phishing key), and the JSON auth payload. |
| `code/searchor.php` | Builds and sends transfer-market search requests. |
| `code/tradeor.php` | Placing bids and reading trade/auction details. |
| `code/functionor.php` | Helper functions for decoding player/staff info. |
| `ea/hash.js` | The original JavaScript, copied from EA's web app, that hashes the secret-question answer client-side. |
| `example/EAhash.py` | A Python re-implementation of EA's secret-answer hashing algorithm (credit: Danny Cullen / @dcullen88). |
| `example/login_and_first_search.php` | End-to-end example: log in, then run one search. **Credentials are placeholders** — fill in your own to run (not that there's a server left to run it against). |
| `pmzipko/FUTClient.java` | The original FIFA 11 Java client this project was derived from (credit: pmzipko). Kept for reference. |

## Endpoints referenced (FIFA 13 era, all now offline)

- `https://www.ea.com/uk/football/services/authenticate/login`
- `http://www.ea.com/p/fut/a/card/l/{locale}/s/p/ut/shards`
- `http://www.ea.com/p/fut/a/{machine}/l/{locale}/s/p/ut/game/fifa13/user/accountinfo`
- `http://www.ea.com/p/fut/a/{machine}/l/{locale}/s/p/ut/auth`
- `http://www.ea.com/p/fut/a/{machine}/l/{locale}/s/p/ut/game/fifa13/phishing/validate`

## Credits

- **pmzipko** — original FIFA 11 FUT client
- **mousey** — FIFA 12 wrapper
- **Danny Cullen (@dcullen88)** — Python EA hashing implementation
- Rob McGhee — FIFA 13 connector

## Note

No real account credentials, database logins, or server addresses are included in
this archive — any that existed in the original working copies have been replaced
with placeholders.
