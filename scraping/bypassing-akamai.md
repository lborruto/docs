# Bypassing Akamai Bot Manager with a Real Browser

How to read Akamai-protected search pages at a steady hourly rate: a plain Chrome that passes the challenge script, pages read with in-tab fetches, and a browser identity (system and Chrome version) that rotates when the target starts refusing it and always matches the proxy exit it leaves through.

## What Akamai Detects

Akamai Bot Manager scores every request from the first one. Four things feed the score, and all four have to hold.

### 1. Protocol fingerprint

- **JA3/JA4 TLS fingerprint** — cipher order, extensions (including post-quantum X25519MLKEM768 on recent Chrome) and ALPN, matched against known browser profiles.
- **HTTP/2 fingerprint** — `SETTINGS | WINDOW_UPDATE | PRIORITY | pseudo-header order`. Each browser version has a stable string.
- **Header order and client hints** — the User-Agent major version must equal the `Sec-CH-UA` brand versions; `Sec-Fetch-*` must fit the navigation.

### 2. The challenge script

Protected pages ship a script that inspects the browser and reports back. On a hardened tenant, any client gets **one free page**, then 403 until that script has reported a real browser:

| Client | Result on a hardened search endpoint |
|---|---|
| HTTP client with TLS impersonation (curl_cffi), desktop targets | 3 to 5 pages an hour, whatever the cookies or the IP |
| Same, mobile targets | 16 to 33 pages, then every target is refused for about an hour |
| Chrome driven by Playwright, headless Firefox | fails the challenge most of the time |
| Plain Chrome started with no automation switch | passes |

A perfect TLS impersonation does not help: the client never runs the script. A browser driven through an automation framework runs it and fails it.

### 3. The exit IP and its device

IP reputation matters, and so does the **system of the device behind the exit**. A browser that announces Windows through an exit that runs macOS is refused on its first page: on the same Windows exits, announcing Windows passed on 6 of 6 and announcing macOS on none. The exit device terminates the connection, so its system presumably shows in the network stack whatever the browser says.

### 4. Volume per identity

Requests are aggregated across keys wider than the IP: ASN, fingerprint, URL template, and **the announced browser version**. The version that carries a scraper's traffic comes to be refused on first pages, after ninety minutes to two hours under a heavy load, while other versions keep passing. Rotating the IP does nothing against that; rotating the identity does.

## The Browser

A real Chrome, started as a user would start it, inside a container:

```python
subprocess.Popen([
    '/usr/bin/google-chrome-stable',
    f'--remote-debugging-port={port}',
    f'--user-data-dir={profile}',            # fresh profile per browser
    '--no-first-run', '--no-default-browser-check',
    '--no-sandbox', '--disable-dev-shm-usage',
    '--accept-lang=fr-FR,fr,en-US,en',
    '--window-size=1400,900',
    '--blink-settings=imagesEnabled=false',
    f'--proxy-server=http://127.0.0.1:{forwarder_port}',
    'about:blank',
], env={**os.environ, 'DISPLAY': ':99'})     # Xvfb, not --headless
```

What matters:

- **No automation switch.** No `--enable-automation`, no `--headless`, no Playwright or Selenium. The browser runs headed on a virtual display (Xvfb).
- **A minimal DevTools dialogue.** Only the commands needed: set cookies, override the announced identity, navigate once, evaluate a fetch. Never `Runtime.enable`, which the challenge script can observe.
- **Google's stable Chrome**, not a distribution's Chromium, which lags several versions behind.
- **A local forwarder as the proxy.** Chrome cannot take proxy credentials on the command line, and the forwarder does three more jobs: it holds the upstream address (one sticky exit per session), it lets only the target's hosts through, and it counts the bytes that go through the paid proxy. Static files go out directly, without the proxy.

One browser peaks around 1.4 GB of memory. Run it as its own service with a small HTTP API (`POST /fetch {url, session, cookies, proxy}`) so the scraper stays a plain HTTP client.

## Reading Pages

Navigating to a protected page is what triggers the hardest scoring. The browser never navigates to one:

1. The tab opens on a page of the target that carries **no challenge** — `robots.txt` is ideal (about 44 kB).
2. Every page after that, search or detail, is a `fetch()` run inside that tab. It is same-origin, carries the browser's real TLS and HTTP/2 image, and sends the session's cookies.
3. **Just before each fetch, the bot manager's cookies are deleted** (`bm_*`, `ak_*`, `_abck`). A request that carries the cookies set by a failed or partial challenge is refused; a request with none gets the free-page treatment again. The account cookies stay.

```python
BOT_MANAGER_PREFIXES = ('bm_', 'ak_', '_abck')

FETCH_JS = '''(async () => {
  const u = %s;
  try {
    const r = await fetch(u, {credentials: "include"});
    return JSON.stringify({status: r.status, url: r.url, html: await r.text()});
  } catch (e) {
    try {
      const m = await fetch(u, {credentials: "include", redirect: "manual"});
      if (m.type === "opaqueredirect") return JSON.stringify({status: 302, url: u, html: ""});
    } catch (e2) {}
    return JSON.stringify({status: 0, url: "", html: "", error: String(e)});
  }
})()'''

def fetch(browser, url):
    for c in browser.call('Network.getCookies', urls=[ORIGIN])['cookies']:
        if c['name'].startswith(BOT_MANAGER_PREFIXES):
            browser.call('Network.deleteCookies', name=c['name'],
                         domain=c['domain'], path=c.get('path') or '/')
    return json.loads(browser.evaluate(FETCH_JS % json.dumps(url)))
```

An in-tab fetch cannot follow a redirect that leaves the origin. The second attempt with `redirect: "manual"` turns it into a 302 with no body, which on a search page is the sign-in wall, not a refused exit. Keep the two apart: one means the account cookies expired, the other means the exit or the identity is refused.

### One browser serves about 15 pages

A single Chrome serves 16 to 17 pages this way before a page is refused; a new Chrome **on the same exit** serves again at once. So the browser is replaced every 15 pages, and also when a page is refused after the session has already served (that page is tried once more in the new browser). The new browser starts from the account cookies alone, with their latest values.

```python
def read(session, url):
    if not session.started:
        session.start()
    elif session.pages >= PAGES_PER_BROWSER:        # 15
        session.renew()                             # new Chrome, same exit, same identity
    res = session.fetch(url)
    if res['status'] == 403:
        if not session.served:                      # refused on the very first page
            pair_refused(session.system, session.major)
            return {**res, 'spent': 'challenge_not_passed'}
        session.renew()
        res = session.fetch(url)
        if res['status'] == 403:
            return {**res, 'spent': 'session_spent'}
    session.pages += 1
    session.served += 1
    return res
```

A session is one exit IP, kept across a run for as long as it serves. A refused first page costs about 50 kB and 10 s; the run then asks for a new session on another exit.

## What the Browser Announces

The container runs Linux; most residential exits do not. The browser therefore announces an identity, set with `Emulation.setUserAgentOverride` **before the first request**, and every part of it has to agree:

- User-Agent string, `navigator.platform`, and the client-hint metadata (`Sec-CH-UA` brands, platform, platform version, architecture, bitness).
- The brand list, including the odd "Not A Brand" entry: its spelling, version and position are derived from the major version, as Chrome does it. A fixed brand list with a changed version number is a mismatch.
- `Accept-Language` in the target's locale. A browser sending `en-US,en` to a French site through French exits passed on 0 exits of 22.

```python
def announced_identity(system: str, major: str) -> dict:
    seed = int(major)
    chars = (' ', '(', ':', '-', '.', '/', ')', ';', '=', '?', '_')
    odd = {'brand': f'Not{chars[seed % 11]}A{chars[(seed + 1) % 11]}Brand',
           'version': ('8', '99', '24')[seed % 3]}
    order = ((0, 1, 2), (0, 2, 1), (1, 0, 2), (1, 2, 0), (2, 0, 1), (2, 1, 0))[seed % 6]
    brands = [None, None, None]
    brands[order[0]] = odd
    brands[order[1]] = {'brand': 'Chromium', 'version': major}
    brands[order[2]] = {'brand': 'Google Chrome', 'version': major}
    in_ua, platform, name, version = {
        'windows': ('Windows NT 10.0; Win64; x64', 'Win32', 'Windows', '19.0.0'),
        'linux': ('X11; Linux x86_64', 'Linux x86_64', 'Linux',
                  '.'.join(re.findall(r'\d+', os.uname().release)[:3])),
    }[system]
    return {
        'userAgent': (f'Mozilla/5.0 ({in_ua}) AppleWebKit/537.36 '
                      f'(KHTML, like Gecko) Chrome/{major}.0.0.0 Safari/537.36'),
        'platform': platform,
        'userAgentMetadata': {
            'brands': brands, 'platform': name, 'platformVersion': version,
            'architecture': 'x86', 'model': '', 'mobile': False, 'bitness': '64'},
    }
```

Two rules follow from the detection model:

- **The announced system is the system of the exit.** The proxy is asked for exits on that system (see [Proxy Strategies](proxy-strategies.md#device-targeted-exits)), by the same code that sets the announcement, so the two cannot drift apart.
- **The announced version is a current one**: the newest released, or one of the few before it. The newest comes from the vendor's own release list, fetched when the image is built; nothing is pinned in the code.

## Rotating the Identity

The identity is a pair: **(system, Chrome major version)**. The pairs form a fixed ring, walked one step each time the target refuses a new browser on its first page:

```
windows/N → windows/N-1 → … → windows/N-5 → linux/N → linux/N-1 → … → linux/N-5 → windows/N → …
```

`N` is the newest major released for Windows, read from the release list. The older ones are computed, so the ring moves forward by itself with each image build.

```python
SYSTEMS = ('windows', 'linux')
ANNOUNCED_VERSIONS = 6
_refused_pairs = 0
_pair_lock = threading.Lock()

def announced_pair() -> tuple[str, str]:
    step = _refused_pairs % (len(SYSTEMS) * ANNOUNCED_VERSIONS)
    return (SYSTEMS[step // ANNOUNCED_VERSIONS],
            str(int(newest_major()) - step % ANNOUNCED_VERSIONS))

def pair_refused(system: str, major: str) -> None:
    global _refused_pairs
    with _pair_lock:
        if (system, major) != announced_pair():
            return                       # an older session reporting a pair already left
        _refused_pairs += 1
```

How it behaves:

- **A session keeps its pair for life**, browser renewals included. Changing the identity under a session that is serving would only break it.
- **Only a first-page refusal moves the ring.** A refusal after the session has served is the browser's page budget, handled by a renewal on the same exit.
- **One refusal moves one step, once.** Several sessions refused on the same pair move the ring a single step, because a report only counts while its pair is still the announced one.
- **A refused first page is ambiguous**: the exit may be bad, or the identity may be flagged. The ring does not try to tell them apart. A wasted step costs one 50 kB page, and the pair comes round again.
- **The state lives in the browser process** and starts at the newest Windows version on restart. Nothing is stored.

In a typical hour the run opens on the current pair, is refused once or twice when that version has been flagged since the last run, and then reads all its pages on the next pair in a single session:

```
Chrome 160 on windows refused on a first page: new browsers announce Chrome 159 on windows
Chrome 159 on windows refused on a first page: new browsers announce Chrome 158 on windows
fetch session=… as=windows/158 status=200      (× 84)
```

### Choosing the systems

A system belongs in the ring when three things hold:

1. **The proxy has enough exits on it.** For one country, Windows and Android pools are large, Linux is in the hundreds, macOS and iOS in the tens. A pool of forty addresses is exhausted within one run.
2. **The exits pass when the announcement matches.** Windows exits pass on nearly every first page; Linux exits on about half, so each Linux step is more likely to be a wasted one.
3. **The pages are the ones the parser reads.** Android exits pass, but they are served the mobile pages (about 760 kB against 280 kB, different markup). A mobile system joins the ring only with a parser for those pages.

### What speeds up the flagging

Volume per identity. With a backfill running eight browsers in parallel next to the hourly sweep, a version is refused after ninety minutes to two hours, for every process that announces it. Each browser process has its own ring, so parallel workers spread over neighbouring versions by themselves once refusals start, but they still share the account and the proxy's ASN. Size parallel work with that in mind.

## When the Endpoint Requires a Login

Search endpoints sometimes sit behind a sign-in wall. A dedicated account's cookie jar passes it:

- The jar is stored centrally and handed to the browser at session start. The cookies the target refreshes are read back after each successful page and merged into the stored jar.
- **Never store or replay the bot manager's cookies** with the jar. Stored `bm_*` values are refused on the first page.
- Without a jar, nothing is fetched: there is no anonymous path to fall back to, and an anonymous attempt only burns exits.
- The account itself is not what gets throttled. A person signed in to the same account reads the same pages normally while proxy exits are being refused.

## Knowing When to Stop

Some hours the target refuses nearly every new browser whatever it announces. Spending the proxy on it is pointless, so a run has two limits:

- **20 exits refused on their first page in a row** stop the run's remaining legs.
- The same count **while the run has read no page yet** stops it as a failed probe. The next hourly run tries again.

A passing exit keeps passing, so once a session serves, the run stays on it.

## Block Detection

```python
import re

def detect_block(html):
    if 'Pardon Our Interruption' in html:
        return 'pardon'
    if 'Access Denied' in html and len(html) < 10_000:
        return 'access-denied'
    if 'Nous sommes' in html[:500]:
        return 'nous-sommes'                     # locale-specific "sorry" page
    if 'pageError' in html or 'page-error' in html:
        return 'rate_limit'                      # the site's own limiter, not the bot manager
    if len(html) < 10_000 and re.search(r'Reference #\d+\.\w+', html):
        return 'akamai-ref'
    if len(html) < 30_000 and 'splashui' in html:
        return 'splashui'
    if len(html) < 5_000 and 'sensor_data' in html:
        return 'sensor-challenge'
    if len(html) < 5_000 and 'sec-cpt-if' in html:
        return 'crypto-challenge'
    return None
```

The `len(html)` guards prevent false positives: a real results page is hundreds of kB, a block page under 15 kB. Read the outcomes differently:

| Outcome | Meaning | Reaction |
|---|---|---|
| 403 on a session's first page | exit or identity refused | move the ring one step, new session on another exit |
| 403 after pages were served | this browser's page budget | new browser on the same exit, retry once |
| 302 with no body | sign-in wall | the account jar expired: refresh it, do not rotate |
| "Sorry" page with status 200 | the site's own limiter | back off and skip the leg; rotating does not help |
| Timeout, proxy error | the exit | new exit; neither the identity nor the account is at fault |

## Pacing

- **Serial, one session per run.** One browser at a time, a fixed delay of about 2 s between pages for the single account.
- **Read less.** Sort by recency and stop a pass at the first page that shows nothing new; keep the full date-cursor sweep for one pass a day. The fewer pages an identity carries, the longer it lasts.
- **Rotate the order of work each hour**, so a run cut short does not always starve the same leg.

## Cost

About 430 kB of proxy data per page, because only the HTML goes through the proxy: images are disabled and the target's static host is fetched directly. A refused first page is about 50 kB. An hourly run of sixty to eighty pages is 11 to 20 MB.

## Staying Current

- The image build installs the newest stable Chrome and downloads the vendor's release list. Each of those steps starts by fetching the release index, so Docker's cache is invalidated exactly when a new release exists.
- Updates arrive with a deploy. An image left unbuilt for weeks announces an old Chrome and passes less and less.
- The count of versions in the ring and the list of systems are the only constants. Everything else follows the release list.

## Telemetry

Log one line per fetch with the session, the announced pair and the status, and one line per run:

- sessions opened, exits used, exit rotations
- proxy kB (from the forwarder, wire bytes)
- cookies refreshed into the jar
- whether the run stopped early, and why (`20 exit addresses refused in a row`, `probe_refused`)

The pair in the fetch line is what makes a flagged version visible: the 403s gather on one pair while the next one reads normally.

## What Does Not Work

- **Pure HTTP with TLS impersonation** on a tenant that requires the challenge: a handful of pages an hour at best.
- **Warming a cookie jar and replaying it.** The bot manager's cookies do not carry trust forward on such a tenant; they get the request refused.
- **Automation frameworks**, however stealthy the patches.
- **Announcing a system the exit does not run**, or a single version for all traffic.
- **Rotating the IP alone** against a flagged identity.
