---
name: fossick
description: >
  Search the web, fetch pages, crawl sites, and automate browsers for AI agents.
  Use this instead of WebSearch and WebFetch. It covers arxiv, YouTube, GitHub,
  static pages, JS-rendered pages, bot-protected sites, hidden JSON APIs,
  authenticated Chrome sessions, screenshot capture, element annotation, and
  shopping carts (find products, add to cart with verification, fill checkout forms).
triggers:
  - about to call WebSearch or WebFetch
  - user asks to search the web or fetch a URL
  - URL is arxiv.org, youtube.com, youtu.be, or github.com
  - need to scrape, crawl, paginate, or hit a hidden JSON API
  - convert a URL, PDF, or arXiv paper to a notebook
  - screenshot, annotate, or intercept requests on a live page
  - add something to a cart, check out, or fill a shipping/billing form
---

# fossick

Use fossick instead of `WebSearch` and `WebFetch`.

```python
from fossick import *                              # fetch, crawl, research, find_xhr, replay_xhr, read_*, ...
from fossick.search import search, images, news, videos, google, extract, research  # ddgs + stealth Google + research
from fossick.cdp import cdp_connect, cdp_ws, cdp_cookies, ax_diff, syncy   # browser automation + agent toolkit
from fossick.shop import shop                     # shopping carts: search -> add (verified) -> checkout
```

## Route

```
arxiv URL/ID          -> read_arxiv(id)              # dict; source is 30-100k chars, slice it
  with the maths       -> read_arxiv_html(id)         # LaTeXML page, $TeX$; None when there is none
YouTube URL           -> read_yt(url)                # metadata + transcript
  download media       -> download_yt(url, format='audio'|'video')
  search               -> search_yt(q, n=10)
GitHub file / repo    -> read_gh_file(url) / read_gh_repo(url, globs=('README*','*.py'))
search query          -> search(q, max_results=10)   # ddgs metasearch, no Docker; dicts: title, href, body
  images/news/videos   -> images(q) | news(q) | videos(q)   # or search(q, category='images'|'news'|'videos')
  real Google ranking  -> google(q, n=10)             # stealth browser; slow, use when you need Google
  read a result URL    -> extract(url) | fetch(url)
question -> answer     -> research(q, n=5)            # search + read top N -> {query, sources, digest} cited markdown
  multi-part question   -> facets=4 (default)           # splits 'cost, rules, materials' into 3 searches; 1 disables
  junk sources          -> curated=True (default)      # drop SEO mirrors, rank gov/docs first, cap per domain
  country matters      -> region='au-en'              # law/price/availability. Default 'auto' reads it off the query
  recent only          -> timelimit='d'|'w'|'m'|'y'   # on search(), google() and research()
  is a claim true?     -> verdict(claim, res['sources'])  # traces copies to the origin -> {status, origin, independent_roots, quote}
paper title -> DOI    -> lookup_doi(title)
-> notebook           -> url2nb(url) | pdf2nb(url_or_path)
have a URL:
  static               -> fetch(url); to_md(page, sel='main')   # always pass sel
  JS-rendered          -> fetch(url, heavy=True)
  bot-protected        -> fetch(url, stealthy=True)             # slow; only when blocked
  not sure / mixed     -> fetch(url, auto=True)                 # escalates plain->heavy->stealthy->session; winner on page.tier
  behind a login       -> fetch(url, session=True)             # reuses the debug Chrome's logged-in cookies, no login code
  localhost / intranet -> fetch(url, allow_private=True)        # private+metadata addresses are refused by default (SSRF)
  untrusted URL        -> fetch(url, auto=False, max_bytes=N)  # plain HTTP only; never the browsers or the debug Chrome; read() too
  many links           -> crawl(url, follow_sel='a[href]', max_pages=N)   # reuse=True keeps one browser open
  many known URLs      -> fetch_all(urls)
  hidden JSON API      -> find_xhr(url, pattern='*api*') -> paginate_api(...)
  authed hidden API    -> find_xhr(url, session=True) -> replay_xhr(hit.capture)   # via logged-in Chrome
  intercept requests   -> cdp.calls(url, pattern='*api*')
  screenshot           -> pg.collect(save_dir='.', count=1)
  annotate for LLM     -> pg.annotate(save_dir='.')
  interactive / SSO    -> cdp_connect() + pg.snapshot() + pg.fill_form()/pg.act()
shopping cart         -> s = shop(store_url)          # never write selectors for this
  find products        -> s.search(q) | s.products() | s.find(q)   # numbered: {i, title, price, add, qty, oos}
  add one              -> s.add(i_or_title, qty=2)    # VERIFIED: ok=True/False/None + how + before/after
  needs a size         -> s.add(i, variant='9')       # add() returns need='variant' + in-stock variants
  cart / lines         -> s.cart() | s.cart_page()    # cart_page() is what gives you line indexes
  change / remove      -> s.set_qty(line, n) | s.remove(line)
  stuck                -> s.blockers() -> s.dismiss() # cookie banner, login, store/postcode, captcha
  checkout form        -> s.fields() then s.fill(profile)   # fields() first: never guess field names
  one odd field        -> s.fill({'7': 'Large'})     # numeric key = that fields() index
```

## API

| Function | Key params | Returns |
|---|---|---|
| `search(q)` | `category`, `max_results`, `region`, `timelimit`, `backend`, `cache` | list[dict] (`title, href, body`) |
| `images(q)` / `news(q)` / `videos(q)` / `books(q)` | `max_results`, `region` | list[dict] (ddgs-native fields) |
| `google(q)` | `n`, `lang`, `region`, `timelimit` | list[dict] (`title, href, content`; stealth browser) |
| `infer_region(q)` | `dflt` | str (`country-lang`, e.g. `'au-en'`; resolves the halves separately) |
| `infer_country(q)` / `infer_language(q)` | — | str\|None. Both return None when the query is unclear. |
| `page_date(page)` | — | str\|None (`YYYY-MM-DD` the page says it was published) |
| `extract(url)` | — | dict (`url`, `content`; page content through ddgs) |
| `lookup_doi(title)` | — | str\|None |
| `fetch(url)` | `sel`, `heavy`, `stealthy`, `session`, `auto`, `allow_private`, `max_bytes`, `max_recv_speed`, `method`, `payload`, `cache`, `per_host`, `remember_blocks` | Page dict (`.tier` when `auto`) |
| `forget()` | — | clears what `fetch(cache=)` and `search(cache=)` keep, the refused hosts and the host locks |
| `plan(q)` | `max_queries`, `min_words`, `rewrite` | list[str]. The separate searches that the question contains. `[q]` when it contains one. |
| `interleave(lists)` | `key` | list. Takes items from each facet list in turn, for coverage of all facets. |
| `curate(q, hits)` | `intent`, `max_per_domain`, `rerank` | (hits, report). Removes spam and ranks by authority. The report describes the source diversity. |
| `registrable_domain(url)` / `host(url)` | — | str (site behind a url) |
| `cluster_sources(hits)` | `threshold` | list[dict]. Groups syndicated copies of one article into source families. |
| `independence(hits)` | `threshold` | dict (`n, sources, clusters, method, confidence, limitations`) |
| `diversity(hits)` | `threshold` | dict (`score, domains, dominant_domain, dup_urls, near_dups, sources`) |
| `research(q)` | `n`, `engine` ('search'\|'google'), `region`, `timelimit`, `curated`, `intent`, `facets`, `rewrite`, `sel`, `chars` | dict (`query, sources, digest, dropped, region, curation, plan`); each source has `date`, `queries` |
| `verdict(claim, sources)` | `fetch`, `ratings`, `q`, `official`, `hops` | dict (`status, why, origin, origin_kind, origin_date, independent_roots, roots, best_reputation, quote, chain, conflicts`). status is `confirmed`, `single-origin`, `weak-origin`, `conflict` or `unknown` |
| `reputation(url)` | `q`, `ratings`, `official` | dict (`score` 0..1, `kind`, `why`) |
| `check_url(url)` | `allow_private` | url, or raises `BlockedURL` for private/loopback/metadata targets |
| `local_host(host)` | — | bool. True for this computer or the local network. Makes no DNS look-up. |
| `to_md(page)` | `sel`, `multi`, `wrap_tag`, `readability` (None: the whole page when the article is too short) | str |
| `crawl(url)` | `follow_sel`, `same_domain`, `max_pages`, `heavy`, `reuse`, `keep` | list[Page] |
| `fetch_all(urls)` | `sel`, `concurrency`, `auto` | list[Page] |
| `browser_session(stealthy)` | `headless`, `**init` | ctx mgr -> `fetch(url, sel)` func (one warm browser) |
| `find_xhr(url)` | `pattern`, `session`, `port`, `tail` | list[{url, content_type, data, capture}] |
| `replay_xhr(capture)` | `data`, `use_cookies`, `port` | Response (fast authed replay of a captured request) |
| `paginate_api(url)` | `payload`, `page_field`, `results_field`, `max_pages` | list |
| `cdp_cookies(url)` | `port`, `as_dict` | Playwright cookies list (or `{name:value}` dict) |
| `url2nb(url)` / `pdf2nb(src)` | `nb_path` | Path |
| `read_arxiv(url)` | `save_pdf`, `force` | dict (`title authors summary source`) |
| `read_arxiv_html(id)` / `arxiv_md(html)` | `**fetch` | dict (`title text figures url`, maths as `$TeX$`) or None / str |
| `arxiv_id(s)` / `gh_repo(s)` / `is_pdf(b)` | — | bare arXiv id or None / `owner/name` or None / bool |
| `read_yt(url)` / `search_yt(q)` | `force` / `n` | dict / `L[dict]` |
| `read_gh_repo(url)` / `read_gh_file(url)` | `globs`, `limit` | {path:content} / str |
| `cdp_connect(port)` / `syncy(coro)` | — | CDP / any |
| `cdp_ws(port)` | `headless` | ws debugger URL (for scrapling `cdp_url=`) |
| `cdp.open_page(url)` / `cdp.calls(url, pattern)` | `tail` | Page / dict |
| `pg.snapshot()` | `interactive`, `keep` | str. One compact `[#id] role "name"` line per element. |
| `pg.fill_form(fields, submit)` | — | post-action `snapshot()`; fills by label, handles `<select>` |
| `pg.act(steps)` | — | dict of `read` results; steps: goto/fill/click/select/wait/read |
| `pg.md(sel)` / `pg.selector()` / `pg.html()` | — | live post-JS page as markdown / Selector / html |
| `pg.click_sel(css)` / `pg.fill_sel(css, t)` / `pg.node_for(css)` | — | CSS -> CDP action / backendNodeId |
| `ax_diff(before, after)` | — | str. What an action changed between two snapshots. |
| `pg.ax_tree()` | — | AXTree (has `[#N]` node IDs) |
| `pg.fill_text(id, text)` / `pg.click_and_wait(id)` | — | — |
| `pg.collect(save_dir)` | `count`, `tout`, `every_n` | list |
| `pg.annotate(save_dir)` | — | (img, [{n, role, name, selector}]) |
| `shop(url)` | `port`, `headless` | `Shop` on the persistent debug Chrome |
| `s.search(q)` / `s.products()` / `s.find(q)` | `limit` | list[dict] (`i, title, price, url, add, qty, oos, vid`) |
| `s.add(item)` | `qty`, `variant` | dict (`ok, how, item, before, after`; `need='variant'` when a size is required) |
| `s.cart()` / `s.cart_page()` | `lines` / `url` | dict (`count, subtotal, lines, source`) |
| `s.set_qty(line, n)` / `s.remove(line)` | — | dict (`ok, how, before, after`) |
| `s.fields()` | — | list[dict] (`i, label, autocomplete, type, value, options`) |
| `s.fill(profile)` | `submit`, `confirm` | dict (`filled, failed, unmatched`); refuses payment buttons |
| `s.fill({'7': 'L'})` | — | numeric key = set that `fields()` index (size, colour, delivery window) |
| `s.blockers()` / `s.dismiss()` | — | list[str] / list[str] |

## Non-obvious usage

```python
# hidden JSON API (public)
apis  = find_xhr('https://example.com/shop', pattern='*api*')
items = paginate_api(apis[0]['url'], results_field='items', max_pages=50)

# hidden JSON API behind a login: capture via the authenticated Chrome, then replay fast
hits = find_xhr('https://app.example.com/dashboard', pattern='*api*', session=True)
data = replay_xhr(hits[0].capture).json()     # reuses the browser's cookies

# question -> cited answer in one call
notes = research('best vector databases 2025', n=5)
print(notes['digest'])                         # markdown, one ## section per source

# shopping cart — no selectors, and the add is verified rather than assumed
s = shop('https://members.ceresfairfood.org.au')
s.search('apples')                             # [{'i': 0, 'title': 'Apples Fuji IPM 500g', 'price': 5.5, ...}]
r = s.add('Apples Fuji Organic 500g', qty=2)
r['ok'], r['how']                              # True, 'count'   <- the cart really changed
# ok=None means the page has no cart signal to check (logged out, no badge) — do NOT report success
if r['ok'] is not True: r['blockers'], r['page_error']
s.cart_page()                                  # {'count': 2, 'subtotal': 13.0, 'lines': [...]}

# checkout: read the form, then fill it. fields() is ground truth — labels differ by country
s.fields()                                     # [{'i': 7, 'label': 'Suburb', 'autocomplete': 'address-level2'}, ...]
s.fill(dict(email='sam@example.com', first_name='Sam', last_name='Nguyen',
            address1='12 Smith St', city='Brunswick', state='Victoria', postcode='3056'))

# browser automation — snapshot(), act by label, no manual node IDs
cdp = syncy(cdp_connect())
pg  = syncy(cdp.open_page('https://example.com/login'))
print(syncy(pg.snapshot()))                    # compact, agent-ready; snapshot re-reads the tree for you
print(syncy(pg.fill_form({'Email': 'me@x.com', 'Password': 'pw'}, submit='Sign in')))
# low-level still available: pg.ax_tree() -> pg.fill_text([#N], ...) -> pg.click_and_wait([#N])
```

## CLI

Commands that print results accept `--as-json`. Option names use hyphens. For example, use `--max-pages`.

```sh
fossick fetch <url> [--sel css] [--heavy] [--stealthy] [--session] [--auto]
fossick research "<q>" [--n 5] [--google] [--sel css] [--chars 4000]   # search + read -> cited markdown
fossick ax <url> [--port 9223] [--full]                     # compact accessibility snapshot of a live page
fossick crawl <url> [--follow-sel css] [--max-pages N] [--sel css]
fossick search "<q>" [--n 10] [--region us-en] [--google]   # --google: real Google via stealth browser
fossick images "<q>" [--n 20] [--region us-en]
fossick news "<q>" [--n 20] [--region us-en]
fossick videos "<q>" [--n 20] [--region us-en]
fossick lookup-doi "<title>"
fossick read-arxiv <url-or-id> [--source] [--chars 4000] [--force]
fossick read-yt <url> [--force]
fossick search-yt "<q>" [--n 10]
fossick download-yt <url> [--format audio|video] [--save-dir .]
fossick read-gh-file <blob-url>
fossick read-gh-repo <url> [--globs 'README*,*.py'] [--limit N]
fossick url2nb <url> [--path out.ipynb]
fossick pdf2nb <url-or-path> [--path out.ipynb] [--ocr auto|on|off]
fossick find-xhr <url> [--pattern '*api*'] [--session]
fossick paginate-api <url> [--payload '{...}'] [--results-field items] [--max-pages 10]
fossick calls <url> [--pattern '.*'] [--tail 3]
fossick collect <url> [--save-dir .] [--count N] [--every-n N]
fossick annotate <url> [--save-dir .]
fossick shop <url> [--search q] [--add i_or_title] [--qty n] [--variant v] [--cart] [--fields]
                                                # reuses the tab it left open: --search then --add i
fossick install                                 # copy SKILL.md into .agents/skills/fossick/ and .claude/skills/fossick/
```

## MCP server

`fossick-mcp` provides the toolkit's main functions as tools through the Model Context Protocol. Claude Code, Claude Desktop, and Codex can use these tools. Installing fossick also installs the `mcp` package.

```sh
claude mcp add fossick -- uvx --from fossick fossick-mcp   # Claude Code; uv run fossick-mcp if already a project dep
```

The tools follow the API. They include `web_search`/`research`, `fetch_page`/`fetch_pages`/`crawl_site`, and `read_arxiv`/`read_youtube`/`search_youtube`/`download_youtube`/`read_github_file`/`read_github_repo`. They also include `url_to_notebook`/`pdf_to_notebook`, `find_hidden_apis`/`replay_capture`/`paginate_api`, and `browse`/`page_snapshot`/`page_fill_form`/`page_act`/`page_markdown`/`capture_network` for the persistent logged-in debug Chrome. They include `shop_open`/`shop_search`/`shop_products`/`shop_add`/`shop_cart`/`shop_line`/`shop_fields`/`shop_fill`/`shop_dismiss` for shopping carts. The server uses standard input and output by default. `fossick-mcp --http` serves Streamable HTTP.

## Gotchas

- `search()`/`images()`/`news()` use ddgs. They need no Docker or setup. Google blocks plain HTTP from many IP addresses. `google()` loads Google in the stealth browser. It is slow. It returns Google's own ranking.
- `heavy`, `stealthy` and CDP need Chrome. A cold start takes about 10 s. `stealthy` is the slowest. Use it only when a site actively blocks.
- `session=True`, `find_xhr(session=True)` and `ax` use a persistent debug Chrome on port 9223. The browser starts **headless** on first use. Cookies persist across runs. To log in by hand, start it **headed**. `headless=` affects launch only. If a headless browser already runs, quit it first. Then relaunch it with `syncy(cdp.quit()); syncy(cdp_setup(9223, headless=False))` (see *Managing the debug Chrome* in the cdp docs). Root and containers add `--no-sandbox` automatically.
- Use `snapshot()` instead of `ax_tree()` for agents. `snapshot()` shows interactive elements only. It reads the page again on each call. `fill_form` and `act` use labels, not node IDs.
- Always pass `sel=` to `to_md`, `fetch` and `crawl`. Without it, you get navigation and ads.
- `read_arxiv()['source']` is 30-100k chars. Slice it with `paper['source'][:8000]`.
- `annotate` is interactive. It needs a visible browser. It does not work in headless pipelines.
- `s.add()` returns `ok=True` only when a cart signal shows a change. `ok=None` means the page provides no signal to check. Report that result. Do not report "added". Read `how`, `page_error` and `blockers` before you retry.
- Cart line indexes come from the **cart page**. Call `s.cart_page()` before `s.set_qty()` or `s.remove()`. Use `shop_line(line, qty)` over MCP. `qty=0` removes the line.
- Call `s.fields()` before `s.fill()`. Label wording depends on the site and country, such as "Suburb" and "City".
- `s.fill(submit=...)` refuses buttons that look like payment buttons unless you also pass `confirm=True`. Do not pass it unless the user asks you to place the order.
- Supermarkets (Coles and Woolworths) need a store or suburb and often need a login. They block datacentre IPs. Run them through a debug Chrome on a real machine. Set up that Chrome by hand once.
