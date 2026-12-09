# Release notes

<!-- do not remove -->

## 0.1.32

- `search` drops Bing ad links (`bing.com/aclick`). ddgs's Yahoo engine checks for these ads before it unwraps Yahoo's `/RU=` redirect. Before, an unwrapped ad reached callers as a result.

## 0.1.31

- `search` returns the real address of each Brave result. Brave Search writes its result links as `/go/v1/<token>`. fossick reads the address from the check page at `https://search.brave.com/go/v1/<token>`. Before, these relative links reached callers unchanged, and no reader could open them.
- `search` drops a result whose link stays relative: a cloaked link whose check page fails, or any other relative link.

## 0.1.30

- fossick needs scrapling 0.5.1 or later. scrapling 0.5 removed `DynamicFetcher` and `AsyncDynamicSession`, so `fetch(heavy=True)`, `fetch(stealthy=True)`, `fetch(auto=True)` escalation, `browser_session`, `crawl(heavy=True)` and `google()` all failed with `BrowserUnavailable` or `ImportError`.
- `fetch(heavy=True)` and `fetch(stealthy=True)` use scrapling's stealth browser, `StealthyFetcher`. It renders JavaScript and gets past bot walls. `browser_session` and `crawl(heavy=True)` keep one stealth browser open. Their `stealthy` argument changes nothing now.
- `fetch(session=True)` connects to the logged-in Chrome through scrapling's `AsyncRemoteSession`. It opens a new browser context with the Chrome's cookies for the site, and closes the context after the fetch.
- A browser fetch drops `verify`, which is a plain-HTTP option. The browser checks TLS itself.

## 0.1.29

- `search` says why each engine gave no results. When all engines fail, the warning names each engine and its reason, for example `brave: http 429; duckduckgo: bot wall / challenge page`. Before, the warning said only "every backend returned nothing".
- A fused `search` result is still a list. It has a new `.outcomes` attribute: one record for each query, engine and page, with `outcome` (`ok`, `no results`, `http NNN`, `bot wall / challenge page`, `unavailable engine`, or the exception) and the outcome of each retry in `attempts`.
- `research` returns a new `search` key with these records. A caller can tell a blocked search from a topic with no sources. Each source has new `engine` and `engines` keys. The other keys do not change.
- The default engines are the engines that the installed ddgs has, in fossick's order. Before, fossick queried `google` also when ddgs had no `google` engine, and got nothing with no message.
- When all default engines give no results, `search` asks Wikipedia and marks those hits with `engine='wikipedia'`. A search with an explicit `backend` does not use this fallback. Grokipedia is not an automatic fallback, because its articles are generated.

## 0.1.28
doc rewrite and hardening release

## 0.1.27

- `replay_xhr` sends through the checked plain HTTP path. It refuses a private or local address, pins the checked address and checks each redirect. New `allow_private` turns the check off.
- `browser_session` checks each URL with `check_url` before the browser loads it. So `crawl(heavy=True)` and `crawl(stealthy=True)` refuse a link to a private address. New `allow_private` turns the check off.
- `CDP.open_page`, `CDP.calls`, the `goto` step of `Page.act` and the shop pages check each URL with `check_url`. They refuse `file://` and private addresses. `FOSSICK_ALLOW_PRIVATE=1` turns the check off.
- The plain HTTP path follows at most `MAX_REDIRECTS` (10) redirects. Before, it followed 30.
- The MCP server does not show the tools that use the logged-in Chrome. Set `FOSSICK_MCP_SESSION=1` to show them. Without it, `fetch_page(session=True)`, `fetch_page(auto=True)` and `find_hidden_apis(session=True)` raise `PermissionError`, and `replay_capture` sends no cookies.
- MCP `shop_fill(confirm=True)` raises `PermissionError` unless `FOSSICK_MCP_PAY=1` is set.
- MCP tools read local files and write files only in `FOSSICK_MCP_ROOT`, which is the working folder by default. A path outside it raises `PermissionError`. `read_github_repo` skips a file that a symlink takes outside the folder.
- MCP `url_to_notebook` takes only an http or https URL. Use `pdf_to_notebook` for a local PDF.
- MCP `fetch_page`, `fetch_pages`, plain `crawl_site`, `read_github_file`, `replay_capture`, `paginate_api`, `url_to_notebook` and `pdf_to_notebook` stop at `MAX_BYTES` (20 MB) per response.
- The browser checks look at the URL that fossick gives Chrome. They do not stop a redirect or a request that the page makes after it loads.
- `fossick-mcp --http` binds only to a loopback address. It needs `Authorization: Bearer <token>` on each request. The token comes from `FOSSICK_MCP_TOKEN`, or the server makes one and prints it to stderr. DNS rebinding protection is on. fossick needs `mcp>=1.10.0`.
- The docs, docstrings, comments, README and `SKILL.md` use ASD-STE100 Simplified Technical English. This includes the MCP tool descriptions that an agent reads. No behaviour changes.

## 0.1.26

- `html2md` and `to_md` use markdownify (MIT), not html2text (GPL-3.0). The options do not change. Tables are GFM pipe tables, and a table with a caption and no `<thead>` keeps its header row. A code block is a fenced block with the language that its class names (`language-yaml`, `lang-py`, `highlight-python3`). Before, a code block was `[code]`...`[/code]` with four-space indent. The `<title>` text is not in the output. Bullets are `* `, emphasis is `*x*`, and a caption is on its own line under its image.
- Code in a `<pre>` keeps its spacing with `readability=False`. Before, `Path('.')` came out as `Path ( '.')`.
- `url2nb` makes a code cell from each fenced block that starts a line.
- The arXiv and YouTube caches are `JsonStore`s: JSON in one SQLite file, `arxiv_cache.sqlite` and `yt_cache.sqlite`. fossick no longer needs diskcache, which has PYSEC-2026-2447 (a changed cache file can run code through pickle) and no fixed version. The first read of each paper or video after the update fetches it again. The old `arxiv_cache_json.db` and `yt_cache_json.db` folders are not used and can be deleted.

## 0.1.25

- `what_is` and `read` know the old arXiv ids, such as `hep-th/9901001` and `math.GT/0309136`, and an `arxiv:` id. Before, these raised `ValueError`. A path that exists on disk still wins.
- New `arxiv_id(s)` gives the bare arXiv id, with no version, from an id, an `arxiv:` id, or an abs, pdf, html or export link. It gives None for any other text, such as `and/or`.
- `read_arxiv` keeps the archive name of an old id, and saves its PDF as `hep-th_9901001.pdf`. It also takes a PDF link that ends in `.pdf`.
- New `is_pdf(b)` gives True when the bytes `b` hold the `%PDF-` signature in their first 1024 bytes. It is the check that `get_pdf` uses. `_is_pdf` stays as an alias.
- New `local_host(host)` tells, with no DNS look-up, whether a host names this computer or the local network: `localhost`, a name that ends in `.local`, `.lan`, `.internal`, `.localhost` or `.home.arpa`, a name with no dot, or an address that is not global, also in a short form such as `127.1`. `check_url` does not change.
- New `gh_repo(s)` gives `owner/name` from a github.com link with any subpath, `.git`, `#` or `?`, from an SSH remote, or from the shorthand `owner/name`. It gives None for anything else, and makes no network call.
- `html2md` and `to_md` take `readability=None`: they keep the article when it has at least `WHOLE_BELOW` (200) characters, and else convert the whole document. `read` takes `readability` for web pages, with the default `True`, so a call that does not set it gives the same text as before.
- New `keep` on `crawl`: `keep(url) -> bool` filters the links before they go into the queue. It gets each link as an absolute URL, made from the address of the page after its redirects. With the default `keep=None`, the crawl is the same as before.
- `fetch` can remember, with three new settings that are off by default. `cache=` keeps a response with status 200 for that many seconds and gives the same response again for a call with the same arguments, in a memory of at most `MEM_MOST` (256) responses that drops the one used longest ago. `per_host=True` sends one request at a time to each host. `remember_blocks=(401, 403, 429)` remembers a host that gave one of these statuses for `cache` seconds: a later call to that host raises `BlockedURL` with no request. `remember_blocks` without `cache` raises `ValueError`. New `forget()` clears the three memories.
- New `cache` on `search`, off by default: it keeps a result that is not empty for that many seconds, in the same memory as `fetch(cache=)`, and `forget()` clears it. The note in `_fused` that said results were cached for 15 minutes was out of date: before this release, `search` kept nothing.
- New `read_arxiv_html(aid, **kw)` reads the arXiv HTML page of a paper, which LaTeXML makes, with one fetch that is plain HTTP unless you pass `auto`. It gives `title`, `text`, `figures` and `url`. In `text`, each formula is its TeX, `$…$` inline and `$$…$$` for a block, and a numbered equation keeps its number. `figures` holds at most 30 image links in the HTML folder of the paper. It gives None when there is no usable page. New `arxiv_md(html)` does the conversion of one page.
- New `html` on `read`, off by default: `read(target, html=True)` reads an arXiv paper from its HTML page first, and from the PDF reader when there is none.

## 0.1.24

- `read_yt(url, cues=True)` also gives `cues`: a list of `{start, end, text}`, with the times in seconds and in order. YouTube's rolling captions repeat each line in the next cue, so a repeated line is dropped and each line keeps its first start and end. A video with no captions gives `cues=[]`. The default `cues=False` gives the same keys as before. The cache keeps the cues, and an old cache entry with no cues is fetched again when you ask for them.
- New `yt_link(url_or_id, seconds)` gives a link that opens the video at that second. A value that is not an 11-character video id raises `ValueError`.

## 0.1.23

- `gh_clone` clones over HTTPS only. Before, a failed HTTPS clone tried SSH, and SSH could stop and wait for a passphrase, because `GIT_TERMINAL_PROMPT` does not stop SSH. Pass `ssh=True` to try SSH after HTTPS. SSH then runs with `BatchMode=yes`. An SSH address as the target is cloned over HTTPS too.
- `gh_clone` makes a shallow clone with `depth=1`. Pass `depth=None` for the full history. New `timeout`, 300 seconds by default, applies to each git network command. When git takes longer, fossick stops it, removes the part-made folder and raises `TimeoutError`.
- `gh_clone` gives git its own copy of the environment with `GIT_TERMINAL_PROMPT=0`, and does not change `os.environ`.
- `gh_clone` keeps each clone in a folder named `owner__repo`, with each part percent-encoded and `_` encoded too. Before, `a-b/c` and `a/b-c` used the same `a-b-c` folder. Clones in the old folders are not used again; you can delete them.
- `gh_clone` refuses a target that starts with `-`, and puts `--` before the URL in `git clone`.
- On macOS, the plain HTTP path trusts the system keychain. When no CA variable is set, fossick reads the system keychains with `security find-certificate`, adds the certificates to certifi's roots, and keeps the bundle in its cache folder for one day. On a Mac that inspects TLS, `http_get` and `fetch` then work with no `CURL_CA_BUNDLE`. Verification stays on.

## 0.1.22

- The plain HTTP path of `get_page`, `fetch`, `http_get` and `http_post` connects only to the addresses that `check_url` approved. It gives them to libcurl with `CURLOPT_RESOLVE`, so a second DNS answer cannot send the request to a private address (DNS rebinding). fossick now follows redirects itself. It checks and pins the address of each redirect before it connects, and it does not send cookies, `auth` or credential headers that you supplied to a different host. Through a proxy, and in the browser paths, only the first URL is checked.
- `get_pdf` downloads the PDF again after the NCBI proof-of-work step through the same plain path, with the same checks, timeout and `max_bytes`. Before, this second download used its own curl session with no address check and no redirect check, and any page could start it.
- New `max_bytes` on `fetch`, `get_page`, `http_page` and `get_pdf`: a plain HTTP download that is larger stops with the new `TooLarge` error. New `max_recv_speed` on `fetch` and `get_page` limits the download speed. Both are off by default, so calls that do not set them behave as before. The browser paths ignore them. `http_page` also takes `curl_options`.
- The plain HTTP path, and with it `http_get`, `get_pdf`, its proof-of-work step and `read_arxiv`, takes a CA bundle file for TLS verification. It uses `ca_bundle=` or a path given as `verify=`, else the first file named by `SSL_CERT_FILE`, `CURL_CA_BUNDLE` or `REQUESTS_CA_BUNDLE`, read on each request. This fixes `curl: (60) unable to get local issuer certificate` on a machine that inspects TLS with its own root. The bundle applies only when verification is on, and fossick never turns verification off. With none of these set, nothing changes.
- The plain HTTP path verifies TLS certificates by default. Before, `get_page`, `fetch`, `http_page`, `get_pdf`, `download_files`, `crossref` and `replay_xhr` turned verification off unless you passed `verify=True`. `replay_xhr` sends the debug Chrome's cookies, so it must not send them over an unverified connection. Pass `verify=False` only for a host you trust that has a bad certificate.
- `click_settle` uses `expect_navigation`. fastcdp 0.0.17 removed `wait_ready`, so every click through `click_settle` failed with it. The `fastcdp` floor is now 0.0.17.
- `read_gh_file` passes extra keyword arguments to `http_get`, and `read` passes its own to `read_gh_file`.
- `what_is` and `url2nb` find arXiv and YouTube links by the host of the URL. Before, `https://docs.example.dev/youtube.com-guide` went to the YouTube reader.
- The docs and the docstrings of `fetch` and `read` say that `auto=True` can end in the logged-in debug Chrome on port 9223, with its cookies for the site, and that callers must pass `auto=False` for untrusted URLs. A test proves that with `auto=False` no path starts a browser or connects to the debug Chrome.

## 0.1.21

- `shop_add` with an explicit `variant` picks an exact name match first, then a unique substring match. An ambiguous or unmatched variant, or one that cannot be applied on the page, is refused with `need='variant'` and nothing is added. Before, `variant='L'` could add Small, and a variant on a page without a variant list was ignored.
- A shop operation that passes `Shop.tout` is cancelled, and the `TimeoutError` says the action may already have happened. A `TimeoutError` raised by the operation itself passes through unchanged.
- Short-lived CDP connections and capture tabs are closed when the call ends, also on error.
- `click_settle` starts waiting for the page to settle before it clicks, and ignores only a timeout. The `fastcdp` floor is now 0.0.9, the first release whose page proxy returns `wait_ready` as a context manager.
- `search(page=N)` starts at page N. DuckDuckGo clients are cached per timeout and proxy setting, and image, news and video searches pass `timeout`.
- `focus` stays within its character budget, counting separators and gap markers.
- `snippet_similarity` uses `shingles` and `jaccard`.
- Notebook prose is rewritten in plain technical English.

## 0.1.20
- Chrome, started by `cdp_setup` and `cdp_app`, and the git commands behind `gh_clone` get `/dev/null` as stdin. Neither reads or reconfigures the caller's terminal. `gh_clone` runs git through `subprocess` itself, because fastcore's `run` passes the terminal on.

## 0.1.19
- `debug_ready` is public in `fossick.cdp`: it returns whether the debug Chrome on a port answers at `/json/version`. It starts no Chrome. `_debug_ready` stays as an alias.

## 0.1.18
- `url2nb` and `pdf2nb` work again. `_md2cells` and its helpers, lost in the move to pdflite, are restored.
- `pdf2nb` hands its OCR choice to pdflite as `ocr=`.
- `usable(min_chars=...)` checks that the page has that much readable markdown. `research` passes 0 and measures the markdown it keeps.
- README links `search`, `fetch`, `crawl` and `research` to the library functions, not the CLI.
- CI: the cells that need a live debug Chrome are `eval: false`; the HTTP tests use httpbin.org, as httpbun.com no longer answers; `dev` is an extra, as nbdev's CI installs it, with the uv group pointing at it.

## 0.1.17
pdflite upgrades

## 0.1.16
lean pass

## 0.1.15
fossick single door with read

## 0.1.14
json cache instead of pickle cache

## 0.1.13
pdf2md layout scrambliing fix

## 0.1.12
lxml readability true

## 0.1.11
increase search quality results

## 0.1.10
bug fix

## 0.1.9
fixes setarr

## 0.1.8
cdp app generationapp

## 0.1.7
gh clone
## 0.1.6
release


## 0.1.5

Search & research quality:

  - `search()` no longer uses ddgs' aggregation. `DDGS.text()` queries only ~`max_results/10 + 1` randomly
    shuffled backends (so `n=5` asked 2 random engines), merges them by *how many* backends returned a url with
    ranks discarded, then unconditionally hoists every `wikipedia.org` hit to position 1. `search()` now queries
    the backends itself, keeps each one's native ranking, and fuses with reciprocal rank fusion. `fuse=False`
    restores the old path; `backend='google'` restricts to one engine.
  - `rerank()` re-orders hits by relevance to the query — BM25 over title, snippet and url slug by default
    (P@3 0.11 → 0.81 on a 27-page benchmark, ~1ms for 30 hits), or a flashrank cross-encoder with
    `method='flashrank'` (0.85, but 40x slower and a 53MB dependency: `pip install fossick[rerank]`).
  - `research()` counts a source only once it is *readable*. A Cloudflare interstitial is an HTTP 200 that
    converts to "Enable JavaScript and cookies to continue" and used to land in the corpus looking like content;
    those, non-200s and empty JS shells are now dropped, with the reason in `res['dropped']`. The next hit
    is fetched in their place. `n=5` means five readable sources.
  - `research()` keeps the passages that answer the query instead of each page's first `chars` characters
    (answer-phrase recall 73% → 85% at the default 4000-char budget). `focus()` exposes it; `focused=False`
    restores head truncation.
  - `norm_url()` deduplicates hits that differ only by scheme, `www.`, a trailing slash or tracking params.
  - `search(pages=N)` pulls N result pages from every backend instead of just the first, so a large `n` has
    candidates to return. A simulation produced these approximate pool ceilings:

    | result pages | approximate hits |
    |---|---|
    | 1 | 74 |
    | 2 | 100 |
    | 3 | 110 |

    Ranks run on across pages and a page-2 repeat of a page-1 hit isn't counted twice. `research(pages=N)` and
    `fossick search --pages` expose it. Fan-out no longer depends on `n`. Raising `n` costs no extra requests.
  - Tokenizing for `bm25()` stays a plain `[a-z0-9]+` split. Against sqlite FTS5's `porter` tokenizer — same
    engine, same BM25 params, only the tokenizer differing — stemming *lost* on both jobs: passage recall
    83.5% → 81.9% at a 4000-char budget, hit reranking P@3 0.89 → 0.85. Recorded so it isn't retried blind.

Fixes:

  - Failures loading scrapling's browser fetchers now raise `BrowserUnavailable` naming the cause instead of a
    bare `ValueError` from an import line. `google()` and `fetch(auto=True)` silently swallowed that error.
    "The browser stack is broken" then looked like "Google returned nothing", and bot walls passed as page content.
  - `fetch(auto=True)` records every tier's failure on `page.errs` and warns once when the browser tiers can't load.
  - The ddgs client no longer passes `verify=False`. ddgs maps a bool `verify` to "use the system trust store", so
    behind a TLS-terminating proxy there was no CA to validate against. *Every* backend failed to connect.
    `ddgs_env()` now reads `HTTPS_PROXY`/`SSL_CERT_FILE` and friends, and backends get a timeout and one retry.
  - One dead host in a `research()` batch no longer aborts the whole batch.

## 0.1.4
gh clone, cach, pull

## 0.1.3
gh md fix

## 0.1.2
github pull without ssh

## 0.1.1
fossick shop and cleanup

## 0.1.0
fixes scrapling bug fix

## 0.0.15

New Features:

  MCP server
  - fossick-mcp — exposes the whole toolkit over the Model Context Protocol, so Claude Code, Claude Desktop, Codex, and any MCP client can drive fossick directly.
  - 23 tools mirroring the Python/CLI API: web_search/research, fetch_page/fetch_pages/crawl_site, the arXiv/YouTube/GitHub/notebook readers, find_hidden_apis/replay_capture/paginate_api, and browse/page_* for the persistent logged-in debug Chrome.
  - stdio by default; fossick-mcp --http for Streamable HTTP. mcp now ships as a core dependency — no extra to install.


## 0.0.14

New Features:

 Smart fetching
  - fetch(url, auto=True) — auto-escalates plain → heavy → stealthy → logged-in Chrome, stopping at the first tier that isn't bot-blocked;
  winning tier on .tier.
  - fetch(url, session=True) — routes through the persistent debug Chrome, reusing its logged-in cookies (read authenticated pages with no
  login code).
  - browser_session() — context manager that keeps one browser warm across many fetches (no per-URL relaunch); crawl(..., reuse=True) uses it.
  - Bot-wall detection now covers Cloudflare, Anubis (proof-of-work), and captcha widgets (reCAPTCHA/hCaptcha/Turnstile), matching widgets
  rather than the bare word.

  Research
  - research(q) — searches, reads the top results in parallel, and returns one cited markdown corpus: {query, sources, digest}.

  Hidden APIs
  - find_xhr(url, session=True) — captures a page's XHR calls through the authenticated Chrome; each hit carries a replayable capture.
  - replay_xhr(capture) — re-issues a captured request as a fast plain-HTTP call using the browser's cookies.

  Browser/agent toolkit (CDP)
  - page.snapshot() — compact [#id] role "name" accessibility view for LLMs.
  - page.fill_form({label: value}) / page.act([...]) — fill and drive pages declaratively by label (goto/fill/click/select/read).
  - node_for / click_sel / fill_sel — bridge CSS selectors to CDP actions; page.html()/selector()/md() pull the live post-JS page into
  fossick's markdown pipeline.
  - ax_diff(before, after) — shows what an action changed between two snapshots.
  - cdp_ws() / cdp_cookies() — expose the debug Chrome's WebSocket URL and cookies for scrapling.
  - Debug Chrome now auto-adds --no-sandbox as root and accepts extra_flags (containers/CI).

  CLI
  - New fossick research and fossick ax commands; --session / --auto flags on fossick fetch.

  Fixes
  - fossick research CLI no longer errors (_research import); browser_session() works inside notebooks/async loops (async Playwright API).




## 0.0.13
cli fix


## 0.0.12
fastcdp based setup


## 0.0.11
remove searx, use ddgs



## 0.0.10
annotate tout



## 0.0.9
documentation for llm tooling



## 0.0.8
ssl skipping, urm2md idompotency



## 0.0.7
liteparse md fix



## 0.0.6
liteparse for pdf ocr



## 0.0.5
cdp result timeout, pdf2nb fix



## 0.0.4
url2md, collect, annotate



## 0.0.3
pdf2nb, url2nb, searxng start



## 0.0.2
pypi release



## 0.0.1
Initial release of fossick
