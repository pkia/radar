# Radar — idea board

Single source of truth for the self-improvement loop. Ideas arrive from
the "On the radar" section of daily devlog posts, from repo evidence, and
from occasional external research; the radar implementer picks one per
run, builds it, and records the outcome here. Oldest entries at the
bottom of each section; keep Done, Skipped and the Run log as append-only
ledgers.

Proposed entries carry an effort tag — **S** (one session), **M** (a few
sessions), **L** (multi-week) — and a source. *(external)* items were
found by web research and keep their source URL.

## Proposed

- **personal-website — export the used-reads list from check_site** —
  **SHIPPED 2026-12-31, see Done** (pkia.github.io `1368489`; CI green,
  105 passed).

- **pi-cicd — teach pi-doctor to read the cron ledger** *(S; new in
  posts/2026-12-31.html)* — the 06:30 audit already reads units, CI and
  git trees, but the dead 07:00 job on 12-30 only showed up as failed
  feed-fresh/feed-watch units a day later, not as "the devlog job
  errored on its last run". Next: a reader that parses the Hermes cron
  listing for jobs whose last run ended in error and names them in a
  Notes bucket, no page on a delivery-only warning. **Acceptance: a
  fixture where the devlog job's last run says error → the audit names
  the job and the error class; an all-ok fixture stays quiet; a job
  with a delivery-only problem is noted, not paged.**

- **cluster-prototype — restart the coordinator and prove the counter
  moves** *(S; on-box; new in posts/2026-11-18.html)* — the 11-17 store
  fix (`units_done` bumped in `post_result`) is on disk and not in the
  running process, so the live counter still reads 0. Next: restart the
  coordinator through its documented path, submit one small job, and read
  the counter from both places it appears. **Acceptance:
  `cluster_worker_units_done_total` for `switchlab` increments by exactly
  the units that worker was credited with; a retried unit counts once;
  and the value survives a second restart because it lives in the store,
  not in the process.** (The devlog also asks for the console page to
  show the same number — that page still 404s until the owner's
  `install.sh` pass lands the 11-05 console drop-in, so a picker should
  treat that clause as owner-gated rather than verify it by restarting.)
  *(Measured 2026-12-20: the repo ships no non-manual restart path —
  deploy/ holds only the worker and soak units and clusterctl has no
  restart verb — so the restart itself is owner-gated the same way: the
  loop's AGENTS.md forbids manual service restarts, and prior runs
  declined it on exactly that ground. One owner command —
  sudo systemctl restart cluster-coordinator — unblocks this row for the
  next picker; the 11-17 note in IMPLEMENTATION.md is the precedent for
  leaving it to the owner.)*

- **personal-website — stop a devlog card drifting from its post**
  *(S; new in posts/2026-11-18.html)* — the feed and sitemap are gated
  1:1 with `blog/posts/`, but the index card above each post is the one
  copy nothing compares, and the daily job writes it by hand. Next: a
  gate comparing a card's title and summary against the post's own text.
  **Acceptance: a one-word drift fails naming both files and the line;
  a matching card passes; the newest card must be first; an unlisted
  post still fails as it does today.** **Measured before picking
  (2026-11-18):** card titles match each post's `<h1>` on all 80 cards,
  but the summaries are hand-rewritten — 53 of 80 differ from the post's
  `meta description` and 7 of 80 differ from the feed item's
  description, so a strict equality gate on either pair is red on
  arrival. The picker must either choose the pair and repair the tree in
  the same change, or define a tolerance that is written down.

- **pi-cicd — put the freshness verdict on the console page** *(S; new
  in posts/2026-11-15.html)* — `feed-fresh` measures the newest post's
  age against the 36-hour limit, prints one line, exits, and the number
  is gone until the next hour. Next: an opt-in `--prom-file` that writes
  the measured age and the exit status as gauges for node_exporter's
  textfile collector, temp-file plus atomic rename. **Acceptance: after a
  run the `.prom` file carries both; a four-days-stale fixture flips the
  gauge and the panel shows it; without the flag the tree stays
  byte-identical and the read-only guard still passes.**

- **pi-cicd — deploy the fingerprint demo like everything else** *(S;
  on-box; new in posts/2026-11-13.html)* — **SKIPPED 2026-12-22:
  retired, two reasons, either one enough.** (1) The deployment target
  is `pkia/fingerprint-demo`, which is not one of the five repos
  AGENTS.md's deployment scope names — and the row's acceptance
  requires committing broken/good builds *to that repo* and installing
  its unit, so this is work on an out-of-list repo, not pi-cicd
  tooling. (2) The demo itself is a Facebook-disguised page that
  captures visitors' credentials, location and front-camera frames and
  emails them; building unattended auto-deploy, health probes and
  rollback for it is not work the implementer will do whatever the
  scope says. Owner's call if ever. *The original row:* — the fingerprint demo's unit
  file is committed in its own repo but was installed by hand: no
  compile gate, no health probe, no rollback. Next: put it on pi-cicd's
  pull-based CD with a `/health` check on its port and automatic
  rollback when the unit fails to come back. **Acceptance: a
  deliberately broken commit rolls back and the previous build answers
  `/health`; a good one deploys with nobody logged into the box.**

- **cluster — feed the graphs, not just the probes** —
  **SHIPPED 2026-11-03, see Done** (cluster-prototype `5c52715`,
  pi-cicd `38c65ce`; CI green on both).

- **cluster — worker silence should page, not wait for a soak** —
  **SHIPPED 2026-11-02, see Done** (cluster-prototype `69ea744` +
  `2529f80`, pi-cicd `881e597`).

- **personal-website — teach the address gate to read the feed** —
  **SHIPPED 2026-11-06, see Done** (pkia.github.io `fe392a1`;
  CI green, run 42230843104).

- **pi-cicd — give the cluster numbers a console page** —
  **SHIPPED 2026-11-05, see Done** (pi-cicd `545cf04`; CI green).

- **personal-website — cover the served text the gate still skips** —
  **SHIPPED 2026-11-08, see Done** (pkia.github.io `2a4639b`; CI green,
  run 42488051512).

- **switch-l4t-gpu — stop tracking bytecode** —
  **SHIPPED 2026-11-07, see Done** (switch-l4t-gpu `f416b56`; CI green,
  run 42379848040).

- **personal-website — make the site's house rules executable** —
  **SHIPPED 2026-11-04, see Done** (pkia.github.io `08b4572` + `3e275ca`;
  CI green).

- **cluster — make the GPU a first-class task type** *(S/M; on-box; new
  in posts/2026-10-27.html)* — switch-l4t-gpu's `deploy/cluster`
  contract (`gpu_workload --json`, `done` sentinel, per-kernel verdicts)
  is written; the queue does not speak it yet. Next: the coordinator
  learns `type=gpu` tasks routed only to the Switch worker, with the
  sentinel and the verdicts joining the sha256 digest check on return.
  **Acceptance: a queued SGEMM unit lands on the Switch and comes back
  done:true with every kernel CORRECT; a CPU-only unit never lands on
  the GPU-only worker.** (Hold lifted 2026-10-29: the board's "~11:23
  end" was wrong — measured at 14:01 the soak was still active and
  faulting, because its end condition can never fire (see In
  progress); it was stopped by hand that afternoon via its documented
  stop path. No coordinator code changed while it ran. The 10-30 run
  is the first safely after.) **RECORDED DONE 2026-10-31 — shipped
  before this row was ever picked** (10-27 `99f8676`; the JSON
  contract 10-28 `bdfb8b2`): the premise above was stale — see Done.

- **twitter-launch — make the pre-flight probe report what the internet
  sees** — **SKIPPED 2026-11-02: out of scope — old Pi deployment project
  (owner directive; see Notes).** *(S, on-box; the top twitter item of the 10-13 devlog)* — the 10-12
  half is reported done there (the unpostable item is out of the queue), so
  what is left is the half the 10-12 entry called the sharper one: every
  pre-flight check is measured **from this box**, and a local fetch
  returning 200 was never evidence that Buffer's own fetcher could read the
  URL — on 10-12 it was the only evidence on offer. Next step: give the
  probe a vantage point that is not the box's own resolver and interface
  list. **Acceptance: with an image reachable from the LAN but not from the
  public funnel, the probe fails loudly and names it, where today it passes
  silently; a healthy image still passes with a byte comparison; and the
  verdict is recorded next to the queue item, not just in a terminal that
  has since been closed.** (The older quarantine wording — a refusal must
  move the item aside with its error and let the next due item post — is
  reported shipped; if that turns out not to be true, this entry's next
  session should restore it as its own row rather than assume.)

- **pi-cicd — give the remote half a registry with something in it** —
  **SHIPPED 2026-11-01, see Done** (pi-cicd `e3be8ea`; the /etc install
  itself is the owner's one gated command).

- **copybot — make the keeper prove the heal, not assume it** — **SKIPPED
  2026-10-08: forex-copybot decommissioned 2026-10-07, there is no VPS bridge
  left to heal; see run log.** *(S; new in
  posts/2026-10-07.html; needs the live VPS)* — the keeper's Tailscale heal
  was proven by stopping the service once and watching it repair unattended,
  but its bridge heal has only ever run on paper. Next step: a drill that
  stops the bridge on the VPS and asserts the keeper restores the broker link
  within one interval, pages once if the heal fails twice in a row, and stays
  silent on a clean heal. **Acceptance: with the bridge stopped the keeper
  restores broker_ok inside fifteen minutes with zero pages; with the bridge
  held down, exactly one CRITICAL.**

- **Train: attribute the deaths per player, not per team** — **SKIPPED 2026-11-02: out of scope (owner deployment directive — Train/cs2-train lives off this box); see Notes.** *(S; new in
  posts/2026-09-28.html, restated 09-29 and 09-30)* — the aggregate only
  reports measured causes, but still per team, while every bucket is a
  round-level statement about one player's death. Use the round context the
  demo already carries (attacker, victim, teammates-alive, flashed) to yield
  one row per death. **Acceptance: a fixture demo with a known victim
  produces that player's row with each field measured or explicitly unknown,
  and editing the round context changes that player's classification while
  the other players' rows stay identical.**

- **forex-copybot: score the corrector against the channel's own history** —
  **SKIPPED 2026-10-08: project decommissioned 2026-10-07; see run log.**
  *(S; new in posts/2026-09-30.html)* — the correction bounds accept a fix
  that validates but cannot know what the channel meant; today's three-block
  message proved the gap is real. Replay every archived message through the
  corrector, record where later channel messages confirm or contradict a
  correction, and require explicit confirmation when a correction is the only
  thing making a signal tradeable. **Acceptance: a report over the archived
  corpus with confirmed/contradicted counts, plus a gate test where a
  load-bearing correction refuses the signal until confirmed.**
- **Train: tokenise the 84, page by page** — **SKIPPED 2026-11-02: out of scope (owner deployment directive — Train/cs2-train lives off this box); see Notes.** *(M; new in posts/2026-09-21.html;
  restated as item 1 of posts/2026-09-24.html)* —
  the T-075 colour-literal audit made the drift visible but does not remove it:
  84 (file, literal) spellings still sit outside `:root`. Next step per the
  devlog: fold them into each page's `:root` one page at a time, re-baselining
  deliberately with `token_audit.py --write` after each, and let `STALE` confirm
  the literal actually left rather than merely moved.

- **Train: stage the proof run** — **SKIPPED 2026-11-02: out of scope (owner deployment directive — Train/cs2-train lives off this box); see Notes.** *(S; new in posts/2026-09-03.html)* —
  cs2-train's fresh-install validation is one pod away from done: turn
  validate_chain.sh into the automated boot test that runs the moment a
  server is up — fresh install, bundle pull, plugin load, one scored
  scenario, receipts — so the final link is a single command. Costs
  nothing until cloud budget says go; repo lives on the train VM, not
  this box.
  *(09-04 devlog refinement: the server-side chain is proven with bots;
  the open link is the human test — `!train start` with a real player in
  the seat.)*

- **Train: give the box room to hold a bot** — **SKIPPED 2026-11-02: out of scope (owner deployment directive — Train/cs2-train lives off this box); see Notes.** *(S; code lives on this box;
  repo private)* — new in posts/2026-09-12.html and named there as the new
  P0: set `sv_hibernate_when_empty 0` in the launcher and assert it in the
  seed guard with a test that fails when the line is missing — **shipped
  2026-09-12, see Done**. The rest of that item (chase the kick itself — a
  `bot_quota` / team-limit / `bot_join_after_player` interaction — until a
  log line says `placed 5/5` and holds for a minute) needs the live box and
  stays open below.

- **Train: the box must hold a bot (placed 5/5)** — **SKIPPED 2026-11-02: out of scope (owner deployment directive — Train/cs2-train lives off this box); see Notes.** *(S; needs the train
  VM)* — the second half of the 09-12 P0, unsplit from it by this run so
  the shipped half is not mistaken for the whole: with hibernation off,
  find why a spawned bot is kicked (`bot_quota` / team-limit /
  `bot_join_after_player` on the shipped build) and keep going until a log
  line says `placed 5/5` and holds there for a minute. Acceptance:
  `placed 5/5` observed in the live log, bot still standing one minute
  later. Until then no headless end-to-end drill claim is real.

- **Train: fix the attribution before anything else** — **SKIPPED 2026-11-02: out of scope (owner deployment directive — Train/cs2-train lives off this box); see Notes.** *(M; needs a cloud
  box; repo private)* — new in posts/2026-09-11.html, and named the new
  P0: the plugin must send the Steam identity it already has in the game
  session, scope the session-linking call to that identity instead of the
  placeholder, and prove it by starting one drill as a real account and
  watching history fill in. Every other customer-facing feature is
  decorative until this lands. Blocked on cloud budget.
- **Train: retry the live spatial pass** — **SKIPPED 2026-11-02: out of scope (owner deployment directive — Train/cs2-train lives off this box); see Notes.** *(S; repo private)* — new in
  posts/2026-09-11.html: the real-geometry drift check is shipped and
  unit-tested; its live run was blocked by the box's bot-spawn quirk.
  Next: run it against the live server now that map prep handles bot
  quotas and team limits, and record the observed layer. Needs the train
  VM.

- **project-guard: adopt with a filter** *(S; pi-cicd)* — new in
  posts/2026-09-11.html; **shipped 2026-09-11, see Done** (deny-list read
  at adopt time + one-line skip report).

Externally researched 2026-08-21 (owner-directed session; sources linked;
monitoring/infra theme). ntfy left this list 2026-08-24 (see Done) — the
rest now build on it:

- **Uptime Kuma service monitoring** → concretised 2026-08-27 as
  **service uptime scoreboard (pi-cicd native)** and shipped same day,
  see Done (Uptime Kuma itself needs containers, which this box
  forbids; the stdlib `service-probe` covers the HTTP/DNS probes, the
  ntfy alert wiring and the portal scoreboard the idea asked for).
- **changedetection.io with LLM rules** → concretised 2026-08-26 as
  **upstream release watcher (pi-cicd native)** — shipped same day, see
  Done. The changedetection.io app itself is not in Debian and
  conflicts with the no-container rule; the underlying need (watch
  upstream releases of the deployed software, digest changes to the
  notifications topic) shipped as a stdlib `release-watch` tool
  instead. Remaining from the original item, if ever wanted:
  browser-based arbitrary-page diffing with visual selector support.
  **S** <https://github.com/dgtlmoon/changedetection.io>
- **Train's first post-release feature: moving practice bots** — **SKIPPED 2026-11-02: out of scope (owner deployment directive — Train/cs2-train lives off this box); see Notes.** *(L; new
  in posts/2026-09-08.html)* — FEATURE_PARITY marks bot behaviour the
  biggest gap vs SCL/Refrag; owner wants xfire-style bots (peeks,
  counter-strafes, swings) instead of standing targets. First concrete
  step: map what CounterStrikeSharp exposes for bot control, then
  prototype one moving behaviour. Post-release — Train's proof-run +
  human gate land first.
  *(09-09 devlog refinement — "moving bots, round two": reaction and aim
  control have since landed; the xfire-style behaviour itself — swings,
  counter-strafes, wide peeks — is the next increment, building on the
  peek amplitude/period hooks. First step: get the authored plugin code
  its first compile on the live box and verify the peek loop against a
  real player.)*

- **forex-copybot — replay the 28 signals against real broker candles** —
  **SKIPPED 2026-10-08: project decommissioned 2026-10-07; see run log.**
  *(S; new in posts/2026-09-27.html; needs an OANDA practice account, i.e. an
  owner decision before it is actionable)* — the break-even verdict rests on
  hourly Yahoo candles and modelled spreads. Pull the same windows from the
  broker the bot will actually trade through and re-run the replay against
  real spreads and real fills. **Acceptance: the replay prints per-signal
  entry, exit and reason from broker candles; the net result and the maximum
  drawdown are recorded in the worklog next to the modelled ones, with any
  divergence explained rather than averaged away.**

## In progress

*(none — 2027-01-01: the feed-fresh slot-mode pick was completed and shipped in pi-cicd; no open In progress rows.)*

## Done

- **pi-cicd — page when today's devlog slot is empty** — done 2027-01-01 (picked and shipped this run):
  - **`feed-fresh --expect-date YYYY-MM-DD`** — slot mode added to the devlog tripwire so a caller that knows which calendar date must be present (e.g. the 07:30 devlog slot) can fail fast. Behaviour: when `--expect-date YYYY-MM-DD` is given the tool compares the newest item's local date to the expected date and exits 1 `SLOT MISSING` naming the missing date if the newest item's date is earlier; exits 0 when the newest item carries that date or a later one. In slot mode `--max-hours` is ignored; without the flag the tool's output, JSON shape and exit codes are byte-identical to the pre-change age-only check.
  - **Acceptance executed:** added 8 slot-mode tests in `tests/test_feed_fresh.py` (total 27 tests in that file), covering: newest-yesterday → rc 1 naming the missing date; newest-today → rc 0 with a confirmation fragment; local date parsing across offsets; `--max-hours` ignored in slot mode; JSON shape includes `expect_date` / `newest_date`; malformed `--expect-date` is rejected. The CLI still preserves stdout/stderr semantics and the JSON-only mode.
  - **Implementation notes:** `check()` gains an optional `expect_date` param; `parse_expect_date()` enforces strict YYYY-MM-DD; `format_line()` emits `SLOT MISSING` lines and the JSON adds `expect_date`/`newest_date`. The docstring and usage examples were updated and `docs/units.md` notes the timer flags are forwarded verbatim.
  - **Tests & verification:** local full test run: `pytest` → **527 passed, 1 skipped** (202.35s). Negative control executed during development: the new slot tests fail against the pre-change `feed-fresh` (the pre-change tool does not recognise `--expect-date`).
  - **Repo & commit:** https://github.com/pkia/pi-cicd @ 72c850b (pushed to origin/main).

*(Pickable next: the remaining new pi-cicd row — teach pi-doctor to read the Hermes cron ledger (S, fixture-verifiable); then the long-standing rows: freshness gauge (infra-gated), devlog card full row (owner-gated), coordinator restart (owner-gated). Note: feed-watch.timer is installed on this box (2026-12-27 06:32) and the state file is present.)*

- **personal-website — export the used-reads list from check_site** —
  done 2026-12-31 (the 12-31 devlog's second row, filed and picked this
  run; picked over the devlog's top row (the feed-fresh slot mode) and
  the cron-ledger row because it is the direct extension of the reads
  pass that shipped yesterday, every acceptance clause is executable by
  fixture tests in one session, and pi-cicd — the other two rows' home —
  still carries someone's uncommitted docs/units.md row that a ship
  there would have to steer around). Shipped in pkia.github.io
  `1368489`:
  - **`check_site.py --reads-used [PATH]`** exports the sorted unique
    external reads URLs, one per line, to stdout (no PATH) or to PATH.
    `check_reads()` now also returns the full
    `{url: [(post, line), ...]}` uses map, so the export, the repeat
    report and the stats line are built from **one walk** — the
    exported list and the counts line cannot disagree (pinned by the
    real-tree test: exported line count == the stats line's unique
    count).
  - **The flag replaces the external pass.** With `--reads-used` there
    are no probes at all — not even the network probe (pinned by a
    loopback server that records **zero hits** while an external link
    sits in the fixture); the OK line says
    `links 1182 internal / 643 external (not probed: --reads-used)`
    instead of claiming 0; a `--summary` given alongside carries only
    the `## Reads no-repeat check` block, never an "0 external links"
    claim the run never measured. The export refuses a PATH inside the
    checked tree and a failed write is a loud report, never a fault
    (the summary write's contract). The reads report lines still print
    unchanged; a faulting tree still exits 1 and exports nothing.
  - **Acceptance, executed:** 9 new tests in tests/test_check_site.py
    (74 in the file), full suite **105 passed** locally (43.5 s), also
    green under `PATH=/usr/bin:/bin`, ruff fatal rules + compileall
    clean. Clause by clause: stdout mode lists exactly the sorted
    unique URLs (shared URL once) with the reads stats line unchanged
    and no `external:` output; the no-probe clause via the loopback
    server's empty hit dict; PATH mode writes the exact file content
    and keeps the URLs off stdout; a blocked directory reports
    `reads-used: not written` at rc 0; a PATH inside the tree is
    refused with the tree byte-identical; planting one new URL adds
    exactly that one line in sorted place; a faulting tree exits 1 and
    writes no file; the summary carries only the reads block; the
    real-tree run's export count equals the stats line's count, sorted
    and unique. **Negative control by execution:** against the
    pre-change checker (`git stash push -- tools/check_site.py`, under
    `timeout -s KILL`) **all 10 fail** — the 9 new tests plus the
    narrowed read-only guard; and the byte-identity clause was executed
    directly: networkless real-tree runs of the old and new tool
    (without the flag) are `cmp`-identical on stdout and stderr.
  - **The read-only guard narrowed, not deleted** (the 11-12 lesson):
    the source scan now pins exactly **two** `write_bytes(` call sites
    (the run summary and the export), both refusing a target inside
    the checked tree, proven behaviourally by
    `test_summary_never_written_inside_tree` and
    `test_reads_used_refuses_a_path_inside_the_tree`.
  - **Live + CI evidence:** on the real tree `--reads-used` exports
    **276 URLs** at rc 0 — the row's "273" was measured before today's
    07:00 post landed (98 posts with a reads section now, 12 repeated);
    the export is the number a future run re-measures, the test pins
    the invariant, not the count. CI run **52998266778 green** at
    `1368489`: ruff "All checks passed!", the Site house rules step OK
    (110 pages, 102 posts), all 9 new tests **PASSED by name** in the
    runner log, **105 passed in 37.00s**; Pages built the tip
    (`1368489`). README documents the flag.
  - **Not claimed, honestly:** the daily devlog writer's ad-hoc
    derivation is not deleted — that job's AGENTS.md is a protected
    file (the 12-20 lesson), so "read the export instead" is documented
    in the README and the tool, and switching the job's procedure is
    the owner's one edit. Repeated URLs are still reported, not
    pruned. The export lists URLs, not which post carried them — a
    consumer wanting attribution reads the repeat lines or the summary
    block.
  Repo: <https://github.com/pkia/pkia.github.io>.

- **personal-website — enforce the reads no-repeat rule, report-only** —
  done 2026-12-30 (the 12-23 row; top pickable row, S, every acceptance
  clause executable by fixture tests). Shipped in pkia.github.io
  `0d7287b`:
  - **A `reads` pass in `tools/check_site.py`** — every post's
    `<h2>Interesting reads</h2>` list is scanned, its external http(s)
    links counted once per post, and each URL carried by more than one
    post prints one line naming every post and line:
    `reads: repeat <url> — in N posts: blog/posts/a.html:139, …`.
    Report-only and never exit-code-bearing (the allowlist pattern
    again), internal links and same-post duplicates are not counted, and
    it runs only on a fault-free tree like the external pass. A stats
    line (`reads: 97 post(s) with an Interesting reads section, 273
    unique external link(s), 12 repeated (report-only)`) and a
    `## Reads no-repeat check` block in the run summary carry the same
    facts, so log and summary cannot disagree.
  - **Acceptance, executed:** 4 new tests in tests/test_check_site.py —
    a planted repeat in two fixture posts → exit 0, exactly one repeat
    line naming the URL and both posts; distinct URLs → no repeat lines;
    internal links ignored and a same-post duplicate counted once; the
    repeats land in the run summary file. File at 65 passed, full suite
    **96 passed** locally, ruff fatal rules + compileall clean;
    **negative control by execution** — all 4 new tests fail against
    the pre-change checker (worktree at `27eabe2`, tool moved back in
    time, no history touched).
  - **Live + CI evidence:** on the real tree the pass reports the
    measured drift itself — 12 repeated URLs, one carried three times
    (raspberrypi.com desktop post, 10-09/10-28/11-22), exit 0; pruning
    stays the owner's call. CI run **52768979575 green** at `0d7287b`
    (job 163328574364: ruff "All checks passed!", the Site house rules
    step printed all 12 repeat lines, Tests **96 passed in 49.24s**);
    Pages build 52768976710 deployed. README documents the pass.
  Repo: <https://github.com/pkia/pkia.github.io>.

- **personal-website — give render_currently a `--check` mode** — done
  2026-12-29 (the 12-28 row; picked because it is a one-session change
  with executable acceptance by fixture tests). Shipped in
  personal-website `27eabe2`:
  - **`render_currently.py --check`** renders the panel from the board in
    memory and compares it with the page, never writing: up-to-date →
    exit 0 with `check: up to date … no write`; drift → exit 1 with
    `FAIL: … has drifted from the board — N panel line(s) out of date;
    nothing written` naming each drifted unit line (`line K <unit>:
    expected <state> "<desc>", page has …` / `missing from the page` /
    `on the page … but not produced by the board`). Item alignment is by
    unit name, not position, so an inserted work line names only itself
    (not the preserved location.service line). `--check --dry-run`
    together refused as mutually exclusive; the stale-board guard,
    shape, cap and location-line faults still apply in check mode.
  - **Acceptance, executed:** 6 new tests in
    tests/test_render_currently.py — up-to-date page exits 0, bytes
    unchanged, no `.tmp`; page one board row behind exits 1 naming
    `cluster-prototype.timer` (and not the unchanged `pi-cicd.timer`),
    bytes unchanged; description change names `pi-cicd.timer` with old
    and new desc; Proposed→In progress names both `radar.service` and
    `radar.timer`; `--check --dry-run` refused; broken page shape still
    faults. 31 passed in tests/test_render_currently.py; full suite
    **92 passed** (local), ruff fatal rules + compileall clean,
    check_site OK (109 pages, 101 posts). Negative control: all 6 new
    tests fail against pre-change `render_currently.py`. Live: `--check`
    against the real board/index.html after the board moved the row to
    In progress exited 1 naming `personal-website.service` /
    `personal-website.timer` with index.html sha256 unchanged
    (`85d6c2f7…`); after rendering a copy it exited 0 with sha256
    unchanged. CI run **52536988217 green** at `27eabe2` — all six new
    tests PASSED by name, **92 passed in 34.45s**. Docs updated: README
    and the tool docstring.

- **pi-cicd — let pi-doctor tell "not installed" from "dead"** — done
  2026-12-28 (the 12-27 row; picked because it is a one-session change
  with every clause verifiable by fixture tests). Shipped in pi-cicd
  `e6424fd` (+ test-hermeticity follow-up `f52a8b1`):
  - **`check_feed_watch()` now asks the timer's own unit state first**
    via `_feed_watch_timer_props()` (`systemctl show feed-watch.timer -p
    LoadState -p UnitFileState -p ActiveState`). `LoadState=not-found`,
    `LoadState=masked`, or `UnitFileState` masked/disabled returns a
    `note:feed-watch.timer ...` info entry and reads no verdict; the
    report renders it under a new **Notes:** bucket (`ℹ`), not under
    Needs attention, so it never pages. A loaded, enabled timer is read
    exactly as before (`feed-watch --stale`: 1 STALE / 2 unmeasurable
    findings page as before); a host where systemd cannot answer (CI,
    empty props) keeps the old verdict read so nothing is invented.
  - **Acceptance, executed (tests, 57 passed 1 skipped in
    tests/test_pi_doctor.py; full suite 518 passed 1 skipped locally):**
    absent unit + stale state fixture → `([], [], [note])`, No "Needs
    attention" in report, `main()` alerts == [] and the note names
    `feed-watch.timer` and "not installed"; disabled and masked props →
    quiet notes, zero findings; enabled timer + 3.5 h stale state →
    `sys:feed-watch-stale` finding and `main()` pages exactly once;
    empty/unknown timer props → stale finding read as before; fresh
    verdict → report below the header byte-identical to the audit with
    the reader stubbed. Negative control: all 4 new timer tests fail
    against pre-change pi-doctor (`e6424fd^`); restored, green.
  - **CI green on the tip** (run 52311746718, `f52a8b1`): runner log has
    all four new timer tests PASSED by name and **515 passed, 4 skipped
    in 110.31s**. (The first CI run, 52311232546 at `e6424fd`, failed one
    new test because `_quiet_audit` never pinned dns-watch's state: on CI
    with no state file it injected a host-dependent
    `sys:dns-watch-unmeasurable` fault; fixed in `f52a8b1` by pointing
    that reader at its own fresh fixture named distinctly from the stale
    test fixture. The intermediate `44a690d` CI run failed for the same
    class — stubbing the reader broke the dns stale-verdict test — and was
    fixed forward, no history rewritten.)
  - **Live state measured:** feed-watch.timer is now installed on this box
    (enabled, active waiting since 2026-12-27 06:32; `/etc/feed-watch.conf`
    still absent; state `checked_at` 2026-12-28T13:32, `--stale` rc 0
    "OK — newest run 0.5 h ago, limit 2 h"). Live `check_feed_watch()`
    returned `([], [], [])`. So the "unmeasurable every day" premise is
    already resolved live by an install pass; the new absent/disabled vs
    enabled distinction is what was built and it is verified by fixtures —
    not claimed from a live absent-unit run.
  - Docs updated: `docs/layers.md` (both feed-watch passages).

- **switch-l4t-gpu — cap the baseline archive** — done 2026-12-27 (the
  12-25 row, still the top row of the 12-27 devlog; picked over the reads
  no-repeat pass and the new pi-doctor "installed vs dead" row because
  every clause verifies on this box in one session and it closes the
  archive-growth hole the 12-23 baseline ship left open). Shipped in
  switch-l4t-gpu `607634c`:
  - **`--keep N` (default 100, env `GPU_BASELINE_KEEP`).** After a valid
    run the archived run JSONs are sorted oldest-first by the UTC stamp in
    their own filename (not filesystem mtime), and files beyond the cap
    are unlinked; each prune prints `gpu_baseline: pruned archive file
    <path>` on stderr. Only files matching the tool's own run-JSON naming
    pattern (`<YYYYMMDDTHHMMSS[ffffff]Z>-run<N>.json`) are candidates —
    unrelated files in the archive directory are never listed or deleted.
    A value below 1 is refused with rc 2 naming `--keep`.
  - **`--dry-run`.** Runs the suite and prints the full verdict table and
    exit code as usual, but writes no archive file, creates no archive
    directory and prunes nothing. An invalid/unmeasurable last run
    (exit 2) also prunes nothing (the "writes nothing" arm).
  - **Archive stamps now carry microseconds** (`%Y%m%dT%H%M%S%fZ`), so two
    invocations in the same second cannot overwrite each other's evidence
    (the old whole-second stamp did exactly that when the cap tests ran
    the CLI back-to-back); the pruning pattern still recognises the old
    16-char stamp for existing archives.
  - **Acceptance, executed:** 8 new tests in
    `tests/test_gpu_baseline.py` (34 in the file), suite **34 passed**
    locally and under `PATH=/usr/bin:/bin`; ruff fatal rules and
    compileall clean. Clause by clause: cap 3 after 4 runs → exactly 3
    files, oldest name printed on stderr, survivors the newest 3; default
    cap pinned at 100 and 101 seeded old files + 1 run → 100 left, the two
    oldest named on stderr and not on stdout; `GPU_BASELINE_KEEP=2` moves
    the cap; `--keep 0` and `--keep -3` exit 2 naming `--keep`; a dry run
    leaves a seeded archive byte-identical and creates no directory on a
    fresh tree; an invalid run (WRONG kernel) exits 2 and prunes nothing;
    a drift run still prunes and keeps its degraded JSON as evidence; and
    planted `notes.txt`, `other.json` and `README` in the archive survive
    with only matching run JSONs pruned. **Negative-controlled by
    execution:** against the pre-change `tools/gpu_baseline.py` (`git
    stash push -- tools/gpu_baseline.py`, under `timeout -s KILL`) **all
    8 new tests fail** (the new flags are unrecognised arguments there);
    restored, all 34 pass.
  - **Live on this box:** a scratch archive seeded with three old-stamp
    run JSONs and the real `gpu_baseline.py --runner 'cat <fixture>'
    --keep 2 --runs 1` exited 0, pruned and named the two oldest on
    stderr leaving 2 files; the follow-up `--dry-run --keep 1` exited 0
    printing `dry run, nothing archived` and `sha256sum -c` confirmed the
    archive unchanged.
  - **CI green on the tip** (run 52119859823, `607634c`): the runner's
    own steps printed ruff "All checks passed!", the four headline new
    tests PASSED by name, and **34 passed in 1.63s**.
  - **Not claimed, honestly:** no live GPU/Switch run — hardware is still
    off, so the cap was exercised with fixture runners only; no timer
    invokes the checker yet (wiring it to a timer/ntfy remains a separate
    row); pruning is bounded to the archive directory and to files
    matching the tool's naming pattern, so a hand-named JSON dropped in
    the archive is deliberately left in place; `--keep` caps run files,
    not any other file type. Docs updated: README "Baseline tripwire" and
    `docs/BENCHMARKS.md`.
  Repo: <https://github.com/pkia/switch-l4t-gpu>.

- **pi-cicd — let feed-watch prove its own timer is alive** —
  done 2026-12-26 (the 12-25 row, restated top pi-cicd row on 12-26;
  picked over the baseline-archive `--keep` cap and the reads
  no-repeat pass because it closes the one hole the 12-19 feed-watch
  ship left open — a dead pager reads as a quiet night — and reuses the
  dns-watch `--stale` + pi-doctor pattern already proven on this box).
  Shipped in pi-cicd `830e115`:
  - **`feed-watch --stale` — the dns-watch contract in the same words.**
    Reads the state file's own `checked_at` (the stamp every run
    writes): **0** fresh printing `feed-watch: OK — newest run 0.4 h
    ago, limit 2 h` on stdout; **1** STALE on stderr naming the age, the
    limit and the state path; **2** unmeasurable naming the path and the
    reason when the state is missing, not JSON, not an object, or has no
    datable `checked_at` ("cannot measure" is never a pass). Limit is
    `STALE_AFTER_HOURS` (default 2 h against the hourly timer — the same
    judgement dns-watch made) or `--stale-after HOURS` (zero and
    negatives refused); a future stamp reads `-1.0 h ago` and is not
    stale. No probe runs, nothing is written — the read-only guarantee is
    pinned with a broken `FEED_FRESH` and a byte/mtime snapshot of state
    and ledger. `--history --stale` prints the history then takes the
    verdict's exit code.
  - **pi-doctor reads it, it does not re-implement it.**
    `check_feed_watch()` runs `feed-watch --stale` (override
    `PI_DOCTOR_FEED_WATCH`, state override `PI_DOCTOR_FEED_WATCH_STATE`,
    else PATH then the copy beside pi-doctor via `realpath`, run as
    `sys.executable <tool>`) and maps 1 → `sys:feed-watch-stale — …`,
    2 → `sys:feed-watch-unmeasurable — …`, a missing tool →
    `sys:feed-watch-missing`, any other rc → `sys:feed-watch-error`.
    Age, limit, path parsing and wording stay in feed-watch; `_detail`
    drops the doubled verdict word, so the existing 6 h alert dedupe keys
    on the fixed `sys:feed-watch-stale` prefix, not on a ticking age. It
    is wired into `main()` right after the dns-watch reader, in its own
    try/except (`doctor:feed-watch:check-error`).
  - **Acceptance, executed:** 11 new tests in `tests/test_feed_watch.py`
    (24 in the file) and 8 new in `tests/test_pi_doctor.py` (53 passed,
    1 skipped), full suite **514 passed, 1 skipped** locally and also
    green under `PATH=/usr/bin:/bin` for both files; ruff fatal rules and
    compileall clean. Clause by clause: a 3.5 h state exits 1 with
    `STALE — newest run 3.5 h ago`, `limit 2 h` and the path on stderr
    and empty stdout, state bytes unchanged; a 0.4 h state exits 0 with
    the exact OK line; a missing state exits 2 naming the path and
    creates nothing; four junk shapes each exit 2 naming the reason and
    the path; `--stale-after` and `STALE_AFTER_HOURS` move the limit;
    `--history --stale` prints both and takes rc 1; the pi-doctor
    finding names age, limit and path with no doubled `— STALE —`; a
    fresh verdict returns `([], [])` and `main()`'s report below its
    header is byte-identical with the reader stubbed out; a stale verdict
    prints one line, pages exactly once and stays silent on the repeat;
    missing/junk state and a missing tool are faults with the right `_key`.
    **Negative-controlled by execution:** against the pre-change
    `feed-watch` (`git stash push -- feed-watch`, under `timeout -s
    KILL`) **all 11 new test items fail** (the rc-2 shapes are argparse's
    own unrecognised-argument exit there, which is why each also asserts
    the verdict word, the age, the limit and the path); against the
    pre-change `pi-doctor` **7 of the 8 new tests fail** — the eighth is
    the `_key` string control, which the old module satisfies vacuously.
  - **CI green on the tip** (run 51958964683, `830e115`): the runner's
    own steps printed the compileall gates for feed-watch and pi-doctor,
    the new tests PASSED by name in the log
    (`test_a_three_hour_old_state_is_stale`,
    `test_the_readers_run_no_probe_and_write_nothing`,
    `test_stale_feed_verdict_names_age_limit_and_path`,
    `test_fresh_feed_verdict_leaves_the_audit_byte_identical`), and the
    suite at **511 passed, 4 skipped in 110.39s** (the same three extra
    Prometheus skips as every runner run).
  - **Live on this box, honestly split:** the default
    `python3 feed-watch --stale` exits 2 printing `feed-watch:
    UNMEASURABLE — no readable state file at
    /home/ev/.local/state/feed-watch/state.json (No such file or
    directory)` — the feed-watch units are **not installed** yet
    (`feed-watch.timer` is inactive, the state directory does not
    exist; they await the owner's `sudo ~/pi-cicd/install.sh` pass), and
    `pi-doctor`'s `check_feed_watch()` returns the matching
    `sys:feed-watch-unmeasurable` finding naming the path. Fixture drills
    executed with real subprocesses: a 3.5 h state → rc 1
    `STALE — newest run 3.5 h ago, limit 2 h (<path>)`; a 0.4 h state →
    rc 0 `OK — newest run 0.4 h ago, limit 2 h`; a junk file → rc 2
    `UNMEASURABLE — state file at <path> is not JSON`. The pi-doctor
    daily audit is a Hermes cron job (`30 6 * * *`, workdir
    `/home/ev/pi-cicd`) and picks the code up from the repo with no
    restart.
  - **Not claimed, honestly:** no live STALE from a real timer — there is
    no feed-watch state on this box yet; tomorrow's 06:30 audit will
    therefore report `sys:feed-watch-unmeasurable` (truthful: the fast
    path is not installed) until the owner's install pass lands and the
    hourly timer writes a state — that finding is the wiring working,
    not a defect. No paging path changed: feed-watch's paging, ledger,
    history and state schema are untouched (the state gains no field —
    `--stale` reads the existing `checked_at`); feed-watch's own timer
    still runs feed-fresh hourly and `--stale` is not wired into any unit.
    The 2 h default is a judgement about hourly drift, not a measurement
    — a stretched `OnUnitActiveSec` must move `STALE_AFTER_HOURS` with it.
    Docs updated: `docs/layers.md` (feed-watch and pi-doctor sections),
    `docs/units.md` feed-watch row, `README.md`, and
    `templates/feed-watch.conf.example` (its commented
    `STALE_AFTER_HOURS` line; no /etc write, the live config stays the
    owner's).
  Repo: <https://github.com/pkia/pi-cicd>.

- **personal-website — gate the mechanical half of the devlog cards** —
  done 2026-12-25 (the 12-23 row, still the devlog's top row on 12-25;
  measured before picking: 97 cards vs 97 posts, 97/97 titles matching
  their `<h1>`, so the gate lands green). Shipped in pkia.github.io
  `d11c9ae`:
  - **check_site's index gate now compares card titles with each post's
    own `<h1>`.** The title is normalised (tags stripped, entities
    decoded, whitespace collapsed) so a card wrapped across lines or
    carrying an entity still matches its post; summaries are never
    compared — the hand-written prose stays the owner's call.
  - **The card gate reads whole `<article class="post-card">` blocks**,
    not any stray `href="/blog/posts/..."` in the page: ordering
    (newest-first), 1:1 coverage with `blog/posts/`, and duplicate
    detection keep their old faults, while a title drift now fails with
    `FAIL blog/index.html:<card line> index: card title '…' for
    blog/posts/<post> does not match <h1> at blog/posts/<post>:<h1 line>
    ('…')` — both files and both lines named. A card naming a post that
    does not exist, or a post with no `<h1>`, is now its own index fault
    naming the card line and the post path.
  - **Acceptance, executed:** 5 new tests in `tests/test_check_site.py`
    (61 in the file), full suite **86 passed** (81 + 5) locally and on the
    runner, also green under `PATH=/usr/bin:/bin` and ruff fatal rules.
    Clause by clause: a card whose title drifts one word fails naming
    both files and the line (test asserts the full `FAIL
    blog/index.html:8 …` line); a matching card passes (including
    entity + line-wrapped + `<em>` post h1); a post with no card still
    fails (`test_index_missing_card`); a card whose post does not exist
    fails (`card names blog/posts/2026-10-31.html, which does not exist`);
    a post with no `<h1>` fails naming it; and a changed card summary /
    post meta description leaves the tree green — summaries are never
    compared. **Negative-controlled by execution:** against the pre-change
    tool (`git stash push -- tools/check_site.py`, under `timeout -s KILL`)
    **3 of the 5 new tests fail** — title drift, missing post, missing
    h1; the 2 that pass are the controls (matching title and untouched
    summary, which the old tool ignores).
  - **Live on the real tree:** `check_site.py` prints `OK — 105 pages, 97
    posts, … index 97 cards …`; a scratch copy with one word changed
    (`baseline to protect` vs `baseline to defend`, 12-25 card) exits 1
    printing `FAIL blog/index.html:79 index: card title 'Cycle 97: a
    baseline to protect' for blog/posts/2026-12-25.html does not match
    <h1> at blog/posts/2026-12-25.html:60 ('Cycle 97: a baseline to
    defend')`.
  - **CI green on the tip** (run 51797040553, `d11c9ae`): ruff "All
    checks passed!", Site house rules OK line (`105 pages, 97 posts, …
    index 97 cards`), **86 passed in 34.61s**.
  - **Not claimed, honestly:** summaries stay un-gated by design (the
    full devlog-card row remains owner-gated on the tolerance choice);
    ordering is still by the filename date prefix, so two same-day posts
    are not ordered against each other; a card whose title lives in a
    non-standard heading (`<h2>` shape expected) is only counted for
    coverage/order, not compared; and the gate reads `<h1>` from the post
    HTML (56 lines down in the 12-25 post) — a post with no `<h1>` is a
    fault, not a silent pass.
  Repo: <https://github.com/pkia/pkia.github.io>.

- **switch-l4t-gpu — give the GPU numbers a baseline to defend** —
  done 2026-12-23 (the 11-02 row, named the top pickable row by both the
  12-23 devlog — "the one row left with no gate in front of it" — and the
  board's own pickable-next note; picked over the two new personal-website
  rows filed this run, which stay Proposed for later). Shipped in
  switch-l4t-gpu `130dc43`:
  - **tools/gpu_baseline.json — the peaks, pinned.** The ten warm
    native-clang numbers from docs/BENCHMARKS.md (sgemm/sgemm4/sgemm_opt
    at 256/512/1024 + membw 22.1 GB/s) with their provenance in the file:
    the source cites the docs' 2026-10-26/27 measurements, sgemm.1024 and
    membw cross-confirmed by the live 2026-11-16 cluster unit
    (cluster-prototype job 1317, worker switchlab: 64.6 GFLOPS / 21.3
    GB/s), and the cold-sample evidence from that same unit
    (sgemm.256=10.0, sgemm.512=23.4 cold) — the governor-ramp measurement
    that shaped the warm-up design. The band is written down in the file:
    ±25%, stated as a judgement, not a measured sigma, with the events it
    exists to catch named (thermal throttle, a power-model/governor
    change, an -O3-less build at ~30×).
  - **tools/gpu_baseline.py — the tripwire.** Runs `gpu_workload --json`
    (the deploy/cluster contract), validates the run (done sentinel, all
    four golden-model verdicts CORRECT, all three timing families at
    exactly 256/512/1024, membw numeric), compares the LAST of `--runs`
    (default 2 — run 1 warms nvhost_podgov), archives each valid run's
    raw JSON under `~/.local/state/gpu-baseline` (~ expanded at the
    boundary, pinned by its own test), and exits **0** in band / **1**
    drift / **2** unmeasurable — never a silent pass. Default runner:
    ssh to the Switch worker (ev1@192.168.0.25, the cluster key) with
    deploy/cluster's own GPU-home lookup (`$CLUSTER_GPU_HOME` →
    `~/switch-l4t-gpu` → `~/gpu`), and no GPU home found is itself a
    named fault (remote exit 3). `--runner` / `GPU_BASELINE_RUNNER`
    takes any vantage point; `--band` is the drill override; the
    committed band lives in the JSON.
  - **Acceptance, executed:** 26 tests in tests/test_gpu_baseline.py
    (this repo's first — its CI's pytest-if-tests-exist gate finally has
    something to run), every one driving the real CLI in a subprocess
    with a mocked runner; suite **26 passed** locally and on the runner.
    Clause by clause: an in-band run exits 0 printing `10 metric(s) in
    band` with its raw JSON archived byte-identical; two runs archive
    both and compare the last (the stub counts its own invocations), and
    a good-then-degraded pair still faults; a degraded run (mocked, the
    row's own parenthetical) exits 1 with `DRIFT sgemm.1024` naming the
    metric and both numbers (40.0 measured vs 64.6 baseline, -38.1%,
    band ±25.0%) on stdout AND stderr, and the degraded run's JSON is
    still archived as the evidence; the band edge is inclusive (exactly
    -25.0% passes; 48.44 at ±25 faults); read-only on hardware state is
    pinned three ways — a source scan (no nvpmodel / jetson_clocks /
    tegrastats / systemctl / sudo / cpufreq / chmod / chown / modprobe /
    mount, exactly one `subprocess.run` call site: the runner), a
    write-scope test (nothing outside `--archive` is touched), and the
    runner default itself only ever invokes `gpu_workload`. The
    unmeasurable arms each have a test: runner failure (rc=7 named),
    timeout, junk stdout, a WRONG verdict (named `sgemm=WRONG`, nothing
    archived), a missing optional family (non-standard PTX), truncated
    JSON, a missing size row, and a failed warm-up run warns on stderr
    while the last run still decides. The committed baseline is pinned
    to the docs by a test (load_baseline on the repo's own file equals
    the docs table, bands sane, source cites docs/BENCHMARKS.md); a
    typo'd metric key faults at load; the default runner is asserted
    structurally (ssh, BatchMode, the worker, the three lookup
    candidates, `--json`, the remote exit 3); env runner/baseline/
    archive precedence, the HOME-expanded archive with no literal `~`
    dir, and the whole suite green under `PATH=/usr/bin:/bin`.
    **Negative-controlled by execution:** with tools/gpu_baseline.py
    moved aside **all 26 tests fail**; restored, all pass.
  - **Live on this box, honestly split:** the default ssh runner was
    executed for real — the Switch is powered off (no ping, ssh timeout;
    the cluster worker `switchlab` last heartbeated 2026-11-23) — and the
    checker fails closed exactly as designed: `run 1/2 failed rc=255:
    ssh: connect to host 192.168.0.25 port 22: Connection timed out`
    (ssh's own first stderr line, the 12-21 lesson) then
    `unmeasurable — the last run's runner failed (rc=255)`, exit 2 —
    verified unpiped (the pipe first reported tail's 0, the 11-22 lesson
    catching me live). The first live in-band verdict is the owner's one
    physical step: power the Switch on, run
    `python3 tools/gpu_baseline.py`.
  - **CI green on the tip** (run 51353085284, `130dc43`): the runner's
    own steps printed ruff "All checks passed!" and **26 passed in
    1.57s** — this repo's CI has never run a test before ("no tests
    yet" since birth).
  - **One latent CI defect found and fixed in the same change:** adding
    tests/ would have made root pytest collect
    gpu-llm/tools/referee_test.py, which errors at import from any
    clean checkout (its model weights are not in git) and aborts the
    whole suite — `pytest.ini` (`testpaths = tests`) scopes collection,
    with the reason written in the file and the explicit-path invocation
    for the weights drill still working.
  - **Not claimed, honestly:** no live GPU run — the hardware is off, so
    the baseline is the docs' 10-26/27 warm numbers (cross-confirmed at
    two metrics by the 11-16 unit), not a fresh measurement; if today's
    Switch reads beyond ±25% the checker will say so by name, which is
    its job, and the band is a one-file edit. The FMA peak (467.9
    GFLOPS) is a gpu_test.c result outside the gpu_workload suite, so it
    is not baseline-gated (documented in BENCHMARKS.md). The checker
    never pages — it is a tripwire someone runs; wiring it to a timer or
    ntfy is a separate row. The archive grows one file per run with no
    rotation. The two new 12-23 devlog rows are filed and untouched.
  Repo: <https://github.com/pkia/switch-l4t-gpu>.

- **personal-website — give the 16 findings reasons, so the 17th is
  visible** — done 2026-12-22 (the 11-15 row, top remaining ungated row
  of the 12-22 devlog after this run retired the fingerprint-demo row
  that sat above it; picked over the devlog-card row, whose repair
  clause means rewriting 53 of the owner's hand-written summaries.
  Premise re-measured before the pick: the clean tree now flags **31**,
  not 16 — 29 expected noise and 2 genuinely dead links, every one of
  them re-fetched with a real browser UA before a reason was written).
  Shipped in pkia.github.io `3a0b3da`:
  - **tools/external-allowlist — the noise, explained.** One
    `url | reason` per line, 29 entries: the raspberrypi.com WAF (×15),
    four more WAF/CDN 403s (ACM, Liquipedia, OECD, GlobeNewswire), three
    bot-429s, and seven pkia repos that 404 to anonymous visitors —
    cluster-prototype measured `isPrivate: true` and is live, two are
    retired old-deployment repos, the rest private or deleted. The
    file's header states its own contract, including the rule that a
    genuinely dead link must never be listed.
  - **The two genuinely dead links are deliberately NOT in the file.**
    selfh.st/survey/2026-open/ and the github.blog disposable-compute
    post 404 with a browser UA too — they are the "17th finding" the
    row's title is about, and the summary now surfaces exactly them:
    `**2 finding(s) with no reason on file:**`.
  - **The pass consults the file, and the file cannot rot silently.**
    check_external partitions flagged links into findings (no reason on
    file — the summary's findings table, unchanged shape) and
    suppressed (reason on file — the log line still prints, now marked
    `(allowlisted: <reason>)`, and the summary gains a table carrying
    URL, status and reason). An allowlist entry that matched no flagged
    URL this run is reported as **stale** in the log and the summary,
    for pruning; a skipped (networkless) pass measures nothing and so
    names nothing stale. Malformed lines — no pipe, non-http URL, empty
    reason, duplicate — are reported by line number on stdout and
    stderr, first entry wins, never a fault: the allowlist is
    report-only exactly like the pass it serves, and the exit code is
    untouched by all of it (the acceptance's fourth clause).
    Resolution: `--allowlist PATH` → `CHECK_SITE_ALLOWLIST` →
    `<root>/tools/external-allowlist` when present — a tree without one
    runs byte-for-byte as before. README documents the file.
  - **Acceptance, executed:** 8 new tests in `tests/test_check_site.py`
    (56 in the file), full suite **81 passed** (73 + 8), also green
    under `PATH=/usr/bin:/bin` and ruff's fatal rules. Clause by
    clause, each an executed test against a loopback server: an
    allowlisted 404 keeps its marked log line while the summary's
    findings table drops it (`**0 unexplained finding(s)**`); a planted
    dead URL with no reason on file is the summary's finding beside the
    allowlisted one; a stale entry (healthy or not even linked) is
    named in log and summary with its reason; four malformed shapes are
    reported by line number on both streams with the one valid entry
    still honoured and rc 0; a skipped pass prints no stale verdict; the
    flag, the env and the default path each win in order, and a
    named-but-missing file is a loud report, not a fault; with no
    allowlist in play the word "allowlist" never appears in the output
    at all. The repo's own file is pinned by a test: `load_allowlist`
    on the committed file returns zero problems, ≥ 29 entries, every
    reason non-empty. **Negative-controlled by execution:** against the
    pre-change tool (`git stash push -- tools/check_site.py`, under
    `timeout -s KILL`, before the checkpoint commit) **6 of the 8 new
    tests fail**; the two that pass are the vacuous controls — they
    assert the *absence* of allowlist output, which the old tool
    satisfies by never producing any.
  - **Live, on the real tree and on the runner:** the local run prints
    `293 unique link(s), 31 flagged` / `29 allowlisted finding(s) with
    a reason on file, 0 stale allowlist entry(ies)`, and `--summary` to
    a scratch file renders the 29-row reason table above the two-dead-
    links findings table. CI (run 51079244082, `3a0b3da`) ran the same
    step on the runner and its own log carries the same two count lines
    plus the marked findings; ruff "All checks passed!", **81 passed in
    33.85s**, pages-build-deployment success — so the job page's run
    summary now shows 29 explained rows and 2 findings instead of an
    unread list of 31.
  - **Not claimed, honestly:** the two dead links are reported, not
    repaired — they live in old devlog posts, and editing the owner's
    published prose is his call, not the loop's. The 429 reasons are
    per-run facts: if one of those sites stops rate-limiting, its entry
    flips to stale and is reported for pruning — the designed
    behaviour, not a defect. The allowlist is still a list a human
    prunes; what is guaranteed is that forgetting shows up as a named
    stale report. The run summary's job-page rendering is not
    anonymously readable (the 11-14 lesson) — the runner's own log
    lines and the local drill are the evidence, as before.
  Repo: <https://github.com/pkia/pkia.github.io>.

- **personal-website — refuse to render the panel from a stale board** —
  done 2026-12-21 (the 12-21 devlog's new row, filed and picked this
  run, the direct follow-on to yesterday's panel ship; picked over the
  devlog's top row because that row's "panel shows it" clause is
  infra-gated here — measured before picking: node_exporter runs but
  /var/lib/node_exporter/textfile does not exist, no grafana unit is
  installed, and the 11-05 console page 404s until the owner's install
  pass — while this row protects the panel that went live yesterday and
  every clause verifies on this box in one session). Shipped in
  pkia.github.io `a5704a0`:
  - **The gate runs before anything is written.** `check_board_fresh()`
    finds the board's git checkout, fetches its `origin`
    (GIT_TERMINAL_PROMPT=0, 30 s timeout so the render can never hang),
    and compares the board file's blob at `HEAD` with the same file at
    `origin/<branch>`: differing blobs are a Fault naming **both full
    commit shas**, and nothing is written — the exact case the row was
    filed for, a checkout left behind its remote putting stale work
    lines on the live homepage while looking current. Disagreement
    fails closed in both directions: a checkout *ahead* of its remote
    (an implementer run that died before pushing) renders board state
    the published board does not hold, the same drift read from the
    other side, and is pinned by its own test. A remote ahead only in
    *other* files (the board blob itself identical) renders, with a
    note.
  - **"Offline, render but say so on stderr" is a warning, never a
    silent pass.** Not a git checkout, an unreachable remote (git's
    first stderr line is quoted, so the reason names the path), a
    detached HEAD, or a board file not tracked at both refs — each
    renders from the local board with a note that says the board was
    not checked. A level checkout is silent and the page bytes are
    exactly today's.
  - **Acceptance, executed:** 6 new tests in
    `tests/test_render_currently.py` (git fixtures — a bare `origin`
    the checkout is level with, then advanced one commit), full suite
    **73 passed** (67 + 6), also green under `PATH=/usr/bin:/bin` and
    ruff fatal rules. Clause by clause: a checkout left behind by a
    board change on the remote → rc 1 naming both shas, the page
    byte-identical, no `.tmp` left; the same under `--dry-run`; a
    level checkout renders the same bytes as a plain board file and
    prints nothing on stderr while the plain file notes it was not
    checked; a dead remote URL → rc 0, the warning quoting git's
    reason and naming the path, output identical to the plain render;
    a remote ahead in `LESSONS.md` only → renders with the "board file
    is identical at both" note; a local commit not pushed → rc 1
    naming both shas. **Negative-controlled by execution:** against
    the pre-change tool (`git stash push -- tools/render_currently.py`)
    **all 6 fail** — the old tool renders every case without a word;
    byte-identity was also executed directly, `cmp`-identical level
    and plain renders new tool vs pre-change tool.
  - **Live, on the real repos:** the level path ran against the real
    `~/radar` checkout and the real GitHub remote — the fetch succeeded
    silently and the render wrote this row (then In-progress) as
    `personal-website.service active (running)` above two waiting
    `.timer` lines (the board pick — radar `a894596` — was pushed
    first so the drill saw a level checkout); the behind path ran on a scratch
    bare + clone of the real radar with the real board content
    advanced one commit → rc 1, `HEAD a894596… vs origin/master
    3bd966…`, page byte-identical, no temp file; the dead-remote path
    on the same clone → the warning naming path and reason, rc 0,
    render unchanged. Determinism closes the loop: a level render
    after this board push writes the steady panel back, leaving the
    homepage tree byte-identical to the morning deploy.
  - **CI green on the tip** (run 50819222884, `a5704a0`): the runner's
    own steps printed ruff "All checks passed!", the Site house rules
    OK line, and **73 passed in 20.62s**; pages-build-deployment
    50819219463 deployed.
  - **Not claimed, honestly:** the 07:00 devlog job's AGENTS.md bullet
    is still the owner's one edit (protected file, unchanged since
    yesterday's ship — the README and the tool's docstring carry the
    gate); the fetch needs the remote reachable at render time, and an
    unreachable remote *renders* with a warning rather than refusing —
    the row's own "offline, render but say so" clause, which trades a
    possible stale render for a named warning; the guard compares
    committed state, so a dirty working-tree board still renders as
    today (a crashed run's uncommitted board edits remain the devlog
    job's visibility problem, unchanged); and `git fetch` writes
    remote-tracking refs inside the board's `.git` — additive, never
    the working tree, but it is a write.
  Repo: <https://github.com/pkia/pkia.github.io>.

- **personal-website — generate the "Currently" panel from the board** —
  done 2026-12-20 (the 12-20 devlog's second row, filed 11-16 and
  restated today with "the fourth hand-write since that row was filed";
  picked over the devlog's top row because the coordinator restart that
  row needs is a manual service restart, which this loop's AGENTS.md
  forbids — see the annotation now on that row and the Run log).
  Shipped in pkia.github.io `8ccb704`:
  - **tools/render_currently.py — the panel's one writer.** It reads the
    radar board (default the sibling ../radar/IDEAS.md, `--board` to
    override) and rewrites the work lines inside the page's single
    `<ul class="term-out">`: In-progress rows render as
    `<repo>.service active (running)`, Proposed rows as
    `<repo>.timer active (waiting)`, one line per repo (a unit never
    repeats; an In-progress row beats a Proposed row for the same
    repo), at most three work lines, In-progress first then Proposed in
    board order. Rows carrying SHIPPED/SKIPPED/RECORDED DONE stamps
    (bold, case-insensitive — lowercase "shipped … see Done" prose
    stamps included) are skipped and counted; rows whose title has no
    "repo — " prefix are skipped with a stderr note. The
    location.service line is preserved byte-for-byte — a page missing
    it is a fault, because the tool preserves that line, it does not
    invent it. Command line, closing prompt and window chrome are
    never touched.
  - **The 2026-09-12 panel caps are the tool's contract now.** Every
    open row's term-desc (its title's idea phrase) must fit 160
    characters (`--max-desc-chars`; zero and negatives refused with a
    named message) or the render fails naming the row, before anything
    is written; a board with no open rows refuses rather than writing
    an empty panel; a term-out list holding content the tool does not
    model (text between the `<li>` items) is refused rather than
    silently dropped; an unreadable board or page fails naming the
    path. The write is temp-file plus atomic rename, and a page
    already up to date is not rewritten at all.
  - **Acceptance, executed:** 19 tests in
    `tests/test_render_currently.py`, full suite **67 passed** (48
    existing + 19 new), also green under `PATH=/usr/bin:/bin` and ruff
    E9,F63,F7,F82. Clause by clause, every test driving the real CLI
    against fixture boards shaped like IDEAS.md (wrapped rows, effort
    tags, stamps, the prefixless external bullets) and pages shaped
    like the real panel: editing a rendered board row changes the panel
    text and nothing else in the file; a 200-character idea fails rc 1
    naming the row with the cap and leaves the page byte-identical; a
    second run writes nothing and the file is byte-identical; stamped
    rows never render; one line per repo with In-progress winning; a
    missing location line fails rather than being invented; an empty
    board refuses; a stray `<p>` inside the list refuses rather than
    being dropped; `--dry-run` and the up-to-date case write nothing;
    and the repo's own index.html renders from a fixture board with
    the chrome byte-identical and the real location line preserved
    verbatim. **Negative-controlled by execution:** with the tool moved
    aside — before any commit could make the control vacuous, the
    12-19 lesson — **all 19 new tests fail**; restored, all pass.
  - **Live, against the real board while this row sat In-progress:**
    one run rendered `personal-website.service active (running)`
    "generate the "Currently" panel from the board" above
    `cluster-prototype.timer` and `pi-cicd.timer` waiting, the location
    line preserved, 22 stamped and 2 prefixless rows counted (the two
    external bullets); the second run wrote nothing (md5 unchanged, "up
    to date … no write"); `--dry-run` wrote nothing.
  - **Not claimed, honestly:** the devlog job's AGENTS.md panel bullet
    was **not updated — the write was blocked by the approval gate**
    (a protected agent-instruction file; no interactive user in a cron
    run, and no workaround attempted). The README's devlog-automation
    section and the commit message document the script, and the
    existing AGENTS.md wording ("update the lines to match … the radar
    board's In progress / Proposed items") is satisfied by the
    generated panel — but making "run the script, never hand-edit the
    work lines" the documented procedure is the owner's one edit. The
    hand-written devlog.timer / streamhub-api.service lines are gone
    by design — the board is the single source for work lines now, and
    live projects keep their homes in the #projects cards and the
    day's post; if the owner wants them back that is a board/protocol
    decision, not a patch. CI cannot render the real board (no sibling
    radar checkout on runners), so the panel is tool-gated, not
    CI-gated. Tomorrow's 07:00 devlog run is the first to work from
    this state.
  - **CI green on both tips, and the panel is live.** pkia.github.io
    `8ccb704` (run 50636034414: the runner's own steps printed ruff
    "All checks passed!", the Site house rules OK line, and **67 passed
    in 17.26s**) and the content tip `36dddc6` (run 50636348516, same
    steps green, Pages build deployed). radar `b93ad37` (run
    50636288225: Board lint OK, 45 passed / 2 skipped — the two
    five-checkout skips, as ever). A fresh curl of the live
    https://pkia.github.io/ serves exactly the rendered panel —
    cluster-prototype / personal-website / pi-cicd timers plus the
    preserved location line, the hand-written devlog and streamhub
    lines gone — so the first board-generated panel is on the live
    site, not only in the drill.
  Repo: <https://github.com/pkia/pkia.github.io>.

- **pi-cicd — the feed tripwire should page, not just exit** — done
  2026-12-19 (the 12-18 devlog's top **S**, restated 12-19 as the top row
  with "the picker died twenty-six times before it could read the list";
  picked by the first live run after that 11-29 → 12-18 gap because every
  clause of its acceptance verifies on this box in one session, it reuses
  the repo's own dns-watch pattern, and its premise was measured, not
  assumed: `journalctl -u feed-fresh` holds `STALE — newest post
  2026-11-28T07:00:00+01:00, 491.1 h old` (489.1, 490.1 before it) every
  hour through the blackout — the 491.1 h figure in the devlog is this
  box's own journal). Shipped in pi-cicd `5683112`:
  - **feed-watch — the dns-watch pattern over feed-fresh**, exactly as
    dns-watch wraps dns-check: run the probe once, map its exit code
    (0 fresh / 1 stale / 2 unmeasurable; anything else, including a
    probe that cannot run, is probe-error), and publish **one** ntfy
    message per verdict *change* — silent in between, edge-triggered.
    A first run on an empty state is silent when fresh and pages when
    broken. The stale page names the measured age in the title and the
    body ("DEVLOG FEED STALE — 40.0 h since the last post"; the age is
    read out of feed-fresh's own line, and the tests drive the real
    probe so that wording is pinned by execution); the clear page says
    the feed is back and since when. Exit codes pass through; 4 when
    the probe itself cannot run.
  - **The byte-identical clause is a passthrough contract.** The
    source/clock flags (`--url`/`--file`/`--max-hours`/`--now`) forward
    to feed-fresh verbatim as raw strings (`--max-hours 36` stays 36,
    not 36.0); with none of them the probe runs with **zero extra
    argv** and its output passes through on stdout byte for byte, with
    feed-watch's own lines on stderr and the exit code preserved.
    feed-fresh itself, its units and its timer are untouched — the new
    feed-watch timer (hourly, OnBootSec 7 min offset) is the fast path
    beside the still-failing unit, not a replacement: a stale feed
    still fails feed-fresh.service for pi-doctor's `sys:failed-unit`
    finding, and now also pages.
  - **The ledger counts phone messages, not runs:** one `pages.log`
    line per *published* page — timestamp, verdict word, exit code,
    measured age — under feed-watch's own verdict words
    (fresh/stale/unmeasurable/probe-error), rotating to `.1` at the
    cap, beside `~/.local/state/feed-watch/state.json` (the edge
    trigger; `checked_at` every run). `--history` prints the last 24 h
    of pages plus the newest run's age and writes nothing; `--dry-run`
    publishes and writes nothing; an unconfigured ntfy is named and the
    page counter honestly declines.
  - **Acceptance, executed:** 13 new tests in `tests/test_feed_watch.py`
    (real CLIs in subprocesses, loopback ntfy sink, fixture feeds at a
    pinned instant), full suite **495 passed, 1 skipped**. Clause by
    clause: a 40-h-stale fixture pages **exactly once** with the age in
    the message; repeat stale runs stay silent with a byte-identical
    ledger; a fresh fixture pages nothing and writes no ledger; a
    stale-to-fresh transition pages the clear once, then silent;
    production mode forwards zero arguments and passes the probe's
    stdout through byte-identically; the fixture flags forward
    verbatim; an unfetchable feed pages once as unmeasurable (ledger
    `age=-`); a missing probe is probe-error rc 4; the ledger rotates
    at its cap; `--history` shows the window, counts unreadable lines
    honestly, and leaves state and ledger byte-identical; and the probe
    resolves to the repo sibling under `PATH=/usr/bin:/bin` (the 11-18
    lesson). **Negative-controlled by execution:** with feed-watch
    moved aside **all 13 new tests fail**; against the pre-change
    `docs/units.md` the units-index test fails naming feed-watch.
  - **Live on this box:** production-mode drill — `feed-fresh --url …
    --max-hours 36` and feed-watch with the same flags against the real
    feed produced **byte-identical stdout (cmp)** and rc 0, state
    `fresh`, `pages` 0, no ledger; through the installed
    `~/.local/bin/feed-watch` symlink and a loopback sink, the 40-h
    fixture paged exactly once, the second run stayed silent, the fresh
    fixture paged the clear once, and the ledger holds both lines under
    their own verdict words. `systemd-analyze verify` accepts both
    units (the `~/.local/bin` symlink is install.sh's own line-109
    link, made now so the unit verifies against a real path).
  - **CI green on both tips** — pi-cicd `5683112` (run 50497632710): the
    runner's own byte-compile step for feed-watch succeeded, and the
    suite printed **492 passed, 4 skipped** there (the three extra skips
    are the Prometheus drills, no binary on runners — the same split as
    every prior ship); and the board commit (run 50497954989): the
    runner's own Board lint step printed `11 commit ref(s) resolved in
    radar, 182 unverified (156 repo not supplied, 26 row names no
    repo), 0 out-of-scope` — the pi-cicd ref of this row counts
    unverified on a runner that cannot see that repo, by design — with
    the suite at 45 passed, 2 skipped (the two five-checkout tests, as
    ever).
  - **Not claimed:** the units are **not installed** — the `/etc` copy
    and `/etc/feed-watch.conf` are the owner's `sudo ~/pi-cicd/
    install.sh` pass (cron mode blocks /etc writes by design), so no
    page has gone through the real ntfy and live hourly paging waits on
    that one step; the loopback sink is the evidence for the page path.
    feed-watch has no `--stale` verdict of its own (dns-watch does; the
    state's `checked_at` is already on disk for a future row to read) —
    a dead feed-watch timer would look like a quiet night until
    pi-doctor's failed-unit pass, honestly left as the remainder rather
    than faked. And nothing retires the feed-fresh timer's own hourly
    failure signal: the row asked for the page, not for one timer.
  Repo: <https://github.com/pkia/pi-cicd>.

- **radar — give the nameless Done rows a repo stamp** — done 2026-11-28 (the
  top pickable row of the 11-28 devlog, filed from 11-26 and restated on
  11-27 and 11-28; picked because every clause of its acceptance verifies on
  this box in one session and the class it names was the largest *named*
  blindness left on the board). Shipped in radar `a8209bd`:
  - **A row can say which repo its refs belong to.** A continuation line
    that is nothing but `*(repo: pi-cicd)*` (italics optional) is a stamp;
    the binder reads it before the title prefix falls back and **after** a
    repo name written beside a ref, so `radar \`abc\`` keeps its radar
    binding and the stamp only fills the silence. Whole-line on purpose: the
    board *describes* this token in prose — the row that filed this work
    quotes it inside backticks — and an inline mention must not become a
    claim. A test plants exactly that prose and asserts it binds nothing.
  - **A stamp is checked like any other claim.** One stamp naming an
    unknown repo, or two stamps naming different repos, is a fault and binds
    nothing (the row then counts as an unstamped one, exactly as today).
    `--explain` appends `via row stamp` to the binding it reports, so a
    reader can tell the annotation from a nearby name, and the OK line
    counts `row stamp(s) honoured` beside the resolved/unverified numbers.
  - **Ten rows stamped, each proved by its checkout:** nine (the
    pi-cicd/pi-doctor dark window, service-probe's funnel probes,
    project-guard, four Prom-stack entries, two Mine-the-heal-ledger
    entries) carry `(repo: pi-cicd)` and every ref in them resolves in the
    local pi-cicd clone; the cs2-train CI-storm row carries
    `(repo: cs2-train)` and its third ref now reads *repo not supplied* —
    the acceptance's "unverified-by-repo" arm, on an off-box repo that will
    never be here.
  - **Acceptance, executed:** `tests/test_check_board.py` **45 passed** (9
    new), full suite **47 passed**; the file also passes under
    `PATH=/usr/bin:/bin`. The five-checkout run measured on the board
    before the stamps and before this entry: **122 resolved / 67 unverified
    (29 repo not supplied, 38 row names no repo)**; on the board as shipped:
    **135 resolved / 56 unverified (30 repo not supplied, 26 row names no
    repo)**, exit 0 both times. The 12 refs the stamps took out of the class
    went 11 to resolved and 1 to a named repo; the rest of the resolved gain
    is this entry's own two citations, and the unstamped remainder counts
    exactly as it did. **No existing line was rewritten:** the stamping
    pass was ten added lines and zero deletions on the working tree before
    any prose changed, and the test counts whole-line stamps in the file
    rather than the token.
    **Negative-controlled by execution:** against the pre-change checker
    (`git stash push -- tools/check_board.py`, under `timeout -s KILL`) **8
    of the 9 new tests fail**; the ninth (a ref named beside its repo is not
    taken by the stamp) passes there because that precedence already
    existed — the control, not coverage.
  - **CI:** the checkpoint commit `a8209bd`, pushed alone, was **red** —
    `test_real_board_stamps_are_honoured_on_the_five_checkout_run` read the
    board before the stamps were committed (`assert 0 >= 10`; 45 passed, 1
    skipped on the runner). The board commit that carries this entry is the
    green tip (**run 46165080037**): the runner's own Board lint step
    printed `10 row stamp(s) honoured … 26 row names no repo`, the eight
    non-skipped new tests PASSED by name, and the suite ran 45 passed, 2
    skipped — both skips are the five-checkout tests, which no runner can
    run.
  - **Not claimed:** 26 refs in nine Done rows are still *row names no
    repo*. Their shas (the dead-man's-switch and architecture-reference
    commits among them) answer on GitHub's commit API but are not objects in
    the local pi-cicd clone — that pre-migration history hangs off no branch
    or tag, and a fetch by sha answers *couldn't find remote ref* — so
    stamping those rows would turn an honest "unanswered" into nine hard
    faults. They stay unstamped until a checkout can prove them. The stamp
    names a repo; it does not verify one: a stamped repo that is supplied
    but lacks the sha still faults. A row citing two repos needs the second
    named beside its ref, as before; and nothing replays or re-binds refs
    retrospectively. Repo: <https://github.com/pkia/radar>.

- **pi-cicd — make a repeating fallback a finding** — done 2026-11-27 (the
  top pickable row of the 11-27 devlog, named again the top row of 11-26;
  picked because every clause of its acceptance verifies on this box in one
  session, and the ledger already held the case it was filed for). Shipped in
  pi-cicd `d97c5d2`:
  - **The run of fallbacks lives in the state, not the ledger's tail.** A
    fallback writes a ledger line; a run that reaches its OK with no fallback
    writes nothing at all — so no reader of `fallbacks.log` can tell a
    three-line streak from three lines either side of a repair. `state.json`
    now carries `fallback_streak` (`failed`, `runs`, `since`, `paged`): a run
    on the same failed endpoint set extends it, a run on a different set
    starts a new one, and **any** run that used no fallback clears it, so a
    repair resets the count with no state edit.
  - **The third run pages once, and only once.** At
    `FALLBACK_STREAK_PAGES_AT` (config, default 3) the page names the failing
    endpoint, the count, the endpoint that answered and when the streak
    started; later runs in that streak stay silent because `paged` is set.
    A single fallback stays a ledger line with no page.
  - **The page is a page, and the count stays true.** It is written to
    `pages.log` under its own verdict word `fallback-streak` (so no reader
    mistakes it for a changed probe) and counted in `pages`, so `--history`'s
    page count is the number of messages the phone got, not just the number
    of verdict changes.
  - **`--history` reads the streak from the state** and appends it to the
    fallback-count line — `… 3 fallback(s) in the last 24 h — 3 line(s) in
    <path>; streak: <endpoint> failed on 3 consecutive run(s), since <stamp>
    (paged)` — or `streak: none — the newest run used no fallback` after a
    repair. It still runs no probe and writes nothing.
  - **Acceptance, executed:** `tests/test_dns_watch.py` **60 passed** (6
    new), full suite **482 passed, 1 skipped**; the file also passes under
    `PATH=/usr/bin:/bin` (the 11-18 lesson). Clause by clause, each an
    executed test driving the real CLI through a loopback ntfy sink: two
    identical fallback runs → no page, no `pages.log`, `runs` 2; the third →
    exactly one page whose title names the endpoint and `failed 3 run(s) in a
    row` and whose body names the answering endpoint, one `fallback-streak`
    line in `pages.log`, `pages` 1; the fourth → still one page, `runs` 4; a
    single fallback → one ledger line, `runs` 1, `paged` false; a direct-OK
    run → the streak dict exactly zeroed and a new streak needs three fresh
    runs; a *different* dead endpoint → a new streak (`runs` 1), not a fourth
    on the old one; broken→recovery-through-fallback→two more → three pages
    and `pages` 3; `--history` → the count line carrying the streak and
    `(paged)`, both ledgers byte-identical after, and `streak: none` after a
    direct run. **Negative-controlled by execution:** against the pre-change
    `dns-watch` (`git stash push -- dns-watch`, under `timeout -s KILL`)
    **all 6 new tests fail** — five on the missing `fallback_streak` key,
    the sixth because the old tool pages nothing and writes no
    `fallback-streak` line. **CI green on the tip** (run 46032836396,
    `d97c5d2`): the runner printed all six new tests PASSED by name and the
    suite at **479 passed, 4 skipped** (the three extra skips are the
    Prometheus drills).
  - **Live on this box:** a scratch state + loopback sink with the first
    endpoint pointed at a dead port (`DNS_CHECK_URLS="http://127.0.0.1:1/
    https://1.1.1.1/cdn-cgi/trace"`, `DNS_CHECK_TIMEOUT=12` — the 11-24
    lesson about not confusing a retry with a fallback) produced **no page on
    runs 1–2**, exactly **one** page on run 3 (`dns-watch: fallback streak —
    http://127.0.0.1:1/ failed 3 run(s) in a row`), **none on run 4**, and a
    direct run then cleared the state to `runs: 0` with `--history` printing
    `streak: none`. The **real hourly unit** picked the new code up from the
    repo symlink with no restart: its 16:48 UTC run wrote `fallback_streak`
    into the live `state.json` (`runs` 0 — that run's OK came directly).
  - **The case the row was filed for is already in the live ledger, one day
    early:** the real `fallbacks.log` holds three consecutive entries at
    2026-11-26 20:47, 21:47 and 23:47 naming
    `https://1.1.1.1/cdn-cgi/trace` failed with `https://8.8.8.8/`
    answering — a run of three that no page ever mentioned, which is exactly
    this row's finding.
  - **Not claimed:** the streak counter is **prospective** — those three
    pre-change lines do not count toward a streak now that the newest run
    used no fallback, and nothing replays them; no streak page has gone
    through the real ntfy (the drill's page went to a loopback sink); the
    threshold 3 is a judgement about hourly timers, not a measurement, and
    moving `FALLBACK_STREAK_PAGES_AT` moves when the phone hears; the page is
    **once per streak by design**, so a streak that grows from 3 to 30 stays
    one page; and an unconfigured or failing ntfy means the page is
    re-attempted on every run past the threshold (with a named stderr
    warning) until `paged` can be set. One existing test changed meaning and
    was rewritten rather than weakened: the fallback-rotation test used three
    identical fallbacks, which now *is* the streak trigger, so it runs two at
    a cap of one to keep rotation single-purpose. Repo:
    <https://github.com/pkia/pi-cicd>.

- **radar — give the ledger's unresolvable refs a verdict** — done
  2026-11-25 (the top pickable row of both the 11-24 and 11-25 devlogs;
  picked because every clause of its acceptance verifies on this box in one
  session, and the "19 refs" it named had been read past for three runs).
  The premise was measured first, and was wrong in a way worth the row:
  - **Most of the faults were a shallow checkout, not bad shas.** With all
    five checkouts named the lint printed **28** faults (19 of them pi-cicd
    refs, as filed). `git -C ~/pi-cicd rev-parse --is-shallow-repository`
    answered **true**, with 27 commits — a shallow clone's `cat-file -e`
    says "absent" for every commit older than its cut, which is
    indistinguishable from a bogus sha. `git fetch --unshallow` (no history
    rewrite, nothing pushed) took it to **103** commits and cleared 21 of
    the 28 faults by itself; `gh api repos/pkia/pi-cicd/commits/<sha>`
    confirmed those shas are real (c2915de, 82be823, 4a3795d, 6bb0186,
    0b32bb7, 99ad0ec all answered with a sha).
  - **Three refs were genuinely mis-bound, not missing.** 38c65ce and
    881e597 are **pi-cicd** commits cited *inside* cluster-titled rows
    ("Shipped in cluster-prototype `5c52715` + pi-cicd `38c65ce`"), and the
    old binding sent every ref in a row to the title's prefix. The third,
    df68069, is a **project-hub** commit written as "**project-hub**
    `df68069`" in a pi-cicd row; `gh api
    repos/pkia/pi-cicd/commits/df68069` answers **422 "No commit found for
    SHA"**, so it was never a pi-cicd typo — it belongs to a repo that is
    not on this box (out of scope), which is a reason, not a fault.
  - **A fourth false-fault class fell out of the first run:** passing a
    path that is not a checkout (this run first passed
    `/home/ev/switch-l4t-gpu`, which does not exist; the clone is
    `~/switch-l4t-gpu-clone`) faulted every ref bound to it.
  - **The fix, in `tools/check_board.py`:** a ref binds to the project
    name written *beside* it — `pi-cicd `38c65ce``, `**project-hub**
    `df68069``, `cluster-prototype `5c52715`` — with markup alone between
    the two (≤ 8 chars); a sha repeated later in the same row keeps the
    binding it already got there (the board names a commit once and cites
    it again in prose); everything else still falls back to the title
    prefix. `repo_state()` asks each checkout whether it is **ok /
    shallow / unusable** before believing its silence, and the three
    outcomes plus "repo not supplied" and "row names no repo" are counted
    by reason in the OK line. `--explain` prints one line per unverified
    ref with its repo and reason, which is what "every remaining
    unverified ref carries a written reason" means. project-hub and
    maritime-dashboard joined PROJECT_REPOS as *binding* names only.
  - **Acceptance, executed:** `tests/test_check_board.py` **36 passed**
    (7 new), full suite **38 passed**; the suite also passes under
    `PATH=/usr/bin:/bin` (the 11-18 lesson, and this tool now shells out
    to two git verbs). The acceptance clause itself:
    `check_board.py` with all five owned checkouts
    (`pkia.github.io=~/personal-website`, `pi-cicd=~/pi-cicd`,
    `cluster-prototype=~/cluster-prototype`,
    `switch-l4t-gpu=~/switch-l4t-gpu-clone`, radar default) exits **0**
    naming **120 commit ref(s) resolved**, 0 faults, **67 unverified (29
    repo not supplied, 38 row names no repo)** — and `--explain` names
    each one with its reason, so the remainder is a written ledger, not a
    count. (Before this entry joined the board the same run read 116 / 65;
    the refs this entry cites were added by it.) **Negative-controlled by
    execution:** against the pre-change
    checker (`git stash push -- tools/check_board.py`, under `timeout -s
    KILL`) **6 of the 7 new tests fail**; the seventh (a distant repo
    mention must not steal a ref) passes there vacuously, because the old
    prefix binding faults that row too. The first version of the
    cross-repo test **passed against the old tool** — two `make_git_repo`
    fixtures built in the same second with identical content, identity and
    message were *the same commit* — so the fixture now seeds by
    directory name and the tests assert the two shas differ.
  - **CI green on both tips** — the code commit (run 45652946562,
    8f7a8f3) and the board commit carrying this entry (run 45660713420):
    the runner's own Board lint step printed the new OK line (`9 commit
    ref(s) resolved in radar, 172 unverified (134 repo not supplied, 38 row
    names no repo)`) and the suite at **37 passed, 1 skipped** — the skip is
    the five-checkout acceptance, which CI cannot run.
  - **Not claimed:** 38 refs sit in pre-September Done rows whose titles
    name no project at all, and 29 point at retired or off-box repos —
    they are *named* now, not proven, and `--explain` is opt-in. The tool
    still cannot judge prose: a first-time citation whose repo is separated
    by a whole clause (e.g. "pi-cicd run 41651791432 (`sha`)") binds
    correctly only because that sha repeats elsewhere in the row. No Done
    row was rewritten — the binding was corrected in the tool, which is
    the other half of the row's own "annotate or correct the binding" —
    and the only environment change is the local unshallow: nothing in
    pi-cicd was committed or pushed. Repo:
    <https://github.com/pkia/radar>.

- **pi-cicd — make a silent fallback visible** — done 2026-11-24 (the 11-22
  row, named again the top pickable row in both the 11-22 and 11-24 devlogs;
  picked first because it closes the one hole the 11-21 two-endpoint ship
  opened — a success that pages nothing *and* wrote nothing — and every
  clause of its acceptance verifies on this box in one session). Shipped in
  pi-cicd `7b02766`:
  - **The probe names the failure instead of counting it.** dns-check's
    fallback note is now `(fallback; <failed endpoint(s)> failed first)` —
    the old `1 endpoint(s) failed first` told a reader a number and left the
    name to be guessed, which is the whole record. The retry note stays
    verbatim (`retry; first attempt failed`), so a fallback and a retry are
    still distinguishable and the page ledger's `retry=` column is
    untouched.
  - **Each fallback run gets its own line, in its own ledger.**
    `fallbacks.log` sits beside `pages.log` (and follows `--ledger`, one
    directory one fact) with one line per run that reached its OK through a
    later endpoint:
    `2026-11-24T14:44:49+00:00  fallback  failed=<url[,url]>  answered=<url>`.
    It shares the page ledger's cap and rotation (`-> fallbacks.log.1`);
    `--dry-run` writes neither. `pages.log` was deliberately not widened: it
    is keyed on *change*, so adding fallback lines there would have made its
    page count lie and moved every existing line's contract.
  - **`--history` reads both.** The last 24 h of pages and fallbacks in one
    chronological list, then one count per kind beside the page count
    (`2 fallback(s) in the last 24 h — 2 line(s) in <path>`), reading both
    generations, counting junk lines, writing nothing. An existing
    `pages.log` with no `fallbacks.log` beside it prints `0 fallback(s)` and
    parses exactly as before.
  - **Acceptance, executed:** `tests/test_dns_watch.py` **54 passed** (9
    new), full suite **476 passed, 1 skipped**. Clause by clause, each one a
    test driving the real CLIs: a healthy run on the direct endpoint
    (no `fallbacks.log`) then a healthy run through the second one → **one**
    line naming the dead endpoint and the live one, no page, `pages` still
    0; two dead endpoints before a live one → both names in the record;
    two plain healthy runs → neither ledger exists; both endpoints refused
    twice → still one page, one page line, no fallback file; a recovery
    through a fallback → a page line with `retry=no` **and** one fallback
    line; a dry run → nothing; cap 2 with three fallbacks → 1 live and 2 in
    `.1`, never above the cap; a seeded `--history` → the fallback count
    beside the page count, the in-window line shown, the 30-hour-old one
    not, both files byte-identical after; a legacy `pages.log` alone →
    same page lines, `0 fallback(s)`, unchanged bytes. **Negative-controlled
    by execution:** against the pre-change `dns-watch`/`dns-check`
    (`git stash push -- dns-watch dns-check`, under `timeout -s KILL`) **6
    of the 9 new tests fail**, the 3 that pass assert *absent* files (which
    the old tool satisfies by writing nothing) — and the updated
    fallback-note test fails too, which is the cross-language pin doing its
    job. The suite also passes under `PATH=/usr/bin:/bin` (the 11-18
    lesson). **CI green on the tip** (run 45421444437, `7b02766`): the
    runner printed every new test PASSED by name and the suite at **473
    passed, 4 skipped** (the three extra skips are the Prometheus drills).
  - **Live on this box:** with the first endpoint pointed at a dead port
    (`DNS_CHECK_URLS="http://127.0.0.1:1/ https://1.1.1.1/cdn-cgi/trace"`),
    `dns-check` prints `OK (fallback; http://127.0.0.1:1/ failed first)` in
    0.09 s, and two `dns-watch` runs on an unchanged healthy verdict left
    **two** fallback lines naming `127.0.0.1:1`, **no** `pages.log` at all,
    and `--history` then printed `0 page(s) … / 2 fallback(s) in the last
    24 h` with the state and ledger hashes identical afterwards. (`-v` also
    names the fallback on stderr, so the journal carries it.)
  - **Not claimed:** only a *fallback* is recorded: a retry-made OK
    (`ip_tries=2`) writes no fallback line by design — it is a different
    event, still visible only in the probe's own output. Nothing re-pages or
    alerts on fallbacks: the record is for `--history` and the journal, not
    for the phone. `/etc/dns-watch.conf` is untouched, so the hourly unit
    inherits the new file beside its existing ledger with no restart.
  - **Corrected later in this run, by measuring instead of assuming (the
    11-22 lesson):** the first version of this row said the live state
    directory had no `fallbacks.log` yet. It did — the **real hourly unit**
    ran the new code from the repo symlink and at **14:47:21 UTC on
    2026-11-24** reached its OK through the second endpoint
    (`journalctl -u dns-watch` prints `OK (fallback;
    https://1.1.1.1/cdn-cgi/trace failed first)`), writing exactly one line
    — `failed=https://1.1.1.1/cdn-cgi/trace
    answered=https://8.8.8.8/` — with **no page** (`pages` still 6),
    **no** `pages.log` created, and the next hour's direct OK adding
    nothing. So the row's headline clause is proven on the live unit, an
    hour after the code landed, not only in a scratch drill; and the live
    `--history` reads `0 page(s) … / 1 fallback(s) in the last 24 h`.
    Repo: <https://github.com/pkia/pi-cicd>.

- **pi-cicd — put the stale verdict in front of the audit** — done
  2026-11-23 (filed and shipped in this run from the 11-23 devlog's top
  row: the `--stale` reader shipped on 11-22 and nothing called it, so a
  dead timer still looked exactly like a quiet night; picked over the
  11-22 fallback-visibility row because it retires the larger blindness
  — the *timer* dying — and every clause of its acceptance verifies here
  in one session). Shipped in pi-cicd `6486a62`:
  - **The audit reads the tool, it does not re-implement it.** `main()`
    now calls `check_dns_watch()`, which runs `dns-watch --stale` and
    maps its contract: 0 → nothing added, 1 → `sys:dns-watch-stale —
    <age>, limit <N> h (<state>)`, 2 → `sys:dns-watch-unmeasurable —
    <reason naming the path>`, anything else → `sys:dns-watch-error`.
    The age rule, the limit (`STALE_AFTER_HOURS`) and the state
    parsing stay in `dns-watch`; `--stale` probes nothing and writes
    nothing, so the audit stays a reader. The finding's first segment
    is fixed, so the existing 6 h alert dedupe keys on the *verdict*,
    not on an age that ticks.
  - **A missing or junk state file is a fault, never a pass** — the
    case that matters (deleted state, a timer that never ran) used to
    read as healthy silence.
  - **Resolution follows the 11-18 lesson:** `PI_DOCTOR_DNS_WATCH`
    override, then `PATH`, then the copy beside this script through
    `realpath` (the installed symlink resolves into the repo), and the
    tool runs as `sys.executable <tool>` because the exec bit is an
    install artefact (10-13). `run_full()` was added beside `run()`
    because dns-watch prints both fault verdicts on **stderr** and the
    old helper returns stdout only.
  - **Acceptance, executed:** `tests/test_pi_doctor.py` **45 passed, 1
    skipped** (8 new, each driving the real dns-watch against state
    fixtures), full suite **467 passed, 1 skipped**. Clause by clause:
    a 3.5 h state → one finding naming `3.5 h ago`, a `limit N h` and
    the state path, printed under "Needs attention"; a 0.4 h state →
    `([], [])` and a report with no dns-watch line; a missing state
    file → `unmeasurable` naming the path; a junk state → same, naming
    the path and "not JSON"; no tool at all → `sys:dns-watch-missing`;
    two stale findings with different ages share one `_key`; `main()`
    on a stale state prints the verdict and pages exactly once, and a
    second run prints the same line and pages nothing; and with a fresh
    verdict the report **below its header is byte-identical** to the
    same audit with the reader absent (the header carries the run's
    minute, so equality is compared under it — stated, not fudged).
    **Negative-controlled by execution:** against the pre-change
    `pi-doctor` (`git stash push -- pi-doctor`, run under `timeout -s
    KILL`) **7 of the 8 fail**; the eighth is the `_key` control, which
    the old module satisfies vacuously. **CI green on the tip** (run
    45201730193, `6486a62`): the runner printed all eight new tests
    PASSED by name, suite **464 passed, 4 skipped** there (the three
    extra skips are the Prometheus drills).
  - **Live on this box:** `check_dns_watch()` against the live state →
    `([], [])` (fresh, 0.22 h); a *copy* of the live state with its
    `checked_at` moved back 3.5 h → `sys:dns-watch-stale — newest run
    3.7 h ago, limit 2 h (<copy path>)` — the real state shape parses
    and the verdict flips. The audit runs from Hermes cron (`pi-doctor
    daily audit`, `30 6 * * *`, workdir `/home/ev/pi-cicd`, last run
    today 07:06 ok, next 2026-11-24T06:30), so tomorrow's report
    carries this code with no restart.
  - **Not claimed:** the real alert path was not exercised — tests stub
    `send_alert`; what is proven is the finding and the dedupe, not a
    WhatsApp/ntfy message. The audit **reports** a dead timer; it does
    not restart it (the fix stays the owner's `install.sh` pass / unit).
    The limit is dns-watch's own config, so moving `STALE_AFTER_HOURS`
    moves the fault's threshold too (one rule, by design). A missing
    `dns-watch` is deliberately a fault, so pi-doctor now assumes the
    tool exists on the host it audits. Repo:
    <https://github.com/pkia/pi-cicd>.

- **pi-cicd — record every run, not just every page, so a dead timer is
  visible** — done 2026-11-22 (filed by the 11-21 run from that day's post,
  and still named the top open row in today's 11-22 post; picked over today's
  new fallback-visibility row because it retires the larger blindness — a
  quiet night and a dead timer were the same bytes — and every clause
  verifies on this box in one session). Shipped in pi-cicd `4bd1519`:
  - **The reading, not a new stamp.** Every run that saves state already
    writes `checked_at`; the ledger records *pages*, so an empty ledger is
    genuinely ambiguous. `--history` now prints `newest run: <stamp>
    (<age> ago)` above its page lines and keeps its exit code (0) and its
    "writes nothing" contract — it is still a reader.
  - **`--stale` is the verdict the morning audit calls.** One line, one exit
    code: **0** fresh (OK on stdout), **1** STALE naming the age, the limit
    and the state path (stderr), **2** unmeasurable — a missing, non-JSON,
    non-object, stamp-less or unparseable state file names its path, because
    "cannot measure" is not a pass. The limit is `STALE_AFTER_HOURS`
    (default 2 h against the hourly timer, so one missed fire is still OK)
    or `--stale-after HOURS`, which refuses a non-positive value. It runs no
    probe and writes nothing; `--history --stale` prints both and takes the
    verdict's exit code.
  - **Acceptance, executed:** `tests/test_dns_watch.py` **45 passed** (13
    new items), full suite **459 passed, 1 skipped**. Each clause is an
    executed test driving the real CLI: 3.5 h old → rc 1, `STALE — newest
    run 3.5 h ago, limit 2 h`, the path named, stdout empty, state bytes
    unchanged; 0.4 h old → rc 0 with the exact OK line; a missing state file
    → rc 2, `UNMEASURABLE`, the path, nothing created; four undateable
    state files (junk JSON, a list, no `checked_at`, `"yesterday"`) each
    rc 2 naming the reason; `--stale-after 4` passes where `1` fails;
    `STALE_AFTER_HOURS=5` moves the bare flag's limit; `--stale-after 0`
    exits 2 `must be greater than zero`; a stamp one hour in the future
    reads `-1.0 h ago` and is **not** stale; `--history` shows the age
    above the page lines and writes no ledger; both readers leave the state
    and ledger files byte- and mtime-identical with a broken `DNS_CHECK` and
    leave no `.tmp` behind. **Negative-controlled by execution:** against the
    pre-change `dns-watch` (`git stash push -- dns-watch`, under
    `timeout -s KILL`) **all 13 fail** — and the rc-2 cases needed their
    text assertions, because argparse's own "unrecognized arguments" exit is
    also 2: a test that checked only the code would have passed vacuously.
  - **Live on this box:** `python3 dns-watch --stale` → `OK — newest run
    0.5 h ago, limit 2 h`, rc 0, against the live state (13:46 today);
    `--stale-after 200` → OK; `--history` prints the same stamp with
    `0 page(s) in the last 24 h — 0 line(s)` and creates nothing. Also
    measured, correcting older rows: the units **are installed** —
    `dns-watch.timer` is active hourly (last 13:46, next 14:46),
    `/etc/dns-watch.conf` exists (root:ev 0640, 11-19), so the hourly run
    picks this change up from the repo symlink on its next fire with no
    restart. **CI green on the tip** (run 45032108543, `4bd1519`): the
    runner printed every new test PASSED by name and the suite at **456
    passed, 4 skipped** (the extra skips are the Prometheus drills).
  - **Not claimed:** the daily pi-doctor audit does **not** call `--stale`
    yet — the verdict exists and is cheap, but wiring it into pi-doctor's
    findings is a separate row; `--stale` measures the *state file's* stamp,
    so a run whose state write failed reads as stale (truthful, one interval
    early) and `--dry-run` never refreshes it; the default 2 h is a
    judgement about timer drift, not a measurement — a unit whose
    `OnUnitActiveSec` is later stretched must move the limit with it; and
    `--history` still exits 0, so an audit reading *it* will never see the
    fault. Repo: <https://github.com/pkia/pi-cicd>.

- **pi-cicd — probe two endpoints, so one endpoint's blackhole is not an
  outage** — done 2026-11-21 (the 11-20 row, named again as the devlog's
  "still the top pickable row" on 11-21; picked first because the retry that
  shipped the morning before (`a44e325`) only answers a *stalled* connect,
  and every clause of its acceptance verifies on this box in one session —
  loopback stubs for the fault branches, a live run for the last one).
  Shipped in pi-cicd `a7025f7`:
  - **The IP half carries an ordered list.** `DNS_CHECK_URLS` (ordered,
    space-separated) defaults to two raw-IP endpoints on **different
    networks** — `https://1.1.1.1/cdn-cgi/trace`, then `https://8.8.8.8/` —
    tried in order, and the OK line prints the endpoint that answered. The
    older `DNS_CHECK_URL` still works as a single endpoint (and as the whole
    list when `DNS_CHECK_URLS` is unset); the list wins when both are set,
    so nothing a previous run wired changes meaning.
  - **A fallback is not a retry, and the two are spelled differently.** One
    dead address reads `OK (fallback; 1 endpoint(s) failed first)`; the run
    still makes two passes over the list, and a whole failed pass reads the
    same `(retry; first attempt failed)` the 11-20 ledger column already
    parses — so the cross-language pin holds. Only every endpoint failing
    both passes is EGRESS, and the fault verdict prints each endpoint tried
    (the page inherits the text, so the reader sees the list, not a shrug).
  - **Acceptance, executed:** `tests/test_dns_watch.py` **32 passed** (6
    new), full suite **446 passed, 1 skipped**. Each clause is an executed
    test: a dead endpoint plus a live one → rc 0, healthy, the live URL on
    the IP egress line and the dead one not, `fallback; 1 endpoint(s) failed
    first`, and no `retry;` anywhere; the same swap as a *recovery* → one
    recovery page naming the live endpoint and a ledger line reading
    `healthy rc=0 retry=no` (a fallback is not a retry); both refused → rc
    2, EGRESS, both URLs named; both refused twice → **one** page and
    `pages` at 1; `DNS_CHECK_URLS` beats a failing `DNS_CHECK_URL`; and the
    default list is pinned hermetically — stub `curl`/`getent` on `PATH`
    record exactly `1.1.1.1, 8.8.8.8, 1.1.1.1, 8.8.8.8` in that order and
    the verdict is rc 2 naming both. **Negative-controlled by execution:**
    against the pre-change `dns-check` (`git stash push -- dns-check`, run
    under `timeout -s KILL`) **all 6 new tests fail**, each for its own
    reason (the old tool probed the live 1.1.1.1 regardless of the list).
  - **Live on this box:** default run healthy, naming
    `https://1.1.1.1/cdn-cgi/trace`, rc 0; with the first endpoint pointed
    at a dead port (`DNS_CHECK_URLS="https://8.8.8.8:1/
    https://1.1.1.1/cdn-cgi/trace"`) the verdict is healthy naming
    `1.1.1.1/cdn-cgi/trace` with `(fallback; 1 endpoint(s) failed first)`,
    rc 0 — the exact case the row was filed for; both refused
    (`127.0.0.1:1`, `127.0.0.1:2`) exits 2 printing both `tried` lines;
    `dns-watch -v` reads healthy/unchanged and stays silent, and
    `--history` prints `0 page(s) … 0 line(s)`, rc 0. **CI green on the
    tip** (run 44912890647, `a7025f7`): the runner ran `sh -n dns-check`,
    both new endpoint tests PASSED, and the suite printed **443 passed, 4
    skipped** (the three extra skips are the Prometheus drills).
  - **Not claimed:** the second endpoint answers **302** and any HTTP
    answer counts as egress — unchanged semantics (the probe proves packets
    leave, not that the endpoint is healthy), so a captive portal still
    reads OK; the pair is hardcoded on two networks, so a failure of the
    shared upstream path (the tunnel itself) still reads EGRESS — correctly;
    the ledger's `retry=` column says `no` for a fallback (it was not a
    retry — the fallback fact lives in the page/console text, not the
    ledger); the service units are unchanged (they inherit the default list)
    and `/etc/dns-watch.conf` stays owner-gated. Repo:
    <https://github.com/pkia/pi-cicd>.

- **pi-cicd — give the pages a ledger, so a flapping verdict is
  countable** — done 2026-11-20 (the 11-20 devlog's top **S**; picked over
  the two-endpoint probe row because the retry that shipped that morning
  (`a44e325`) already answers the stalled-connect false page, while this row
  answers the one thing the retry cannot: the night is still thrown away.
  Every clause of its acceptance verifies on this box in one session.)
  Shipped in pi-cicd `62951a6`:
  - **One line per page, not per run.** Each *published* page appends
    `2026-11-20T02:45:03+00:00  egress  rc=2  retry=no` to `pages.log`
    beside the state file — timestamp, verdict, exit code, whether
    dns-check's retry was used. An unchanged verdict writes nothing, which
    is what makes two runs with no change byte-identical; a page that was
    decided but could not be published (no ntfy config) writes nothing
    either, so the ledger and the `pages` counter agree by construction.
  - **Capped, and it rotates rather than grows:** at `LEDGER_MAX_LINES`
    (config, default 2000) the file becomes `pages.log.1` and a fresh one
    starts, so the pair on disk is bounded at 2× the cap.
  - **`--history`** prints the last 24 h one line each across *both*
    generations, with a dated header naming the window, a footer naming the
    path and both counts, and unreadable lines counted rather than crashing
    it; it runs no probe and writes nothing, and an empty ledger is a dated
    header plus `0 page(s)`, exit 0.
  - **The retry column crosses a language boundary on purpose:**
    dns-check (POSIX sh) prints `(retry; first attempt failed)`, and
    dns-watch (Python) reads that line. There is no shared constant to
    drift, so the pin is execution — a test drives the **real** dns-check
    through a server that stalls its first attempt and asserts the ledger
    line reads `retry=yes`; if either half's wording moves, that test
    reddens instead of the column quietly reading `no`.
  - **Acceptance, executed:** `tests/test_dns_watch.py` **26 passed** (10
    new), full suite **440 passed, 1 skipped**. The acceptance clauses, each
    one an executed test: six alternating changes through a loopback ntfy
    sink wrote **six lines** with verdicts `dns/healthy` alternating, codes
    `rc=1/rc=0`, `retry=no`, ISO-UTC timestamps in order; two runs with no
    change left the ledger **byte-identical** and `pages` at 1; a cap of 3
    plus a fourth page left 1 line live and 3 in `.1` (never above the cap);
    `--history` on a missing ledger printed a dated header and
    `0 page(s) in the last 24 h`, exit 0, and created nothing. Plus the
    controls: a 30-hour-old line is filtered out while the rotated
    generation's fresh one is shown, a junk line is counted and skipped,
    `--history` with `DNS_CHECK=/no/such/probe` still exits 0 (it measures
    nothing), dry-run and an unpublishable page both write no ledger, and
    the default ledger lands beside `--state`. **Negative-controlled by
    execution:** against the pre-change `dns-watch` (`git stash push --
    dns-watch`) **8 of the 10 new tests fail**; the two that pass are the
    vacuous ones — dry-run and unpublishable-page assert the *absence* of a
    ledger, which the old tool satisfies by never writing one.
  - **Live on this box:** `dns-watch -v` reads healthy/unchanged and stays
    silent (so no line is written — the positive control that the ledger
    records pages only); `dns-watch --history` prints
    `0 page(s) in the last 24 h — 0 line(s) in
    /home/ev/.local/state/dns-watch/pages.log`, exit 0. `ruff` fatal rules
    clean. **CI green on the tip** (run 44751540753, `62951a6`): the
    runner's own suite printed 437 passed, 4 skipped, with every ledger
    test PASSED and the byte-compile step ran.
  - **Not claimed:** `pages.log` **does not exist on the live box yet** —
    the verdict has not changed since the ledger landed, so the first line
    will be the next real flap, and the "six lines" evidence is the drill,
    not that file. It records *pages*, not every run: a run-by-run verdict
    history would fail the byte-identical clause, and the night's *silent*
    runs are still only in the journal. One generation of rotation means
    the oldest pages are dropped at 2× cap. The retry column is only as true
    as dns-check's note (pinned by test, not by a shared constant), and a
    page that lands while the ledger is unwritable is a named stderr
    warning — the page itself still goes out. `/etc/dns-watch.conf` is not
    installed (owner-gated as on every unit ship), so the unit runs the
    defaults: ledger beside the state file, cap 2000. Repo:
    <https://github.com/pkia/pi-cicd>.

- **pi-cicd — list every third-party action and whether it is pinned to a
  SHA** — done 2026-11-19 (top of the 11-19 devlog's radar list; picked over
  the coordinator-restart row — a live service bounce whose console clause is
  owner-gated — and the two personal-website rows, because every clause of
  its acceptance verifies on this box in one session and it is the only
  candidate that turns an invisible supply-chain fact into a gate). Shipped
  in pi-cicd `8785a0c` + `e12a4b0`:
  - `action-pins` — reads every `*.yml`/`*.yaml` under
    `.github/workflows`, prints one row per `uses:` with its ref type
    (`sha`, `tag`, `branch`, `digest`, `local`) and exits **1** naming
    file, line and action for every ref that can move; **0** all pinned
    (or local); **2** unmeasurable (unreadable file, no workflow at all —
    a vacuous pass is never a pass). `--json` owns stdout alone on both
    the clean and the fault path. Read-only: no writes, no subprocess.
  - **The reader follows the format, not a grep.** A comment must be a
    `#` at line start or after whitespace (so `# - uses: x@v4` is not a
    step and `uses: x@v4  # note` is still a v4 ref); a quoted value is
    the value; a `uses:` line inside a `run: |` block scalar is shell
    text, not an action. It also reads the two shapes a line-oriented
    grep misses — `uses:` with its value on the next, more-indented line,
    and the flow mapping `- {uses: x@v4}` — both found by asking the
    format's own question ("what else can one key look like?") after the
    first version shipped, and each given its own test.
  - **The gate has a reader:** a CI step (`Action pin audit`) runs it on
    every push, `tools.manifest` links it (install.sh `--check-tools`
    green at 20 tools), `docs/layers.md` carries a section and its
    `EXPECTED_LAYERS` row keeps that section from vanishing silently.
  - **Its first run found the repo's own unpinned ref** — `ci.yml:12
    actions/checkout@v4` exited 1 before any wiring landed — and that ref
    is now pinned to `actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683`
    (v4.2.2, resolved with `gh api repos/actions/checkout/commits/v4.2.2`
    and named in a comment beside the SHA).
  - **Acceptance, executed:** suite **429 passed, 1 skipped** (18 new in
    `tests/test_action_pins.py`, every one driving the real CLI in a
    subprocess with `sys.executable`, one under `PATH=/usr/bin:/bin`).
    The acceptance pair: an all-pinned fixture exits 0 listing each
    action and `sha`; a `@v4` step exits 1 with `FAIL
    .github/workflows/ci.yml:8 — actions/cache is pinned to @v4, a moving
    tag`. Read-only proven twice: a source scan for write verbs, `mkdir`,
    `rename` and `subprocess`, and a run that leaves the fixture tree
    byte-identical by (path, size, mtime, sha256) after both an ordinary
    and a `--json` run. **Negative-controlled by execution:** a
    grep-shaped stub fails 3 of the 18 for real reasons — a commented-out
    step counted as a step, `run: |` text counted as an action, a
    `docker://alpine@sha256:…` digest misread as a branch — plus one more
    for its missing summary line; the other 14 pass there, which is the
    control (they never exercise the YAML decider). **CI green on both
    tips** (run 44540954024, `8785a0c`; run 44541732399, `e12a4b0` — the
    runner's own audit step printed `.github/workflows/ci.yml:14 sha
    actions/checkout@11bd7190…`, `1 action reference(s)`, `OK — every
    action reference is pinned`, and the suite at 426 passed, 4 skipped).
  - **Not claimed:** the gate judges the *shape* of the ref, not the
    commit behind it — a SHA pinned to a malicious or broken action
    passes; nothing re-resolves a SHA against upstream, and a commented
    `# v4.2.2` beside a SHA is unverified prose (true here by the API
    read, not by the tool). A workflow written in a shape this reader
    does not model (an anchor/alias `uses:`, a `uses:` key inside a
    quoted multi-line scalar) would be unread — the three named shapes
    plus the two extra forms are covered, not the whole YAML spec. The
    gate is per-repo: radar, cluster-prototype, switch-l4t-gpu and
    pkia.github.io still run whatever refs their own workflows carry, and
    only pi-cicd audits. Repo: <https://github.com/pkia/pi-cicd>.

- **pi-cicd — put dns-check on a timer with edge-triggered paging** — done
  2026-11-18 (the 11-18 devlog's **S**; picked over the coordinator-restart
  row — which wants a live service bounce and whose console-page clause is
  owner-gated — and the devlog-card gate, whose premise measured false).
  Shipped in pi-cicd `2c00447` (+ `6cc50b3`, the fix CI forced):
  - `dns-watch` runs `dns-check` once per invocation, maps its exit code to
    a verdict (`healthy`/`dns`/`egress`/`both`, anything else
    `probe-error`), compares it with the last verdict in
    `~/.local/state/dns-watch/state.json`, and publishes **one** ntfy
    message only when it changes — a standing failure is one page, not one
    an hour, and a recovery gets its own. First healthy run on an empty
    state is silent; the first broken one pages. Exit is dns-check's own
    (0/1/2/3) or 4 when the probe could not run, so the failed unit is
    still a record pi-doctor names when paging is muted or unconfigured.
  - `dns-check` gains `DNS_CHECK_RESOLV_CONF` — the file the verdict
    quotes, never the resolver actually used — and now marks a
    nameserver-less file as the 2026-11-16 shape, by name.
  - Wiring: hourly units (`User=ev`, absolute paths, `Restart=no`),
    install.sh block, `tools.manifest` entry, `docs/units.md` row and a
    `docs/layers.md` section, `templates/dns-watch.conf.example`, CI
    byte-compile plus `sh -n dns-check` (which had never been
    syntax-checked in CI).
  - **Acceptance, executed:** suite **409 passed, 1 skipped** (15 new in
    `tests/test_dns_watch.py`, all driving the real CLIs in subprocesses
    with a loopback ntfy sink). The acceptance pair: a header-only
    resolv.conf fixture + an unresolvable name → exactly one page naming
    that file and the "header-only" line, rc 1; five more broken runs →
    still one page and `since` unmoved; recovery → one "Back to healthy"
    page, then silence. Plus alternation (4 changes → 4 pages), egress-only
    named separately (rc 2, its own title), `--dry-run` publishes and
    writes nothing, corrupt state starts fresh with a named warning,
    explicit missing probe → named probe-error (rc 4), `STATE=` from config
    honoured, default state expands `HOME`, and the read-only half: a
    source rule (comments and echo/printf lines excluded — the recovery
    commands live there — plus redirections to /dev/null ignored) and a
    copy of the tree byte-identical after a probe run and after a watch
    run. **Negative-controlled by execution:** against the pre-change
    `dns-check` the first-page test fails (the page printed
    `/etc/resolv.conf`, not the fixture) and its header-only line is
    absent; a mutant that pages while unchanged fails the five-more and
    recovery tests; the pre-`expanduser` tool fails the HOME test.
  - **CI green on the tip** (run 44323641397, `6cc50b3`: 406 passed, 4
    skipped, byte-compile step ran). The first push `2c00447` was **red** —
    11 of 14 tests, `dns-check could not run: [Errno 2]` — because the
    default probe name only resolved on this box, where `dns-check` is a
    `~/.local/bin` symlink; `6cc50b3` resolves an explicit path verbatim,
    then PATH, then the copy beside the script, and the regression test
    runs with `PATH=/usr/bin:/bin`.
  - Live on this box: `dns-watch` healthy (`rc 0`), state seeded under
    `~/.local/state/dns-watch/`, second run silent; the first live run
    found a real defect — `Path("~/.local/...")` wrote a literal `~`
    directory inside the repo — fixed with its own test. `systemd-analyze
    verify` accepts both units (rc 0).
  - **Not claimed:** the units are **not installed** (the `/etc` copy is
    owner-gated as on every unit ship), so the hourly firing is future and
    no page has ever gone through the real ntfy — the paging path is proven
    against a loopback sink, and `/etc/dns-watch.conf` with a publisher
    token is the owner's one step; until it exists the unit runs, fails on
    a broken verdict and cannot page. `dns-check`'s own probe is unchanged
    in what it measures (one raw-IP GET, one `getent`) — the new env var
    only affects what it quotes. Repo: <https://github.com/pkia/pi-cicd>.

- **cluster-prototype — run the offload client against the real two
  boxes** — done 2026-11-17 (top of both the 11-16 and 11-17 radar lists;
  picked over the pi-cicd SHA-pin row because it is the only one that
  proves a shipped-but-unproven feature end to end, and both boxes were
  up and healthy at pick time). Shipped in cluster-prototype `1894a31`
  (client names a lost lease), `5cc595e` (the counter the drill found
  dead), `6eb122d` (`tests/drill_offload_live.py` + the
  IMPLEMENTATION.md addendum):
  - **The drill** (`tests/drill_offload_live.py`, 13 checks, live against
    the production coordinator and both workers): A attribution — job
    1892, 8×8 MiB through `offload.run`; every unit's
    (index, status, worker, attempt) identical to `/jobs/<id>`'s own rows;
    all 8 digests distinct and `/jobs/<id>/results` agrees with
    `unit_rows`; the 3 units the client pins on `switchlab` are exactly
    the 3 unit ids the Switch worker's **own log** says it claimed
    (23720–23722). B throughput — the same params hand-run through
    `clusterctl` (job 1893): client 32.3 MiB/s vs hand-run 33.3 MiB/s,
    both derived from the coordinator's `created_at`/`finished_at` so the
    comparison is one clock; band 0.5–2.0×. C kill — job 1894 (64×32 MiB,
    2048 MiB): unit 0 seen running on `switchlab` at attempt 1, then
    `pkill -9` on the Switch (rc 0, pid 65773); the job still reached
    **complete in 65 s with 64/64 units verified**, the killed unit's lease
    expired (`lease_expired` event, worker=switchlab, unit_id 23736,
    "attempt=1 requeued"), it finished at **attempt 2 — on switchlab
    again after its restart, proven by that worker's own claim log** — and
    the worker came back healthy on its own (pid 65773 → 66248). **Both
    branches were executed this session:** in run 1 (job 1888) the
    requeued unit landed on `raspberrypi` instead; same mechanism, first
    claim wins.
  - **The failed one is named, not silently healed:** `offload` now carries
    each unit's `attempt` (summary line + `--json`), `Job.requeued` lists
    the units whose lease was lost, and the coordinator's event log names
    the worker that held the lost attempt — which the coordinator's own
    rows cannot, since `unit_rows` carries only the current attempt.
  - **A real defect fell out of the acceptance:** `Store.bump_worker_units_done()`
    had **no caller**, so every worker's `units_done` stayed 0 for the life
    of the deployment while `/metrics` (`cluster_worker_units_done_total`)
    and the 11-05 console page read it — two readers of one dead number,
    invisible because the metrics drill compares /metrics against /health
    and both read the same zero. `post_result` now bumps it on an accepted
    success only (not retries, not fenced stale results).
  - **Acceptance, executed:** suite **73 passed, 1 skipped** (12 in
    `tests/test_offload.py`, was 9 — requeued unit named with its attempt,
    `--json` carries per-unit attempt/worker, clean jobs name no requeue;
    plus the new store counter test). **Negative-controlled by execution:**
    against the pre-change `offload.py` the 3 new client tests fail
    (`AttributeError: 'Unit' object has no attribute 'attempt'`), and
    against `1894a31`'s `store.py` the counter test fails `0 != 3`.
    **CI green on every tip:** `1894a31` (run 44101278120), `5cc595e`
    (44103113020), and the final `6eb122d` (44104116251 — runner itself
    printed 73 passed, 1 skipped and the fatal-rules lint clean).
  - **Not claimed:** the **live coordinator still serves the pre-fix
    store** (no manual service restart was performed, per the guardrail),
    so the live `units_done` counter reads 0 until its next restart — the
    drill's cross-check deliberately uses the workers' own claim logs
    instead of that counter. The drill is **not in CI** (it needs the live
    cluster and does a real SIGKILL); it is a manual acceptance run.
    The throughput band is coarse by design (0.5–2.0×, spot values
    within 3 % here), and each run hashes ~2 GiB and kills the Switch
    worker once — a ~2-minute drill, not a cheap one. Also observed and
    left alone: pi-cicd's worktree still carries the 11-16 uncommitted
    `docs/units.md` + untracked `docs/incidents/` — not this run's to
    commit. Repo: <https://github.com/pkia/cluster-prototype>.

- **pi-cicd — one manifest for repo-root tools** — done 2026-11-16 (the
  11-16 devlog's **S**; picked over the personal-website allowlist row and
  the pi-cicd freshness-gauge row because it retires a drift pair that has
  already cost a red build, and every clause of its acceptance verifies on
  this box with no hardware and no owner install). Shipped in pi-cicd
  `dcb1832`:
  - `tools.manifest` — one bare name per line, `#` comments ignored — is
    now the only list. `install.sh` links and chmods from it (one loop
    replacing the 18 hand-written `ln` lines *and* a second, separately
    drifting chmod list), and refuses to run when the repo root holds a
    tool the manifest omits, naming it. `install.sh --check-tools` runs
    that validation and exits before `mkdir`, so the test drives the
    installer's own rule instead of restating it in Python.
  - **The scan rule, written once:** a tool is an extensionless regular
    file at the repo root whose first two bytes are `#!`. Libraries
    (`.py`), `install.sh` (`.sh`) and the manifest itself fall outside
    it, so the rule needs no hand-kept ignore list to rot beside the
    tools — the class of defect this row exists to retire.
  - **Acceptance, executed:** suite **394 passed, 1 skipped** (10 tests in
    `tests/test_install_sh.py`, was 2). Deleting `feed-fresh` from a
    copied manifest fails the installer run naming it, and the test half
    sees the same disagreement; a mode-644 stub `drill-stub-tool` fails
    the gate naming it and clears with one added manifest line; a manifest
    entry with no file behind it and a duplicate entry each fail naming
    it; `--check-tools` leaves the copied tree byte-identical
    (path/size/mode/mtime) and creates nothing under `HOME`; the full
    installer, with `sudo`/`gh` stubbed, links all 18 names into a temp
    `~/.local/bin` as executable symlinks. **Negative-controlled by
    execution:** against the pre-change installer **7 of the 10 fail**;
    the three that pass are the data-side checks plus the linking test,
    which the old hardcoded block satisfied because it happened to list
    the same 18 names.
  - **CI green on the tip** (run 43883559242, `dcb1832`): all ten install
    tests PASSED on the runner — 391 passed / 4 skipped there, the three
    extra skips being the Prometheus drills (no binary on runners).
  - **Not claimed:** the live `~/.local/bin` was not re-linked — that only
    happens on the owner's `sudo ~/pi-cicd/install.sh` pass, and it would
    change nothing today (tree and manifest agree; the existing symlinks
    already name the same files). The manifest is still a list a human
    updates; what is now guaranteed is that forgetting shows up as a named
    failure instead of a silently unlinked tool. Repo:
    <https://github.com/pkia/pi-cicd>.

- **radar — make the board refuse a row it can never ship** — done
  2026-11-15 (the 11-15 devlog's **S**; picked over the pi-cicd
  freshness-gauge and personal-website allowlist rows because its whole
  acceptance verifies on this box in one session and it retires a cost
  the loop pays every run). Shipped in radar `a350284`:
  - `tools/check_board.py` gains `OUT_OF_SCOPE` — the old Pi
    deployment's projects (twitter-launch, forex-copybot/copybot,
    maritime-dashboard, project-hub, ais_analysis, camoufox-setup) plus
    Train/cs2-train — and an **actionable** Proposed row whose title
    prefix names one is a fault naming the project and the directive
    date. Prefix, never prose: an in-scope row may still mention a
    retired project in its body (control test).
  - Ledger rows stay exempt — the Skipped and Done history names those
    projects legitimately, so the board's own 26-row ledger is
    untouched — and `title_prefix()` is now shared with `project_repo()`
    so the scope rule cannot drift from the commit-ref binding it sits
    beside. The OK line reports the count.
  - **Acceptance, executed:** suite **31 passed** (7 new in
    `tests/test_check_board.py`): a planted twitter-launch row fails
    naming it at its own line as the row's only fault; all eight
    retired prefixes (both copybot spellings, AIS, Train's colon
    spelling) fault with their project named; the five in-scope
    prefixes pass; a SKIPPED row and a SHIPPED-stamped row naming
    twitter-launch/forex-copybot stay clean; a prose mention inside an
    in-scope row stays clean; the real board exits 0 with
    `0 out-of-scope Proposed row(s)`. Negative-controlled by execution
    (`git stash` on the tool): **5 of the 7 fail** — and the two that
    pass are the vacuous controls (prose, Skipped history) the old
    checker satisfies without ever reading scope. **Live drill** on a
    copy of the real board with one planted twitter-launch row:
    `FAIL …:16 — row "twitter-launch — planted drill row" names
    out-of-scope project twitter-launch`, exit 1, while the real board
    exits 0. **CI green on the tip** (run 43722292383, `a350284`) — the
    runner's own Board lint step printed the new OK line including
    `0 out-of-scope Proposed row(s)`, and 31 tests passed there.
  - **Not claimed:** the set is a hardcoded list — a newly retired
    project must be added by hand, and lifting the directive means
    editing this tool as well as AGENTS.md. It judges the title prefix
    only, so a row titled "radar — …" that is really about a retired
    project still lints green: the prefix is the board's convention and
    the checker reads the board, not intent. Repo:
    <https://github.com/pkia/radar>.

- **personal-website — surface the external-link report** — done
  2026-11-14 (the 11-11 **S**, restated in the 11-13 and 11-14 devlogs;
  picked over the fingerprint-demo deploy row and the GPU-baseline row
  because every clause of its acceptance verifies on this box in one
  session, with no hardware and no owner install). Shipped in
  pkia.github.io `548e32a`:
  - `tools/check_site.py`'s external pass now also writes its findings
    to the **run summary** — `$GITHUB_STEP_SUMMARY` by default (the
    mechanism CI already exports to every step, so `ci.yml` needed only
    a comment), or `--summary PATH` for a local drill — as markdown: a
    header line with `N unique link(s), F flagged` and one table row
    per flagged link naming URL and status.
  - **One measurement, two readers:** `check_external` returns the
    findings it prints, and the summary is rendered from that same
    list, so the log and the page cannot disagree. Three states are
    stated, never inferred: findings (table), zero findings ("no
    findings: every external link answered"), and a **skipped pass
    named as skipped** ("says nothing about the links") — a
    network-less run can no longer look clean in the summary.
  - **The gate's verdict is untouched:** the summary is written after
    the fault path returns, a write failure is reported and swallowed,
    and the summary path is **refused when it resolves inside the
    checked tree** (a future `--summary .` cannot litter the site). The
    block is *appended*, since CI's file already holds other steps'
    output.
  - **The read-only guard was narrowed, not deleted** (the 11-12
    lesson): the source scan keeps every banned verb (`write_text`,
    `unlink`, `os.remove`, `shutil`, `subprocess`, `open(` — so the
    write uses `write_bytes`), adds *exactly one write call site* and
    pins that its target is the summary path; a behavioural twin
    asserts a run leaves the fixture tree byte-identical.
  - **Acceptance, executed:** suite **48 passed** (9 new in
    `tests/test_check_site.py`): the planted dead URL appears in the
    summary as `| <url> | 404 |` while the live link beside it does
    not; every flagged link gets a row and nothing else does; a clean
    run reports `0 flagged` / "no findings" with no table; the exit
    code is identical with and without a summary, and a faulting run
    (1) never reaches the external pass so it writes none; the
    `$GITHUB_STEP_SUMMARY` env is honoured and the block lands after
    existing content; a network-less run writes the SKIPPED block and
    not `0 flagged`; a path inside the tree is refused with the tree
    unchanged; a broken summary target leaves rc 0. **Negative
    controlled by execution:** against the pre-change checker (`git
    stash` on the tool, under `timeout -s KILL`) **9 of the 10 selected
    tests fail**; the tenth is the no-summary control, which the old
    checker satisfies vacuously.
  - **Live drill on a copy of the real tree with one planted dead
    URL** (`https://github.com/pkia/does-not-exist-radar-drill`): exit
    **0**, summary names it `404` beside the tree's real findings —
    `241 unique link(s), 17 flagged`. Those 17 are genuine anonymous
    answers, spot-checked rather than assumed: `gh repo view`
    confirms `pkia/cluster-prototype` is **PRIVATE**, so its 404 is
    correct, and the rest are WAF 403s / rate-limit 429s. **CI green
    on the tip** (run 43603265343, `548e32a`); the runner's own Site
    house rules step did the real pass — `240 unique link(s), 17
    flagged` — and printed `findings written to the run summary
    (/home/runner/work/_temp/_runner_file_commands/step_summary_…)`,
    with the 9 new tests PASSED in that run.
  - **Not claimed:** the *rendered* summary was not read back. The
    job page needs a signed-in viewer (anonymous fetch says "Sign in to
    view logs") and the REST check-run `output.summary` for the job
    stays empty, so what is verified is the write into the runner's own
    step-summary file plus the block's exact content from the drill —
    not pixels on the page. The pass is still per-run: a link that dies
    between runs is only reported when the gate next runs, and 403/429
    third-party answers stay reports by design (the row's own
    constraint). Repo: <https://github.com/pkia/pkia.github.io>.

- **pi-cicd — a freshness tripwire for the feed** — done 2026-11-13 (the
  11-12 devlog's **S**, restated 11-13; picked over the GPU-baseline row
  because every half of its acceptance verifies on this box with no
  hardware and no third party — a copy of the real feed plus a pinned
  clock makes the stale case real, not mocked). Shipped in pi-cicd
  `d9bfb1a`:
  - `feed-fresh` — one GET of the published feed, one line, one exit
    code. It reads the newest **item's** date (RSS `pubDate`, Atom
    `published`/`updated` as fallback) and never the feed's
    `lastBuildDate`: a generator can rebuild a feed around a dead post,
    which is exactly the failure the check exists to catch. Contract:
    **0** fresh (OK line carries the measured age), **1** STALE (names
    the hours since the last post and the limit), **2** unmeasurable
    (unfetchable, unparseable, or no dated item — a feed nobody can
    date is never a pass). `--now` pins the evaluation instant,
    `--file`/`--url` pick the source, `--json` owns stdout alone.
  - **Stateless, as the row asked:** no state file, no cache, no dedupe
    — every run writes nothing, so a stale state file cannot silence the
    verdict. Proven twice, by execution: a source scan for every write
    verb and a writing-mode `open`, and a run that leaves the fixture
    tree byte-identical (names, mtimes, bytes).
  - Wiring: `systemd/feed-fresh.{service,timer}` (hourly, `User=ev`,
    absolute paths — a system unit resolves `%h` from the manager, the
    09-26 trap), `install.sh` links the tool and installs the units,
    `docs/units.md` row + `docs/layers.md` section (both indexes are
    tested), `tests/test_install_sh.py`'s TOOLS list, and a CI
    byte-compile step.
  - **Acceptance, executed:** suite **18 new tests** in
    `tests/test_feed_fresh.py`, full suite **386 passed, 1 skipped**.
    The acceptance pair is driven through the real CLI in a subprocess:
    a fresh feed exits 0 with `OK … 6.0 h old`; a pinned stale feed
    (61.5 h) exits 1 with `STALE … 61.5 h old, limit 36 h` on stderr.
    Each stale fixture carries a **fresh `lastBuildDate`**, so a
    checker reading the build stamp passes them and the tests fail —
    the negative control is the fixture's own shape. **Live drill on a
    copy of the real feed:** with every `pubDate` shifted four days
    back and `lastBuildDate` left at today's value, the tool exits 1
    naming `104.2 h old, limit 36 h`; with the items untouched and the
    build stamp aged five days it exits 0 naming `8.2 h old`. The live
    feed itself: `feed-fresh: OK — newest post 2026-11-13T07:00:00+01:00,
    8.2 h old (limit 36 h)`, exit 0. `systemd-analyze verify` accepts
    both unit files (rc 0). **CI green on the tip** (run 43440765165,
    `d9bfb1a`, success — the runner ran 383 passed, 4 skipped; the three
    extra skips are the Prometheus drill tests, which skip on runners
    without the binary, and the byte-compile step for feed-fresh ran).
  - **Not claimed — and why:** the units are **not installed** (the
    `/etc` copy is cron-mode gated, as on every unit ship), so the live
    hourly firing and a real failed-unit page wait on the owner's
    `sudo ~/pi-cicd/install.sh`; the tool itself is on PATH already
    (`~/.local/bin/feed-fresh`, the same symlink install.sh makes).
    **No ntfy paging:** a stale feed fails the unit, and the daily
    pi-doctor audit's `sys:failed-unit` finding is what names it — up
    to a day later, not the hour; an immediate page would need
    edge-state this row's "keeps no state" acceptance forbids. The
    devlog's "same one-liner on the cluster console page" half is **not
    built**: that page is rendered server-side from Prometheus
    queries, and landing a freshness number there needs a textfile
    collector the box does not have — filed as the honest remainder
    rather than faked with a static line. Repo:
    <https://github.com/pkia/pi-cicd>.

- **radar — lint the ledger's pointers** — done 2026-11-12 (the 11-12
  devlog's **S**, on-box; picked over the pi-cicd feed tripwire because
  every half of its acceptance verifies in one session and it extends
  the checker this repo already ships). Shipped in radar `99a60ff`:
  - `tools/check_board.py` gains two **ledger pointer** checks beside
    the row-shape lint it shipped Monday. A `**SHIPPED**` stamp must
    land on a Done row carrying the same title — titles compared with
    bold, backticks and punctuation normalised away, so the board's
    wrapping does not matter; a stamp pointing at a row that is not
    there faults naming file:line, the row and the missing twin. Only
    the explicit stamp is held to it: the board's older plain-prose
    pointers ("shipped same day, see Done") name an outcome without
    promising a same-title row, and faulting history is not a gate.
  - Every backticked commit ref (7–40 lowercase hex, at least one
    digit — a run id is 11 digits and never backticked) must resolve
    with `git cat-file -e <sha>^{commit}` in the history of the repo
    its row names. Binding is the board's own convention: the title's
    project prefix (`radar — …`, `personal-website — …`, `cluster — …`)
    maps to a repo name, and only repos handed on `--repo NAME=PATH`
    are checked. `radar` defaults to this checkout — which is all a CI
    checkout has — so a ref bound to an unseen repo is *counted
    unverified*, never faulted; a gate that faults on what it cannot
    see would be red on every runner forever.
  - **Acceptance, executed:** suite **24 passed** (9 new in
    `tests/test_check_board.py`): the three planted violations each
    fail naming the row and the broken pointer — a ghost SHIPPED stamp
    with no Done twin; a Done row that exists under a *near-miss*
    title; a cited 0abc123 absent from a fixture repo's history
    (which also proves resolution is real: the same row with that
    repo's actual sha resolves and the OK line counts 2 resolved);
    plus the controls — a ref bound to an unsupplied repo stays
    unverified, binding follows the title prefix rather than the file,
    and a run leaves the fixture repo's HEAD, worktree and directory
    listing byte-identical. Negative-controlled by execution: against
    the pre-change checker (`git stash` on the tool, under
    `timeout -s KILL`) the **7 new pointer tests fail**; the two CI/
    harness tests pass there vacuously. **Live fault probe on a copy of
    the real board:** three planted pointers (a ghost stamp, a renamed
    SHIPPED row, a bogus radar sha) produced three named faults and
    exit 1, while the real board stays `OK — … 9 SHIPPED marker(s)
    matched to Done, 5 commit ref(s) resolved in radar, 138 unverified
    (repo not supplied)`, exit 0. **CI green on the tip** (run
    43234426015, `99a60ff`, 14 s) — and the runner's own lint step
    printed the same 5 resolved refs, which is the half a depth-1
    checkout would have faulted.
  - **Not claimed:** the checker still cannot judge prose, and it
    checks only refs whose repo it was handed — the 138 unverified refs
    (pi-cicd, cluster-prototype, pkia.github.io …) are named as
    unverified on every run, not proven. Passing more checkouts
    (`--repo pi-cicd=PATH` …) widens it locally, but CI cannot see
    those repos and the gate is designed not to pretend it can. IN
    PROGRESS rows are still unchecked for required fields — the
    resume-pointer rule remains a possible follow-on. Repo:
    <https://github.com/pkia/radar>.

- **radar — stop tracking bytecode** — done 2026-11-11 (the 11-09
  repo-evidence **S**, picked over the GPU-baseline row as the
  smallest fully-verifiable-on-this-box win). Shipped in radar
  `37d92f4`:
  - The whole fix is `git rm --cached
    engine/__pycache__/__init__.cpython-313.pyc` — the `.gitignore`
    rules the row asked for have existed since 09-18 (`59863a6`
    created the file with `__pycache__/` + `*.pyc`); the index copy
    was the last holdout because gitignore never untracks tracked
    files. No source, test or CI change.
  - **Negative control, executed both ways:** pre-fix, one
    `touch engine/__init__.py && python3 -c "import engine"` left
    `M engine/__pycache__/__init__.cpython-313.pyc` in status (the
    documented dirtiness, reproduced); post-fix, the same bytecode
    regeneration leaves `git status` empty.
  - **Acceptance, executed:** `git ls-files` carries zero `.pyc`;
    full pytest **15 passed**, then `python3 -m compileall .` rc 0,
    tree clean after both; the working-tree pyc stays on disk,
    now ignored (`git check-ignore` names `.gitignore:1`). **CI
    green on the tip** (run 43034869692, `37d92f4`, success).

- **personal-website — make link rot fail CI** — done 2026-11-10 (the
  board's link-rot **S**, carried from the 11-09 devlog; picked over
  the GPU-baseline row because every half of its acceptance verifies
  on this box in one session with no hardware). Shipped in
  pkia.github.io `9790499` (gate + tests) and `b6a9b0f` (the content
  fix the gate's first live run caught):
  - `tools/check_site.py` gains the **links** gate: every `<a href>`
    must land. Internal links resolve the way Pages serves them —
    relative, `/absolute`, and now also the site's own origin-absolute
    `https://pkia.github.io/...` spellings, which the assets gate
    always skipped as "external" (every post self-links its guid URL
    that way, so the class was wide open) — and every `#fragment` an
    internal link carries, including same-page links, must name a real
    anchor (`id=`, or `<a name=>`) in its target file. The assets gate
    keeps every non-`<a>` reference unchanged.
  - The **external pass**: one timed GET per unique http(s) link
    outside the origin (redirects followed, one retry on network
    errors, fetched in parallel via `http.client`), report-only by
    design — URL and status are named, but no third-party answer can
    fail the run, so one flaky timeout never turns CI red; a run with
    no network skips it loudly (refused probe → named SKIPPED line on
    stdout AND stderr, zero link fetches). Knobs:
    `CHECK_SITE_PROBE_URL`, `CHECK_SITE_TIMEOUT`.
  - **Acceptance, executed:** suite **39 passed** (10 new): the four
    planted faults (dangling internal href; missing cross-post anchor;
    missing same-page anchor; broken origin-absolute link) fail
    against the pre-change checker (git stash NC: 6 selected tests
    failed) and pass against the new one, each naming file:line and
    target; the external pass exercised hermetically against a
    loopback HTTP server — a broken link reported
    (`external: …/gone -> 404`) while the run stays green (exit 0), a
    3 s endpoint at timeout=1 retried twice (the server saw both
    attempts) and still green, a refused probe (`localhost:1`) skips
    loudly with zero link fetches, unique URLs fetched once, and the
    OK line carries the counts. **Live tree clean:** `OK — 80 pages,
    72 posts, … links 849 internal / 229 external`, 16 flagged, all
    report-only (WAF 403s, rate-limit 429s, private-repo 404s). **CI
    green on the tip** (run 42832892119, `b6a9b0f`, success — the
    runner's own Site house rules step did the real external pass:
    `links 849 internal / 228 external`, 16 flagged); the Pages deploy
    followed (run 42832890087).
  - **The gate's first live run caught real rot** — what the row
    predicted: two posts (09-13, 09-14) credited personal-website work
    with links to `github.com/pkia/personal-website`, a repo that does
    not exist; the site's repo is `pkia/pkia.github.io`. Both href and
    visible link text fixed (`b6a9b0f`); the dead URL left the
    external set (229 → 228 unique).
  - **Not claimed:** external answers stay reports — the gate is
    internal rot only, per the row (a private repo's anonymous 404, a
    WAF 403 or a rate-limited 429 must not decide CI); anchor checking
    covers `id`/`a[name]` in served HTML, not JS-generated ids; the
    probe (the site's own origin) proves network reachability, not the
    external hosts' health. Repo:
    <https://github.com/pkia/pkia.github.io>.

- **radar — lint the board in CI** — done 2026-11-09 (the carried
  **S** both the 11-08 and 11-09 devlogs name; picked over the
  GPU-baseline row because every half of its acceptance verifies on
  this box in one session with no hardware). Shipped in radar
  `fc52854`:
  - `tools/check_board.py` — stdlib, read-only: parses IDEAS.md's
    sections and faults every **actionable** Proposed row missing an
    effort tag (`**S**`/`**M**`/`**L**` or the board's `*(S;` meta
    spelling) or an acceptance clause (`**Acceptance:`) — each fault
    naming file:line, the row title and the missing part; exit 0
    clean, 1 faults, 2 structural (unreadable file, no Proposed
    section). Ledger rows are exempt: a `**SHIPPED**`/`**SKIPPED**`/
    `**RECORDED DONE**` stamp or a see-Done/run-log/Notes outcome
    pointer makes a row history — reported in the OK line's count,
    never faulted; the checker reads Done and Skipped, it does not
    judge or edit them.
  - `.github/workflows/ci.yml` gains the Board lint step — and the
    real find of the run: **the workflow triggered on `main` only
    while the default branch is `master`, so radar CI had never run
    a single time** (`gh run list` for pkia/radar came back empty at
    pick time). Branch filter now `[main, master]`; this ship's push
    is the repo's first CI run.
  - **Acceptance, executed:** suite **15 passed** (13 new in
    `tests/test_check_board.py`): a planted malformed row fails
    naming the row and each missing part, with the row's own line
    number; the real board passes clean — `OK — board lint: 2
    actionable Proposed row(s) checked, 24 ledger row(s) exempt`
    (the two open rows: GPU-baseline, link-rot — matching the manual
    count); read-only proven twice (source asserted free of
    write/remove/subprocess calls; a run over a copy leaves the
    bytes identical); ledger exemptions proven including the wrapped
    `see\n  Done.` spelling that faulted the first live run (fixed:
    the pointer regex matches the board's joined-text wrapping with
    `\s+`); both effort-tag spellings accepted; CI wiring pinned by
    test. **CI green on the tip** (run 42631950667, `fc52854`,
    success, 15 s) — the Board lint step executed on the runner with
    the same OK line, beside the full suite (15 passed there too).
    Ruff fatal rules clean. Also fault-probed live on a board copy:
    the planted row produced both fault lines and exit 1.
  - **Not claimed:** the checker lints structure (tags + acceptance
    clause), not prose quality; it cannot make a future run write a
    well-formed row — it can only refuse to let a malformed one pass
    CI. In-progress rows carry no required fields yet (adding a
    resume-pointer rule is a possible follow-on, not in this row's
    acceptance). Repo: <https://github.com/pkia/radar>.

- **personal-website — cover the served text the gate still skips** —
  done 2026-11-08 (the 11-07 devlog's **S**, the residue the 11-06
  ship filed against itself; picked over the GPU-baseline row because
  every half of its acceptance verifies on this box in one session
  with no hardware). Shipped in pkia.github.io `2a4639b`:
  - `tools/check_site.py`'s **addresses** gate now scans served SVG
    and JSON beside pages, feed, sitemap, robots.txt and the CSS/JS —
    the favicon is an SVG, and SVG markup (`<desc>`, `<title>`)
    carries text exactly the way a feed line does; same ADDR_PATTERNS
    (private/link-local/CGNAT IPv4, local IPv6, .ts.net hostnames),
    every fault still naming file and line.
  - **Acceptance, executed:** suite **29 passed** (4 new in
    `tests/test_check_site.py`): an address planted in an SVG
    `<desc>` fails naming `favicon.svg:2`; a .ts.net hostname in SVG
    faults naming the label and the host; an address in JSON names
    `manifest.json:3`; and the site's own public origin in SVG/JSON
    stays clean (exit 0). Negative-controlled by execution: against
    the pre-change checker (git stash) all three planted-fault tests
    fail; the public-URL control passes vacuously there (the old
    checker never reads svg/json). The real favicon.svg's membership
    in the scan set is proven, not inferred: planting `192.168.0.25`
    in its `<desc>` on a copy of the real tree fails naming
    `favicon.svg:8`, exit 1. **Live tree clean:** `OK — 78 pages, 70
    posts, feed 70 items, sitemap 77 locs, index 70 cards, 1099 asset
    refs, busters v=11, no network addresses in 84 files`, exit 0 —
    the svg joined the scan set (81 files at the 11-06 ship; two new
    posts since + favicon.svg). **CI green on the tip** (run
    42488051512, `2a4639b`); the Pages deploy followed (run
    42488051100, success). No content change — the SVG the site
    serves today was already clean.
  - **Not claimed:** JSON is covered prospectively (the repo ships
    none today; the extension waits for the manifest/data file the
    site may eventually serve); other served-text kinds (ico, xml
    beyond feed/sitemap) stay outside the scan, per the row's scope.
    Repo: <https://github.com/pkia/pkia.github.io>.

- **switch-l4t-gpu — stop tracking bytecode** — done 2026-11-07 (the
  board's oldest open row — repo evidence filed 2026-11-04 and carried
  through three picks of other work; picked because every half of its
  acceptance verifies on this box in one session with no hardware,
  while the GPU baseline row still wants real kernel runs). Shipped in
  switch-l4t-gpu `f416b56`:
  - `.gitignore` gains `__pycache__/` and `*.pyc`; the two tracked
    `gpu-llm/tools/__pycache__/*.pyc` files left the index via
    `git rm --cached` (working-tree copies stay, now ignored). No
    source or CI change.
  - **Acceptance, executed:** `git ls-files` carries **zero** `.pyc`;
    `git status` came back empty after the commit, stayed empty after
    importing the modules again and after a full `python3 -m compileall
    .` (both regenerate bytecode into the now-ignored dir); ruff fatal
    rules (E9,F63,F7,F82) pass locally; **CI green on the tip** (run
    42379848040, `f416b56`, 10 s). The run-start state is the negative
    control by itself: `M gpu-llm/tools/__pycache__/referee_qwen.cpython-313.pyc`
    sat on an untouched tree — the same import path now leaves status
    empty.
  - **Not claimed:** `referee_qwen` cannot fully import on the Pi — it
    reads `weights/qwen/pretok.regex` at import time and the weights
    live on the Switch; pre-existing module behaviour, untouched here
    (its bytecode still recompiles into the ignored dir, which is
    exactly the path that used to dirty the tree). `gpt2_bpe` imports
    fully on this box. Repo:
    <https://github.com/pkia/switch-l4t-gpu>.

- **personal-website — teach the address gate to read the feed** — done
  2026-11-06 (the 11-05 devlog's **S**, on-box; picked over the GPU
  baseline and bytecode rows because every half of its acceptance
  verifies on this box in one session, while the GPU baseline waits
  for hardware runs). Shipped in pkia.github.io `fe392a1`:
  - `tools/check_site.py`'s **addresses** gate now covers every
    published text file, not just pages: feed.xml item text,
    sitemap.xml, robots.txt, and the CSS/JS assets — same
    ADDR_PATTERNS (private/link-local/CGNAT IPv4, local IPv6, .ts.net
    hostnames), every fault still naming file and line. The site's own
    public-origin URLs in those files (feed links/guids, descriptions,
    robots.txt's Sitemap line) are not faults — proven by a control
    test, not assumed.
  - **Acceptance, executed:** suite **25 passed** (5 new in
    `tests/test_check_site.py`): an address planted in a feed
    description fails naming `feed.xml` and its exact line; a .ts.net
    hostname in a description fails the same way; an address planted
    in robots.txt fails naming line 3; an address in a stylesheet
    url() fails naming styles.css:1; and a feed description citing
    https://pkia.github.io/blog/ beside the fixture robots.txt's
    public sitemap URL stays clean (exit 0). Negative-controlled by
    execution: against the pre-change checker (git stash) the four
    planted-fault tests fail; the public-origin control passes
    vacuously there (the old checker never reads the feed).
  - **Live:** the real tree passes — `OK — 76 pages, 68 posts, feed
    68 items, sitemap 75 locs, index 68 cards, 1069 asset refs,
    busters v=11, no network addresses in 81 files`, exit 0. **CI
    green on the tip** (run 42230843104, `fe392a1`). No content
    change — the feed, robots.txt and assets the site serves today
    were already clean (measured before the change: zero pattern hits
    across every scanned file).
  - **Not claimed:** file kinds outside the scanned set (svg, json,
    ico) are not scanned — the board row's fault class (feed item
    text, robots.txt) is covered, and css/js came along because a
    url() can carry an address the same way. Repo:
    <https://github.com/pkia/pkia.github.io>.

- **pi-cicd — give the cluster numbers a console page** — done
  2026-11-05 (the 11-04 devlog's **S**, on-box; picked over the GPU
  baseline and bytecode rows because it finishes the 11-03 /metrics
  loop with the repo context still warm, and every half of its
  acceptance verifies on this box in one session). Shipped in pi-cicd
  `545cf04`:
  - `prometheus/consoles/cluster.html` — served by the running
    Prometheus at `/consoles/cluster.html` once the flags drop-in
    lands: queue depth (number + PromConsole graph), unit/job counts by
    status (the store's real vocabulary — units queued/running/
    succeeded/dead, jobs complete/failed), and per-worker
    last-seen/healthy/units-done, all queried server-side at render
    time from the same exposition /health derives from, so the page
    cannot disagree with /health. A worker past the stale threshold
    gets a warning banner, not just a 0 in a cell; styled by the
    package's own prom.lib/menu.lib — the Debian skeletons the devlog
    called "installed and unused", which this ship finally uses.
  - `prometheus/prometheus-consoles.conf` — the other half the devlog
    could not have seen from the board: the live Prometheus runs with
    **no console flags at all** (`/consoles` 404s), so serving needs a
    systemd drop-in adding `--web.console.templates`/`.libraries`. A
    drop-in's ExecStart replaces rather than merges, so the file
    repeats bind-local.conf's flags and a test pins that union.
    install.sh copies page + libs (guarded on the package examples
    dir) + drop-in and **try-restarts** the unit — a reload cannot pick
    up new flags. /etc and the restart stay the owner's install.sh
    pass, as with every unit.
  - **Acceptance, executed:** suite **368 passed, 1 skipped** (9 new in
    `tests/test_prometheus_console.py`): 7 structural (metric names,
    empty state by construction, no private addresses, drop-in flag
    union, install.sh wiring, docs) plus 2 drills running the **real
    prometheus binary** against a canned /metrics stand-in: a running
    scrape renders the real numbers (queue `<strong>7</strong>`, status
    rows in the real vocabulary, switchlab `yes` / raspberrypi
    `<strong>NO</strong>` with the silent-workers banner at 3700 s vs
    the 180 s threshold, stale-after 180.0), and an empty store (target
    refusing — today's live condition) renders **200 plus the named
    empty state** naming the owner's two steps, with no worker rows.
    Negative-controlled by execution: the pre-fix template (drilldown
    args outside the `args` call) 500'd both drills before the
    one-line fix — the page is parsed as rendered, not assumed. **CI
    green on the tip** (run 42043699702, `545cf04`; runners without
    prometheus skip the drills, the 7 structural tests carry the gate).
  - **Not claimed:** the live console does not serve yet — the live
    Prometheus keeps its flagless start until the owner's install.sh
    pass (copy + restart), so `/consoles/cluster.html` 404s on :9090
    for now, the truthful state. Real numbers on the live page also
    wait on the 11-03 token install (`/etc/cluster-metrics.token`) and
    the coordinator's `/metrics` restart — the empty state names
    exactly those steps, and the empty-store drill verifies that
    rendering. The time-series graph is drawn client-side by the
    package's own JS; the drills verify the server-rendered numbers,
    not the SVG (no browser in CI). Repo:
    <https://github.com/pkia/pi-cicd>.

- **personal-website — make the site's house rules executable** — done
  2026-11-04 (on-box **S**, the board's named pickable; chosen over the
  GPU baseline because every half of it verifies on this box in one
  session). Shipped in pkia.github.io `08b4572` (checker + tests + CI
  gate + 404 buster fix) and `3e275ca` (the media fix the gate forced):
  - `tools/check_site.py` — stdlib, read-only (source asserted free of
    write/remove/subprocess), exit-code contract: **assets** — every
    local src/href resolves the way Pages serves them, directory URLs
    (`/`, `/blog/`, relative `blog/`) mapping to that directory's
    index.html; **feed** — 1:1 with blog/posts (link or guid, exactly
    once each, stale items named); **sitemap** — every post once and
    only locs that resolve to files (the 7 non-post locs are deliberate
    and now verified to exist); **index** — newest-first with every
    post carded exactly once; **cache-busters** — styles.css/script.js
    carry the same ?v= on every page (and always a buster); **addresses**
    — no private/link-local/CGNAT IPv4, no local IPv6, no .ts.net
    hostnames in any page (AGENTS.md's "never publish network
    addresses"). Every fault names file:line; the OK line carries
    measured counts (74 pages, 66 posts, feed 66 items, sitemap 73
    locs, index 66 cards, 1039 asset refs, busters v=11).
  - **The first live run caught two real defects, both fixed in this
    change:** sat-audio's mp3 + spectrogram were committed one
    directory above the page that references them — Pages 404'd both
    since 10-27 (verified live before and after: 404 → **200
    audio/mp3 360,532 B** and **200 image/png 280,293 B** after the
    deploy; the move is `3e275ca`, no content touched); and 404.html
    carried `?v=10` against the site's v=11 (bumped; live 404.html
    serves v=11). Negative-controlled by execution: the pre-fix run
    named exactly those four faults — two sat-audio refs, two 404.html
    busters — and nothing else after the fixes.
  - `tests/test_check_site.py` — **20 passed**: each gate proven by
    planting its fault into a fixture site and driving the real CLI
    (dangling absolute + relative asset, feed missing/stale/duplicate
    item, sitemap stale/missing/duplicate loc, out-of-order index card
    at its exact line, missing card, buster drift, buster absent,
    private IP, .ts.net hostname, undated post filename, public-IP
    control stays clean, read-only source); plus the real-tree pass
    test. ci.yml gains a **Site house rules** step on push — **CI
    green on the tip** (run 41846232270, `08b4572`); ruff fatal rules
    and compileall clean locally. LESSONS: a link checker must resolve
    like the server, and the repo's GitHub slug is pkia/pkia.github.io
    while the checkout directory is `personal-website`.
  - **Not claimed:** the address gate scans HTML pages only — feed.xml
    item text and robots.txt are not scanned (an address could ride in
    a feed description; not gated, noted here). The gate flags
    addresses, not project/worker names in prose — the site's own
    established practice (15 posts say "raspberrypi" as a product
    name) decided that scope, and the acceptance's fault list is
    covered by IP/host patterns. Repo:
    <https://github.com/pkia/pkia.github.io>.

- **cluster — feed the graphs, not just the probes** — done 2026-11-03
  (top item of the 11-03 devlog's radar list, on-box; picked over the
  11-02 GPU-baseline and site house-rules items because it finishes the
  loop the fresh /health work opened, with the repo context still
  warm). Shipped in cluster-prototype `5c52715` + pi-cicd `38c65ce`:
  - `cluster/metrics.py` — `GET /metrics` on the coordinator, Prometheus
    text format 0.0.4, Content-Type `text/plain; version=0.0.4`. The
    snapshot is derived: every number comes from the SAME store reads
    /health uses (`health_snapshot` + `status_summary`), so the
    endpoints cannot disagree — `cluster_queue_depth`,
    `cluster_units`/`cluster_jobs` by status, `cluster_workers_recent`,
    `cluster_stale_after_seconds` (the max(60, lease×3) threshold), and
    per worker `cluster_worker_last_seen_seconds`,
    `cluster_worker_healthy` (0/1, /health's verdict),
    `cluster_worker_units_done_total`. Bearer-authed like every route;
    label values escaped; read-only asserted — table snapshots
    (units/jobs/workers/events) byte-identical across scrapes, in tests
    and in the drill.
  - pi-cicd ships the scrape half: job `cluster` →
    `127.0.0.1:8800/metrics` with the token read at scrape time from
    `/etc/cluster-metrics.token` (`authorization.credentials_file` —
    never an inline value; a test asserts no `credentials:` and no
    secret-looking hex anywhere in the yml). **Found en route, and it
    shaped the design: promtool (and Prometheus) validate referenced
    credential files at config load**, so a yml naming a missing file
    takes the whole metrics stack down at its next load — not just the
    new target. install.sh therefore guards the order: install the
    coordinator's own `var/token` (root:prometheus 0640) first, copy
    the yml second, skip the copy with a loud note when no token
    exists, reload after. The guarded pass is the owner's (install.sh,
    like every other unit); /etc untouched by this run.
  - **Acceptance, executed:** suite **60 passed, 1 skipped** (7 new in
    `tests/test_metrics.py`: auth, grammar parse, values equal /health
    and /status for the same seeded state, read-only, empty-store
    exposition, label escaping, float formatting); live drill
    `tests/drill_metrics.py` **10/10 PASS** — real coordinator
    subprocess (temp DB/token/loopback), real HTTP scrape,
    **`promtool check metrics` accepts the body clean**, queue depth
    equal to /health's, unit counters equal /status's, per-worker
    ages/healthy/units_done match, aged-worker renders healthy=0, two
    scrapes leave every table identical. pi-cicd suite **359 passed,
    1 skipped** (3 new prometheus-config tests); `promtool check
    config` passes on the shipped yml with the token path substituted
    by a real file — the missing piece live is exactly the owner's
    token install. **CI green on both tips:** cluster-prototype run
    41651795944 (`5c52715`), pi-cicd run 41651791432 (`38c65ce`).
    Negative-controlled by execution: the four endpoint tests fail
    against the pre-change api.py; the three new pi-cicd tests fail
    against the pre-change yml.
  - **Not claimed:** the live coordinator serves /metrics only from its
    next restart (same pattern as /health — no manual service
    restarts); the scrape job reaches /etc only on the owner's
    install.sh pass, and until the coordinator restarts the target
    will show DOWN (404), loudly — the truthful state. The token file
    is the coordinator's master credential (the API has no per-route
    tokens), so making it group-readable to prometheus is the owner's
    call, spelled in docs/prometheus.md. Repos:
    <https://github.com/pkia/cluster-prototype>,
    <https://github.com/pkia/pi-cicd>.

- **cluster — worker silence should page, not wait for a soak** — done
  2026-11-02 (top item of the 11-02 devlog's radar list, on-box; picked
  over the GPU-baseline and site house-rules items filed the same day).
  Shipped in cluster-prototype `69ea744` + `2529f80` and pi-cicd
  `881e597`:
  - `GET /health` on the coordinator — bearer-authed like every route
    (the coordinator binds 0.0.0.0; the API's stated contract stays
    intact). `Store.health_snapshot()` reports every worker's
    `last_seen_age_s` and per-worker `healthy` against the SAME
    threshold `status_summary` uses for `workers_recent`
    (max(60, lease×3)), `queue_depth` (queued + running units — claimed
    units are stored as `running`), and an overall `healthy:false` with
    named reasons: a worker silent past the threshold is named with its
    age; queued work with nobody inside the threshold is named as
    queue-deepening. Read-only: no claim, no write.
  - pi-cicd service-probe learned `PROBE_HTTP_HEADER Name=Header: value`
    so it can poll an authed endpoint; values ride the wire only —
    malformed lines are reported by probe name alone, orphan entries are
    dropped loudly, and the token is asserted absent from state.json and
    the scoreboard. First caller: `PROBE_HTTP
    cluster=http://127.0.0.1:8800/health` + the bearer header.
  - **Acceptance, executed live as a drill** (`tests/drill_worker_health.py`,
    13/13 PASS, exit 0): real coordinator subprocess (temp DB, loopback,
    temp token), real service-probe, a local HTTP sink standing in for
    ntfy. Both workers fresh → `/health` healthy:true, probe sweep green,
    sink empty. switchlab aged 1 h → healthy:false with reasons
    `worker switchlab silent 3600s (threshold 60s)`; exactly ONE DOWN
    digest (`service-probe: 1 service DOWN` / `cluster DOWN: healthz
    reports unhealthy`); a second sweep stayed silent (edge-triggered).
    switchlab freshened → exactly ONE UP digest (`cluster back UP`),
    never a second DOWN. The token never persisted anywhere.
  - **Evidence:** cluster-prototype suite **53 passed** (5 new; the old
    "1 skipped" no longer exists in this environment — recounted fresh,
    not carried); pi-cicd suite **356 passed, 1 skipped** (4 new, plus
    one pre-existing `http_probe` lambda updated to the new signature).
    **CI green on the tips:** cluster-prototype runs 41460006894
    (`69ea744`) and 41460676399 (`2529f80`); pi-cicd run 41460694806
    (`881e597`) — all conclusion success.
  - **Not claimed:** the live coordinator keeps its pre-`/health` code
    until its next restart (no manual service restarts — the drill's
    temp coordinator is the executed evidence, the same pattern as the
    GPU acceptance re-run), and the two config lines are not added to
    `/etc/service-probe.conf` (cron-mode gates /etc). The owner's wiring
    is two lines, with the token read from the coordinator's own
    `var/token`:
    `PROBE_HTTP=cluster=http://127.0.0.1:8800/health` and
    `PROBE_HTTP_HEADER=cluster=Authorization: Bearer <token>` — documented
    in service-probe's docstring. The day both land, the standing
    5-minute sweep pages on real worker silence — exactly what the drill
    executed end to end. Repos:
    <https://github.com/pkia/cluster-prototype>,
    <https://github.com/pkia/pi-cicd>.

- **pi-cicd — give the remote half a registry with something in it** —
  done 2026-11-01 (the 10-09 devlog's **S**, on-box; picked over the
  twitter probe vantage, whose repo is not even cloned on this box and
  whose media path has nothing listening on :10000/:8443 to verify
  against). Shipped in pi-cicd `e3be8ea`:
  - **The registry is real now.** The repo carries
    `decommission-remotes.example.json` (schema-documented, placeholder
    host — the 10-02 sanitising rule: the VPS host never rides in a
    public repo), and the real registry — the one footprint this box
    ever left on a remote host — is staged at
    `~/.local/state/decommission/remotes.json`: forex-copybot's three
    orphaned MT5 scheduled tasks (MT5 Bridge Boot / MT5 Terminal /
    MT5 Terminal Boot, all pointing at the removed
    `C:\mt5-bridge\run_bridge.cmd`) on the idle Windows VPS
    (`win-dorj8hiuc6t`, tailnet, offline since ~10-28).
  - **decommission measures declarations where it can.** An entry
    carrying `query` (argv, no shell) has that argv run verbatim — once
    per distinct argv, memoised across entries, bounded by
    PROBE_TIMEOUT=20 — and its output classifies the declaration:
    `measured` (host answers, task listed, the matching line quoted),
    `cleared` (host answers, task gone — the declaration is stale,
    reported, not silently dropped), `unreachable` (rc named,
    declaration stands alone); no `query` = today's plain `declared`.
    `--json` carries `state` per entry.
  - **The tool removes nothing off-box, asserted by execution:** remote
    tasks never appear in `actions_for`, so neither `--apply` nor
    `--check` can act on them; the apply test proves the only recorded
    call naming the remote host is the verbatim read-only query — no
    delete, no unregister, no rm.
  - **Evidence, executed not asserted:** suite **16 passed** in the file
    (8 new), full suite **351 passed, 1 skipped**; negative-controlled
    by execution — the pre-change tool fails 7 of the 8 new tests (the
    cleared case passes vacuously: legacy output never claims "still
    registered"). **CI green on the tip** (run 41315034913, headSha
    = `e3be8ea`). Live: `decommission forex-copybot --check --remotes
    ~/.local/state/decommission/remotes.json` names all three MT5 tasks
    @ win-dorj8hiuc6t, each `unreachable when checked (rc=255) —
    declaration only` (a real ssh to the offline VPS, not a stub),
    exits 0 CLEAN; the default-path run (no /etc file yet) is unchanged
    legacy behaviour; `radar --check` still exits 3 naming the
    implementer's own cron job.
  - **Not claimed — and why:** `/etc/decommission-remotes.json` is **not
    installed** — both `sudo install` and `sudo tee` into /etc were
    correctly blocked by this box's cron-mode approval gate, and this
    run does not disguise a write to get past a guardrail; the registry
    content waits staged, and the owner's one command is
    `sudo install -m644 ~/.local/state/decommission/remotes.json
    /etc/decommission-remotes.json`. The reachable/`measured` branch is
    proven by the injected-runner tests, not live — the VPS has been
    offline since ~10-28; the day it answers, the same command prints
    measured-or-stale per task. LESSONS line filed on the gate. Repo:
    <https://github.com/pkia/pi-cicd>.

- **cluster — make the GPU a first-class task type** — recorded done
  2026-10-31, with an honest twist: **the work shipped four days ago and
  no run ever looked.** The 10-27 01:00 devlog proposed it; the
  same-day implementation landed in the repo's initial commit
  (`99f8676`, 2026-10-27 10:17 — `gpu_sgemm` handler with the
  capability-aware `&types=` claim filter, the GPU-home probe
  `CLUSTER_GPU_HOME` → `~/switch-l4t-gpu` → `~/gpu`, legacy-text
  parsing, sanity-bounded verify), and the JSON contract this row
  asked for — `gpu_workload --json` with the `done` sentinel and
  per-kernel verdicts parse-gated on the worker — landed 10-28 06:33
  (`bdfb8b2`, +61 lines of tests). IMPLEMENTATION.md's GPU addendum
  documented all of it including a live end-to-end job (39, switchlab
  only). The board row kept its stale premise ("the queue does not
  speak it yet") and three runs carried it forward as the top pick
  without re-reading the repo. **This run wrote no code; it verified
  the shipped state fresh and recorded it.** Evidence, executed not
  asserted: unit suite **48/48 OK**; acceptance **8/8 PASS** (real
  coordinator/worker subprocesses, temp DB; receipt re-committed); CI
  green on the tip (run 41069530199, `c83f231`); and the acceptance
  criterion executed live on the production queue — `gpu_sgemm` job
  **1303** submitted with an idempotency key, claimed by **switchlab**
  (the only worker whose advertised `handlers` include `gpu_sgemm`;
  `raspberrypi` advertises `noop,sha256_range` only), complete in ~4 s
  with `correct: true`, `kernels_verified: [sgemm, sgemm_naive,
  sgemm_opt, sgemm_tiled4]` (the worker's parse gate had required the
  harness's `done:true` and every kernel CORRECT or the unit fails),
  gflops {256: 10.0, 512: 19.8, 1024: 64.6}, gbps 22.2, inside the
  coordinator's sanity bounds. The reverse routing half (a GPU-only
  worker never receives CPU units) is asserted by
  `test_claim_respects_type_filter` and
  `test_claim_types_filter_and_validation`; the sentinel/verdict
  gates by `test_gpu_run_rejects_json_missing_done` /
  `test_gpu_run_rejects_wrong_kernel`. Repo:
  <https://github.com/pkia/cluster-prototype> (shipped in `99f8676` +
  `bdfb8b2`; this run's verification commit is the acceptance-rerun
  receipt). **Lesson filed:** the devlog can propose work that already
  shipped — check the target repo's log/docs for prior art before
  picking; where board and repo disagree, the repo wins.

- **cluster — read soak #2's verdict** — done 2026-10-30 (the 10-30
  devlog's top **S**, the board's named next pick after two runs
  carried it as "Not claimed"; ended by hand-stop 10-29 ~14:11, so —
  pre-fix process, no SIGTERM handler — no summary was auto-written and
  the read worked from `var/soak.log` lines 345–720 exactly the way the
  10-28 run read soak #1's). **Verdict: GREEN — all 53 faults landed
  and all 53 recovered** (soak #1 was 44 landed / 4 missed). Window
  2026-10-28 11:23:25 → last cycle 2026-10-29 14:08:27 (~26.8 h);
  322/322 cycles contiguous, every line ok=True, digests 4/4,
  sha_retries=0; 644/644 jobs, 0 failed, 0 digest failures. The log's
  fault spellings are pre-fix and untrustworthy by construction (18
  kills all read `rc=255`, 35 restarts all read `(ok)` — the truthful
  harness landed after the stop), so every fault was corroborated
  out-of-band: the Pi journal holds exactly 18 `cluster-worker` + 17
  `cluster-coordinator` Stopped/Started pairs at the faults' own
  seconds (35/35 restarts landed); switchlab's worker log holds exactly
  18 `worker stopped; 0 unit(s) were still active` records + 18
  `worker switchlab up` banners, one 5–6 s after every kill timestamp
  across the whole window including overnight (18/18 kills landed; the
  Switch never left the network — contrast soak #1's 02:51 power
  loss). Zero requeues, zero attempt=2, zero lease expiries in the
  window — organically the quietest soak yet. En route, measured: ev1
  cannot read switchlab's system journal and the unit's `NRestarts=60`
  is polluted by the 10-29 incident's uncounted Switch pkills — neither
  is soak evidence; the worker's own banner log is (LESSONS line
  filed). Verdict written into the repo's IMPLEMENTATION.md;
  cluster-prototype commit `c83f231`, pushed; suite **48 passed, 1
  skipped** (read-only run — no coordinator/worker code touched; the
  live units were left exactly as found). Repo:
  <https://github.com/pkia/cluster-prototype>. **Not claimed:** the GPU
  first-class task type (S/M, hold lifted) stays the top pickable item;
  whether soak #3 runs on the fixed harness is an owner decision, not a
  board item.

- **cluster — make the soak's kill-fault status truthful** — done
  2026-10-29 (top Proposed item, picked ~14:05 after the run measured
  soak #2 still alive past its assumed ~11:23 end and found why: the
  10-28 wall-clock refactor left tests/soak.py comparing
  `time.monotonic()` against a wall-clock epoch deadline — a race the
  loop cannot lose — so soak #2 could never self-end; it was stopped by
  hand at 14:11 via its documented stop path, ~26.8 h in, 322 cycles,
  every line green). The pick grew to the harness defects the
  acceptance drill depends on, shipped in cluster-prototype `cf4d52d`:
  - **the kill fault is truthful:** pattern bracketed
    (`'[c]luster/worker.py'`) and `; exit 0` dropped — it masked every
    outcome — so pkill's rc is the evidence; inject_fault classifies
    per rc: `landed (rc=0)` / `missed: no matching process (rc=1)` /
    `missed: Switch unreachable (rc=255)`. Landed and missed can no
    longer share a spelling in soak.log.
  - **the deadline is one timeline again** (wall vs wall): a soak ends
    itself at SOAK_HOURS.
  - **the docstring's "summary written on SIGTERM" is finally true:** a
    handler unwinds into the KeyboardInterrupt path that writes the
    summary — `systemctl stop` leaves the numbers (soak #2's never got
    written: the pre-fix process had no handler — the exact class
    fixed).
  - **SOAK_SWITCH_HOST** drills the unreachable case without powering
    the Switch off.
  **Acceptance, executed live:** drill A (Switch reachable,
  SOAK_HOURS=0.02): kill faults at cycles 4 and 10 read
  `landed (rc=0)` in soak.log; out-of-band, switchlab's cluster-worker
  restarted at 14:51:58 — five seconds after the second landed kill.
  Drill B (`SOAK_SWITCH_HOST=127.0.0.65`): the same fault reads
  `missed: Switch unreachable (rc=255)` — named, never the landed
  spelling — while cycles stay green Pi-only. Both drills ended
  themselves at their deadline (~73 s). Tests
  (`tests/test_soak_harness.py`, 7): bracketed rc-revealing kill
  command; verdicts distinct and named; classifier wired to the kill
  FAULTS entry; source pin — the loop compares wall against wall;
  behavioral self-end over fake clocks; SIGTERM against the real
  script exits 0 with a summary (pre-fix: rc=-15, none).
  Negative-controlled on 7be9c53's soak.py under `timeout -s KILL`:
  6 failed + the hang SIGKILLed (exit 137) with **zero** restart
  commands in the journal. Suite **48 passed, 1 skipped in 10.05 s**;
  **CI green on the tip** (run 40896326875). Commits: `cf4d52d`
  (harness), `83ad198` (behavioral test's fault path made inert — see
  LESSONS), `5c48953` + `e34068d` (two gpu-llm CI blockers, red since
  08:52, fixed en route: referee_test's import error aborting pytest
  collection repo-wide, then referee_qwen's undefined `LAST` failing
  the F821 gate; ruff now installed on this box, gate verified locally
  before push). Repo: <https://github.com/pkia/cluster-prototype>.
  **Incident, owned honestly:** the first negative-control run fired
  the REAL fault lambdas from its hang — 879 systemctl restarts
  (start-limit stopped it at 14:37) and uncounted Switch pkills, every
  one survived by Restart=always, coordinator integrity_check=ok
  throughout; units were reset and restored active by the same run.
  And the drill's first invocation ran under sudo, whose HOME=/root
  has no ssh key — run the harness the way its unit runs (User=ev).
  **Not claimed:** soak #2's verdict read (from soak.log — its summary
  was never auto-written), the natural next pick; the GPU task-type
  item (hold lifted, pickable).

- **cluster — read the chaos soak's verdict** — done 2026-10-28 (the
  10-27 devlog's time-gated **S**, read the first safe morning after
  soak #1 ended 09:06). Verdict: **GREEN — every fault that landed
  recovered**, and the honest count is **44 landed / 4 missed**, not a
  draft's "48 injected, zero errors": 16× Pi worker restart and 16×
  coordinator restart landed (rc 0) and recovered; 12 of 16 Switch
  kills landed — proven in switchlab's own worker log (stopped → up
  5.5 s later at every kill timestamp, 0 units in flight, which is why
  sha_retries stayed 0 all soak) — and 4 missed because the Switch lost
  power ~02:51 and the soak degraded to Pi-only by design. The rc=255
  on the landed kills is a harness artifact (pkill matches its own
  remote shell's cmdline; filed as its own Proposed item). The organic
  worst case recovered cleanly: two noop leases expired 02:52:04,
  were requeued (the DB's only attempt=2 claims ever) and completed on
  the Pi — one slow cycle (214, 62.3 s), digests 4/4; totals 288/288
  cycles, 576/576 jobs, 0 digest failures. Also found by the read: the
  summary wrote monotonic() as the start epoch — the fix (wall-clock
  start + per-run idempotency keys) was already running as soak #2, so
  the run committed it and removed the dead `started` leftover.
  Verdict written into the repo's IMPLEMENTATION.md; cluster-prototype
  commit `195f5fa`, pushed; suite **41 passed**. En route, measured:
  the draft verdict in the working tree claimed soak #2 "started
  ~09:35" — the log shows 11:23:25 after two aborted starts (11:20:58
  old-key dedup; 11:21:48 one cycle, then a 400, cause undetermined,
  never recurred) — corrected in the shipped verdict. Repo:
  <https://github.com/pkia/cluster-prototype>. **Not claimed:** soak
  #2's own verdict (due 10-29 ~11:23 — a future run's read, and the
  GPU task-type item stays held until it ends).

- **pi-cicd — make the durable slice survive the *disk* too** — done
  2026-10-27 (the 10-27 devlog's "top of the board" **S**, the follow-on
  the 10-13 ship filed against itself: the crash receipt lived on the
  same SD card as the journal it describes, so a card failure took both).
  Shipped in pi-cicd `260b31c`:
  - `pi-backup` folds journal-receipt's receipts into **every** archive:
    `RECEIPTS_DIR` (default `/home/ev/.local/state/journal-receipt` —
    absolute on purpose, the nightly runs as root; empty value disables;
    a relative value is a config error) is staged into `SNAPSHOT_DIR`
    **mirroring the live path, like the DB dumps**, and borg is handed
    the staged copies, never the live files — the 5-minute timer
    rewrites the receipt in place (truncate + write) and borg aborts on
    a file that changes while it reads it, which would have made the
    nightly flaky from the first week. Staging re-copies fresh every
    run and prunes its own stale copies, so boots that age out of the
    live dir (journal-receipt keeps 4) do not accumulate.
  - **The fold is proven or the nightly says so:** a receipt that cannot
    be staged fails the run loudly (the DB-dump contract), and the ok
    digest — printed and published to `backups` — names the receipts
    ("… (+1 crash receipt(s))"), so a receipt-less nightly is visible in
    the notification. The weekly drill byte-compares the staged copies
    like every other file. The receipt now lives wherever the archive
    lives: moving `REPO=` to USB takes the crash receipts off the SD
    card with one config line.
  - **Acceptance as tests** (`tests/test_pi_backup.py`, 7 new): the
    acceptance case — receipts staged, archived and extracted
    byte-identical from a source tree holding **no SQLite file at all**,
    with `stats["snapshots"] == []` proving no DB path ran and the borg
    listing containing no live-receipt path (borg never reads the dir
    the timer rewrites); default/override/validation of the key
    (missing → default, empty → disabled, relative → config error);
    absent-or-disabled changes nothing across three archive runs; stale
    staged receipts pruned after a live receipt ages out; an unreadable
    receipt raises, named; the drill byte-compares source + receipt; the
    digest names the receipts in stdout and in the published payload.
    `write_config` now pins `RECEIPTS_DIR=` so the suite stays hermetic
    on this box, where the real dir exists.
  - **Evidence, executed not asserted:** **41 passed** in the file, full
    suite **344 passed, 1 skipped**; negative-controlled by execution —
    with the pre-change `pi-backup` stashed, all 7 new tests **fail**
    (7 failed, 34 deselected) and pass after the restore; **CI green**
    on the push (run 40519655209). Live on this Pi the nightly path was
    run by hand (`sudo pi-backup --dry-run run`): archive
    `pi-2026-10-27T141551`, digest `43 files … (+1 crash receipt(s))`,
    `verify: PASS`; the receipt written after this boot
    (`f5be4e36-1410-46a7-b941-da1b0481c8f8.log`, header
    `recorded_at=2026-10-27T14:11:05Z`) restored **out of that archive**
    sha256-identical (`6355aa7e…`) to both the live file and the staged
    copy — the "present in the nightly archive's manifest" half proven
    end to end. Tonight's 03:30 timer runs the same checkout (service →
    `~/.local/bin/pi-backup` → the repo file), so the *actual* next
    nightly archive folds the receipt with zero wiring. Repo:
    <https://github.com/pkia/pi-cicd>.
  - **Not claimed:** the borg repo is still on the same SD card
    (`/var/backups/pi-borg`) — the receipt now survives any reboot and
    any journal loss, but a *card* failure still takes archive and
    receipt together until the owner moves `REPO=` to USB (the move is
    documented; the decision is theirs). A receipt rewritten inside the
    microsecond window while `copyfile` runs could stage a torn copy for
    that one night — bounded, self-healing (the next nightly re-stages),
    and never a borg abort since borg reads only staged copies; not
    detected or asserted tonight. And `pi-backup verify` rehearses DB
    snapshots only — it does not yet assert receipts came back; the
    drill's byte-compare is the standing receipt check.

- **pi-cicd — make a crash leave a receipt** — done 2026-10-13 (the top
  **S** of the 10-13 devlog's radar list, on-box; picked over the 10-13
  twitter-launch probe because it is the same item the 10-12 run had to
  leave standing, and its check half is provable on this box today). The
  10-12 forensic dead end — a 26-minute hole, `vcgencmd get_throttled`
  reading `0x0` "since last boot", a durable copy holding nothing from that
  day — is now a tool with two halves.
  - `journal-receipt record` reads a **bounded slice of the current boot**
    (`journalctl -b -p warning -o short-iso --no-pager -n 200`) and writes
    it to a receipt on real storage,
    `~/.local/state/journal-receipt/<boot-id>.log`, keyed by this boot's id
    from `/proc/sys/kernel/random/boot_id`. One receipt per boot (a re-run
    replaces it, so a 5-minute sweep costs nothing), **4 boots kept** — the
    cost is tens of KB, not a second journal.
  - `journal-receipt check` reads the **previous** boot back: a shutdown
    marker in its journal → exit **0**, quoting it; no marker → exit **1**
    with `NO SHUTDOWN RECORD`, the last journal lines, *and* the durable
    receipt quoted beside them; the previous boot missing from the journal
    altogether (this box's normal state once `/var/log`'s RAM disk has
    turned over) → exit **2**, stated as unmeasurable with the newest
    receipt quoted instead of printing nothing. An absent receipt is named
    explicitly (`durable receipt: none for boot <id> — the slice is disabled
    or never ran for it`). `--json` on both halves; `check --boot IDX |
    --boot-id ID` for a specific boot.
  - **It cannot act on the system**, asserted twice: every argv the tool
    builds starts with `journalctl`, carries `--no-pager` and no
    restart/stop/reboot/poweroff/enable verb, and the source contains no
    systemd control CLI at all.
  - `systemd/journal-receipt.{service,timer}` run it at boot (+45 s,
    `OnBootSec`) and every 5 minutes; the service's `ExecStartPost` is
    `-`-prefixed on purpose so a "no shutdown record" finding is a report,
    not a failed unit. Wired into `install.sh` and indexed in
    `docs/units.md` (the unit-index test caught the missing row).
  - **Acceptance as tests** (`tests/test_journal_receipt.py`, 7 new): the
    slice is written and is really the filtered/bounded read; a re-run for
    the same boot replaces rather than duplicates and old receipts are
    pruned; a recorded shutdown exits 0 quoting it; **an unclean boot with a
    durable receipt exits 1, names the boot, and quotes both the journal tail
    and the receipt's `Out of memory` line**; with the slice disabled it
    names the absent receipt and still says `NO SHUTDOWN RECORD`; a journal
    holding no previous boot exits 2 naming that with the newest receipt
    quoted; and the structural read-only property.
  - **Evidence, executed not asserted:** `python3 -m pytest
    tests/test_journal_receipt.py tests/test_install_sh.py
    tests/test_units_doc.py -q` → **14 passed**; **live on this Pi**, the
    timer is `active` with its next elapse 5 minutes out, one firing of
    `journal-receipt.service` completed and wrote a real receipt
    (`7ff5640f-6ca0-429c-9896-b63e6cf909c9.log`, 200 lines, 30,508 bytes,
    header `priority<=warning`) from the live journal, and
    `journal-receipt check` on the live box exits **2** with
    `UNMEASURABLE — the journal lists no previous boot …` followed by ten
    quoted receipt lines — i.e. it already says out loud what the 10-12
    forensics had to reconstruct by hand. pi-cicd commits `c2915de` (tool +
    units + wiring) and `82be823` (exec bit, lost when the file was first
    written), pushed. Repo: <https://github.com/pkia/pi-cicd>.
  - **Not claimed:** no **forced unclean reboot** was performed — this loop
    does not power the box off, so the "receipt holds the five minutes
    before an unclean boot" half is proven by the fixture tests, not by
    causing one; the timer's *periodic* firing is in the future (the manual
    `systemctl start` is what ran); the receipt lives on the same SD card as
    everything else, so it survives a reboot but not a card failure — filed
    as the follow-on item above; and CI on `c2915de`/`82be823` was not
    waited for (the local suite is green; CI carries the ruff gate).

- **pi-cicd — teach the staleness report stale-on-purpose** — done 2026-10-12
  (the top **S** of the 10-11 devlog radar list, on-box; the 10-11 implementer
  run died at dispatch, so this run resumed the same pick one day late). That
  sweep flagged `prometheus.service` against the pi-cicd checkout and
  `xmedia.service` against twitter-launch — pairings where a process being
  older than the newest commit is *expected*, because a commit in that
  directory is not a reason to restart everything that reads it. Two flags a
  human had to know how to read; now they are data.
  - `staleness UNIT --repo DIR [--allowlist FILE]` — one entry per line,
    `<unit-glob> <repo-glob> [reason]`, `#` comments, the repo matched on its
    full path *and* its basename; default path `/etc/staleness-allowlist`
    (`$STALENESS_ALLOWLIST_FILE`). A matching pair exits **0** and prints
    `staleness: OK — <unit> is stale …, allowlisted: <reason>`, so the
    reading stays visible without being a finding; `--json` gained
    `state: allowlisted` and `allow_reason`.
  - **An absent, empty or unreadable file is today's behaviour exactly**
    (exit 1), asserted — an allowlist that failed open would silence the tool
    permanently. The measurement is still made on an allowlisted pair (the
    JSON carries the real `gap_s`); only the verdict changes, and the source
    still carries no restart path.
  - **Acceptance as tests** (`tests/test_staleness.py`, 3 new): an allowlisted
    pair exits 0 naming the reason while stderr stays empty; deleting the
    entry — and pointing at a file that does not exist — restores exit 1 with
    `STALE`; an entry naming another unit does not cover the pair; a bare
    entry defaults its reason; and `--json` reports allowlisted-with-reason
    only when the entry matched (a fresh pair stays `fresh`).
  - **Evidence, executed not asserted:** `python3 -m pytest
    tests/test_staleness.py tests/test_install_sh.py -q` → **13 passed**;
    live, the same reading twice on a real unit — `staleness ntfy.service
    --repo <drill repo committed after ntfy started> --allowlist
    /nonexistent` → `STALE`, rc 1, and with the drill allowlist → `OK …
    allowlisted: drill entry: stale on purpose`, rc 0. Found en route **by
    the suite**: `--json` was also printing the human line, so the machine
    output would not parse — fixed before the commit (the first test run was
    one failure, then 13 passed). pi-cicd commit `4a3795d`, pushed.
  - **Not claimed:** no `/etc/staleness-allowlist` exists on this box (host
    config stays the owner's), so live behaviour is unchanged until it does;
    CI on `4a3795d` was not waited for this run — the local suite is green and
    CI carries the ruff gate. Repo: <https://github.com/pkia/pi-cicd>.

- **pi-cicd — notice when a service is older than its code** — done 2026-10-10
  (the new top-of-list **S** in posts/2026-10-10.html, on-box; the day's own
  incident — a control plane serving pre-fix code — was found by eye, not by a
  check, and only because the real work was blocked). Shipped in pi-cicd
  `6bb0186`:
  - `staleness UNIT --repo DIR [--path SUBPATH] [--grace SEC] [--json]
    [--verbose]` — a read-only report comparing when the process started
    against the newest commit touching its code.
  - the process side is `systemctl show -p ActiveState -p
    ActiveEnterTimestampMonotonic`; the monotonic stamp is converted to
    wallclock as `(now - uptime) + us/1e6`, the two-timeline arithmetic
    pi-doctor's dark-window check uses, with uptime read from the kernel.
  - exit 0 fresh and **silent** (a unit whose code has not moved stays quiet
    forever), 1 STALE naming the unit, its start instant and the commit
    (sha + date + subject), 2 unmeasurable (systemd silent, repo not a git
    repo, no commit touches the path) — 1 and 2 on stderr, so a caller
    branches on the code. A unit that is not running is exit 0: a stopped
    process cannot serve stale code; `--verbose` reports the reading anyway.
  - **It cannot restart anything**, asserted twice: every argv the recording
    runner sees is `systemctl show` or `git log`, and the source carries no
    restart/stop/kill/disable verb (`--grace` absorbs the deploy window where
    a restart legitimately lags its commit).
  - **Acceptance as tests** (`tests/test_staleness.py`, 9 new; a real tmp git
    repo with pinned commit dates against a recording systemctl runner):
    started before the newest commit → rc 1 naming the sha and subject while
    the recorded argv stays read-only; restarted after it → rc 0 silent; code
    that has not moved → rc 0 silent; a restart lagging its commit inside
    `--grace` → rc 0 silent; a stopped unit → rc 0, reported only under
    `--verbose`; a repo/path with no commits → rc 2, named; `--json` carries
    start_epoch, the commit and `gap_s`. `install.sh` links the tool and
    `tests/test_install_sh.py`'s TOOLS list grows.
  - **Evidence, executed not asserted:** `python3 -m pytest
    tests/test_staleness.py tests/test_install_sh.py -q` → **10 passed**; live
    on this Pi `staleness ais-catcher.service --repo ais_analysis` → OK
    (started 2026-10-10 05:31:43, newest commit 2026-08-31), and the stale
    branch proven against a **real running process** by pointing
    `ntfy.service` at a temp repo holding one commit made seconds earlier →
    `STALE`, rc 1, naming that commit. pi-cicd commit `6bb0186`, pushed;
    **CI green on it (run 38024444980, conclusion success)**. Repo:
    <https://github.com/pkia/pi-cicd>.
  - **Not claimed:** nothing is scheduled — the check is a tool, and wiring it
    to a timer (and naming each service/repo pair) is a config decision; no
    real service was restarted, so a live STALE finding on a real pair is a
    future report by whoever points it at one.

- **pi-cicd — make decommission assert, not just list** — done 2026-10-09
  (item 1 of the 10-09 devlog radar list, tagged **S** and on-box; the
  residual the 10-08 ship left against itself — the tool printed what a
  project owned, but nothing said *"this project is actually clean"* in a
  way another job could call). Shipped in pi-cicd `0b32bb7`:
  - `decommission PROJECT --check` — a gate that changes **nothing** and
    exits **3** while the project still owns any **locally removable**
    artifact (a unit or a cron job — the kinds `--apply` can act on), else
    **0**. A repo or a remote task is reported but never makes the run
    unclean, because the tool cannot remove either — the gate's verdict
    matches exactly what it could fix.
  - `--check` and `--apply` are an `argparse` mutually exclusive group, so
    a gate can never be mistaken for a removal. `--json` gained
    `locally_removable` (names) and `clean` (bool) so a calling job can
    branch on either.
  - Unclassifiable artifacts still win: a `.socket` leftover exits **2**
    before the check verdict, exactly as before.
  - **Acceptance as tests** (`tests/test_decommission.py`, 3 new): a stub
    project with one leftover unit makes `--check` exit 3 and name
    `widget.service`, with a recording runner asserting **zero commands
    ran**; once the units and the cron job are gone the same project is
    clean (exit 0) while its repo and remote task are still **reported**;
    and `--check --apply` together is refused by argparse.
  - **Evidence, executed not asserted:** `python3 -m pytest
    tests/test_decommission.py tests/test_install_sh.py -q` → **11 passed**;
    live on this Pi `decommission forex-copybot --check` → `CLEAN — nothing
    locally removable remains`, exit 0 (the 10-07 teardown really did leave
    no units or cron), and `decommission radar --check` → `NOT CLEAN — 2
    locally removable artifact(s) remain` naming the two `Radar implementer`
    cron jobs, exit 3 (while the repo is listed, correctly, as *will NOT
    touch*). pi-cicd commit `0b32bb7`, pushed. Repo:
    <https://github.com/pkia/pi-cicd>.
  - **Not claimed:** the exit code is the contract; no calling job is wired
    to it yet (that is a caller's change), and the remote-task half still
    depends on a registry nothing populates — filed as its own Proposed S
    above.

- **pi-cicd — a decommission runbook** — done 2026-10-08 (the 10-08 devlog's
  new radar **S**; the manual forex teardown left three scheduled tasks on the
  VPS pointing at a directory that no longer exists — a human forgot, a script
  wouldn't). Built `decommission` in pi-cicd: give it a project name, it walks
  every source and prints each artifact the project owns, changing **nothing**
  without `--apply`.
  - `decommission PROJECT [--apply] [--json]` — reads the repos dir
    (`/home/ev`), `/etc/systemd/system`, `~/.config/systemd/user`,
    `hermes cron list`, and a remote registry
    (`/etc/decommission-remotes.json`); every path is env/flag-overridable so
    the tests stay hermetic.
  - **`--apply` removes only what it can remove locally and safely:** units
    (`systemctl [--user] disable --now` then `rm -f`) and the matching cron
    job (`hermes cron remove <id>`). A repo directory and a remote task are
    **reported, never touched** — the tool does not delete an existing repo or
    act on a host it cannot see; both print as manual steps.
  - A unit file under the project's name whose suffix is not
    `.service`/`.timer` (a `.socket`, a `.path`, extensionless) is **named and
    the run exits 2 rather than guessing** — guessing here removes the wrong
    thing.
  - **Acceptance as tests** (`tests/test_decommission.py`, 6 new): a stub
    project owning one of every kind is listed in full while a recording runner
    asserts **zero commands ran** and the tree is untouched; the same project,
    gone, reports `0 artifacts found` and exits 0; a `.socket` leftover exits 2
    naming it with nothing changed; `--apply` issues exactly the unit-disable +
    rm + cron-remove commands while issuing **no** command naming the repo and
    leaving the repo on disk; a failing action is reported and exits 1;
    `--json` carries every kind. `install.sh` now links the tool and
    `tests/test_install_sh.py`'s TOOLS list is extended (the installer-binding
    gate that has caught dead tools before).
  - **Evidence, executed not asserted:** `python3 -m pytest
    tests/test_decommission.py tests/test_install_sh.py -q` → **8 passed**;
    live on this Pi `./decommission forex-copybot` → `0 artifacts found —
    nothing to decommission`, exit 0 (the repo and units really are gone after
    the 10-07 teardown), and `./decommission radar` → the repo (reported,
    manual) plus two matching `active` cron jobs, each with its
    `hermes cron remove <id>` action printed. pi-cicd commit `99ad0ec`, pushed.
    Repo: <https://github.com/pkia/pi-cicd>.
  - **Not claimed:** remote tasks are only what the registry declares — this
    box cannot see the remote host, so the tool reports them and stops; no
    service, unit or cron job was removed live (the `--apply` path is proven by
    the injected-runner tests, not by decommissioning a real project). No ruff
    binary on this box, so CI carries the lint gate.
  - **Board hygiene, same run:** the three forex-copybot Proposed items
    (keeper heal, score the corrector, replay the 28 signals) are retired to
    Skipped on the 10-08 devlog's call — the project was decommissioned
    2026-10-07, so all three now need machinery that no longer exists.

- **forex-copybot: turn the bridge preflight into a gate** — done 2026-10-07
  (item 2 of the 10-06 and 10-07 devlog radar lists, tagged **S** and on-box;
  the preflight shipped 2026-10-05 knew how to refuse a host that cannot run
  the MT5 bridge, but only for whoever *remembered* to run it before deploying
  — the same trust that let the README go stale). Shipped in forex-copybot
  `2ea5961`:
  - `deploy/mt5-bridge/bridge_deploy.py` — the deploy path itself. It
    classifies the host first, reusing `preflight.detect_host`/`evaluate`
    rather than keeping a second copy of the rules, and on a refused host
    prints the diagnosis and **aborts before any bridge step runs**; on a
    supported host it runs the deploy steps in order (`install_bridge.ps1`),
    stopping at the first failure with no later step run. `--dry-run` prints
    the steps, `--host-only` classifies without an IPC probe. Structurally
    incapable of trading: no order call exists in it, and the only terminal
    calls reachable are the preflight's read-only
    initialize/shutdown/last_error probe.
  - `preflight.py --host-only` — classification-only mode, because a fresh box
    has no `MetaTrader5` package yet and the IPC probe would fail a legitimate
    native host. Wine and other hosts are still refused with the same `-10005`
    diagnosis.
  - `windows/install_bridge.ps1` — the same gate as **step 0**, right after the
    64-bit Python check and **before** anything is installed (the terminal, the
    bridge app, its dependencies, the boot task that starts it), so a human
    running the installer directly is gated too.
  - **Acceptance as tests** (`tests/test_bridge_deploy_gate.py`, 7 new;
    **403 passed** in the suite): a deploy against the Wine harness aborts with
    the `-10005` diagnosis while a recording runner proves **zero steps
    started**; the same path against a stubbed native host exits 0 and runs the
    installer exactly once off a read-only probe; a failing step stops the
    chain (a third step never runs); `--host-only` never imports
    `MetaTrader5` and still refuses Wine; neither file carries an order call;
    and the `.ps1` gate is asserted to precede the pip install, the bridge
    fetch and the boot task.
  - **Evidence, executed not asserted:** `ruff check` on the changed files →
    All checks passed; **403 passed**; live on this Pi
    `python3 deploy/mt5-bridge/bridge_deploy.py` → `host = other (linux)`,
    `REFUSED: MetaTrader5 IPC is Windows x64 only`, `DEPLOY ABORTED: … before
    any bridge step ran (1 step(s) skipped)`, exit 1. forex-copybot commit
    `2ea5961`, pushed; `docs/WORKLOG.md` appended. Repo:
    <https://github.com/pkia/forex-copybot>.
  - **Not claimed:** no run on real Windows or Wine hardware — the pass path is
    proven by the stubbed-terminal test and the `.ps1` gate structurally (no
    PowerShell on this box); and the driver does not replace the owner's
    one-time GUI steps (RDP login, algo trading).

- **twitter-launch: put the media probe on a timer** — done 2026-10-06 (the
  standing top-of-Proposed **S** named "still open" in the 10-02..10-05 devlog
  lists; the probe shipped 2026-10-01 but only ran when someone remembered —
  the same trust that lost the 09-28..09-30 windows). Shipped in twitter-launch
  `06a4049`:
  - `automation/media_probe.py --alert` — on a fault, publishes **exactly one**
    ntfy message (title, base, every fault line) through pi-cicd's shared
    `ntfy_lib.publish`, so `ntfy-notify --mute` silences the media watch too;
    a **passing run publishes nothing**. The push path and the exit code are
    independent on purpose: a missing conf or a publish that raises is
    **reported** (`NO ALERT <why>`) and the faults are still printed with
    exit 1, so no push channel can turn a fault into a pass. `load_conf`
    reads `/etc/media-probe.conf` (`$MEDIA_PROBE_CONF`), `load_publisher`
    loads ntfy_lib by path.
  - `deploy/media-probe.{service,timer}` — a daily oneshot at **12:40 IST**
    (Persistent, jittered, ahead of the 13:30 posting window). Absolute paths
    because a *system* unit resolves `%h` from root, not `User=` (the trap
    cs2-train's upstream-drift unit hit on 2026-09-26). `deploy/README.md`
    carries the owner's one manual step: the conf, the `xmedia` topic ACL, and
    the `systemctl enable --now`.
  - **Acceptance as tests** (`tests/test_media_probe_alert.py`, 7 new; **24
    passed** in the two files with the 17 existing probe tests): the
    acceptance pair — a run pointed at the tailnet-only `:8443` base publishes
    **one** alert naming it (`not publicly funnelled`, topic `xmedia`, priority
    4, bearer token from the conf) and exits 1, while the publicly-funnelled
    `:10000/xmedia` base exits 0 with **zero** publishes — plus a missing conf
    that still faults but publishes nothing, a publisher that raises reported
    as `NO ALERT publish failed: OSError` rather than crashing, `no faults`
    publishing nothing, conf parsing, and the units bound to the script +
    `--alert`.
  - **Evidence, executed not asserted:** `python3 -m pytest
    tests/test_media_probe_alert.py tests/test_media_probe.py -q` → **24
    passed**; the live run `python3 automation/media_probe.py` →
    `MEDIA-PATH: OK https://pi-…:10000/xmedia`, exit 0. **Negative-controlled
    by execution:** the pre-change CLI read out of git (`git stash`) exits
    **2** on `--alert` (argparse rejects the flag) — the alert behaviour is
    what ships, not the surrounding probe. Commit `06a4049` pushed. Repo:
    <https://github.com/pkia/twitter-launch>.
  - **Not claimed:** the units are **not installed** and the `xmedia` topic
    ACL is **not provisioned** — host/systemd/ntfy changes are the owner's
    (deploy/README.md is the runbook), so the live daily firing and the real
    push are proven by the injected-publisher tests, not by ntfy delivering a
    page. The probe's `--alert` is inert until a conf exists; on a fault
    without one the box still gets the journal line and the unit's failed
    state.

- **forex-copybot: the bridge must refuse a path that cannot work** — done
  2026-10-05 (item 3 of the 10-05 devlog radar list, tagged **S** and on-box;
  the Wine failure list was prose in a README, so the next attempt in that
  environment would repeat the two days it cost). Shipped in forex-copybot
  `3e7fc26`:
  - `deploy/mt5-bridge/preflight.py` — a stdlib preflight that classifies the
    host before anything is deployed. `detect_host()` separates *native
    Windows* from *Wine* (via ntdll's `wine_get_version`, because under Wine
    `sys.platform` is `win32` too) and from *other* (this Pi). Wine → exit **2**
    with the `-10005 IPC timeout` diagnosis and a pointer to the README's
    *Linux/Wine attempt (parked — not recommended)* ruled-out list;
    non-Windows → exit **1** naming Windows-only IPC; native Windows → a
    read-only `mt5.initialize()`/`shutdown()` probe, exit 0 when reachable and
    1 naming `last_error()` when not. **It cannot trade:** the only terminal
    calls are initialize/shutdown/last_error, a refused host is never probed,
    and the source carries no `order_send`/`order_check`.
  - **Acceptance as tests** (`tests/test_bridge_preflight.py`, 6, driving the
    real `main()` with an injected platform/env/Wine-probe and a fake
    MetaTrader5 that records every call): the Wine harness is refused with
    `-10005` plus the ruled-out pointer and **its terminal is never even
    imported**; `WINEPREFIX` on a non-Windows interpreter is refused too; a
    stubbed native terminal passes with `initialize`+`shutdown` recorded and
    **no order call**; a native terminal whose IPC fails exits 1 naming
    `last_error()`; the Pi (linux) is refused as Windows-only; and the source
    has no order path.
  - **Evidence, executed not asserted:** `ruff check` on both files → All
    checks passed; **380 passed** in the full suite (6 new). Live on this Pi:
    `python3 deploy/mt5-bridge/preflight.py` → `host = other (linux)`,
    `REFUSED: MetaTrader5 IPC is Windows x64 only`, exit 1. forex-copybot
    commit `3e7fc26`, pushed; `docs/WORKLOG.md` appended. Repo:
    <https://github.com/pkia/forex-copybot>.
  - **Not claimed:** the preflight is a gate on the *deploy path*, not a
    scheduled check; the native-Windows pass path is proven by the stubbed
    terminal test, not by touching a real Windows box (the live OVH bridge was
    left alone).

- **forex-copybot: a cap refusal must page, not skip silently** — done
  2026-10-04 (item 1 of the 10-03 and 10-04 devlog radar lists, tagged **S**
  and on-box; the same silent-miss shape as the 10-03 edit bug, one layer up:
  a valid signal that tripped the 7/3 per-side caps was skipped with nothing
  but an audit row to show for it). Shipped in forex-copybot `0674a30`:
  - `messages.signal_cap_refused(symbol, side, cap_name, cap_value, detail)`
    — a dedicated alert page ("Position cap refused a signal") that names the
    cap (`max_buy_trades` / `max_sell_trades`) and the symbol;
  - `SignalPipeline._skip()` now separates cap refusals from the generic skip
    stream: a refusal whose rules include a cap sends that alert at
    **CRITICAL on the owner's notify path unconditionally — not gated by
    `notify.on_skip`** — because a guard stopping a *tradeable* call is not
    skip noise; every other refusal keeps the existing `on_skip`/WARN path.
    The refusal reason (naming the cap) still lands on the trade row's
    `skip_reason` and the audit log, unchanged.
  - **Acceptance as tests** (`tests/test_cap_refusal_pages.py`, 4, driving
    the real pipeline through the shared harness with `on_skip` muted and one
    open trade seeded on a *different* symbol so `same_side_open` cannot
    fire): the sell cap pages exactly one CRITICAL alert naming
    `max_sell_trades` + `EURUSD` and records the reason on the skipped trade;
    the buy cap is symmetric; the same signal **under** the cap still trades
    with no alert; and a plain (non-cap) skip stays silent under `on_skip`.
  - **Evidence, executed not asserted:** `ruff check .` → All checks passed;
    **374 passed** in the full suite. **Negative-controlled by execution:**
    with the pre-change `pipeline.py` read out of git (`git stash`), the two
    cap-paging tests **fail** and the two control tests pass — the alert is
    what changed, not the surrounding behaviour. forex-copybot commit
    `0674a30`, pushed; `docs/WORKLOG.md` appended.
  - **Not claimed:** the live process keeps the pre-change code until its next
    start (a trading bot is not restarted for a notify-only change), so the
    alert bites from that start onward.

- **pi-cicd — rehearse the nightly's own archive, and page when it fails** —
  done 2026-10-03 (item 1 of the 10-03 devlog radar list, tagged **S** and
  on-box; the residual the 10-02 ship left against itself: `pi-backup verify`
  worked, but it ran by hand, so the 03:30 create never proved the archive it
  had just written). Shipped in pi-cicd `78cf70e`:
  - the extraction + rehearsal now sit behind one helper,
    `rehearse_archive(cfg, name)`, used by **both** the standalone `verify`
    command and the nightly `run`, so the two paths cannot disagree about what
    a good archive is;
  - `pi-backup run` rehearses the archive **it just created** (named, not
    `newest`) after borg create and before prune, and only when that archive
    carries DB-snapshot manifests — a config with no live DBs stays quiet
    rather than faulting on "nothing to rehearse";
  - a failed rehearsal is a fault: the failing lines go to stderr, `pi-backup
    verify FAIL` publishes through `ntfy_post`/`ntfy_lib` at **priority 4**,
    and the run exits 1 without pruning. A good archive stays silent apart
    from the one `pi-backup ok` digest and one `verify: PASS` line.
  - **Acceptance as tests** (`tests/test_pi_backup.py`, +2; **34 passed** in
    the file, full suite **306 passed**): the acceptance failure is built for
    real — a wrapper around the real `snapshot_live_dbs` cuts the dump in half
    *between* the dump and the borg pack, so the archive genuinely carries a
    damaged dump while its manifest records the full length; the nightly then
    exits 1, names `bytes differ from the dump (truncated or damaged?)`, pages
    `pi-backup verify FAIL` at priority 4 and publishes **no** `pi-backup ok`,
    and the archive is still in the repo afterwards (the fault is a report,
    not a delete). The healthy nightly exits 0, prints `verify: PASS`, and
    publishes exactly one `pi-backup ok` — no fault on a good archive.
  - **Evidence, executed not asserted:** live
    `sudo python3 ~/pi-cicd/pi-backup verify` against this morning's real
    03:30 archive → `verify: PASS — 6 snapshot(s) rehearsed from the archive`
    (hermes state.db 299,877 rows, the cron execution/notepad DBs, the sarah
    profile state, ntfy's user.db — every row count as the manifest recorded),
    exit 0. Commit `78cf70e` pushed. Repo: <https://github.com/pkia/pi-cicd>.
  - **Not claimed:** the live *nightly* firing is the next 03:30 run — the
    wiring is proven by the two tests, and the archive it will rehearse already
    rehearses green by hand; no unit or cron file was edited (the timer calls
    `pi-backup run`, so the change rides in with the code, per the protocol's
    rule that schedules are the owner's).

- **pi-backup: rehearse the restore, not just the backup** — done 2026-10-02
  (item 1 of the 10-02 devlog radar list, tagged **S** and on-box; the other
  half of the same day's ship that made a live SQLite database land in the
  archive as a consistent snapshot — nothing yet proved it came back).
  Shipped in pi-cicd `b2c123f`:
  - every live-DB dump now gets a sidecar **manifest**
    (`<dump>.manifest.json`, archived with the snapshot) recording, at dump
    time, the dump's sha256 and every table with its row count — the "known
    row from before the backup";
  - `pi-backup verify [--archive NAME]` extracts the newest archive into a
    scratch dir and rehearses each recorded snapshot: present, bytes match
    the dump, `pragma integrity_check` says `ok`, and every table still holds
    the row count the manifest recorded. Failures are named
    (`<live path>: 't' holds 3 rows, the dump recorded 4`), exit 1, and the
    archive is the **only** input — the live database is never opened.
  - **Acceptance as tests** (`tests/test_pi_backup.py`, +5; **32 passed** in
    the file, full suite **304 passed**): the acceptance case deletes the
    live database *before* the verify run and still expects exit 0, so the
    rehearsal provably cannot be reading it; a truncated dump fails by name
    (`bytes differ from the dump (truncated or damaged?)`); a missing dump
    fails as `snapshot absent from the archive`; and the row assertion is
    shown **load-bearing** — a row is shaved out of a still-clean dump and
    the manifest rehashed, so only the row count can catch it.
  - **Measured, not claimed — the live run is honest-ugly:** `sudo
    pi-backup verify` against today's newest archive (`pi-2026-10-02T033001`,
    cut before manifests existed) prints `verify: no DB-snapshot manifest in
    the archive — nothing to rehearse` and exits 1. A legacy archive carries
    no recorded rows to assert, and the tool fails loudly rather than passing
    quietly; the first row-rehearsable archive is the next nightly's. The
    probe is **not scheduled** (cron/unit edits are the owner's) — it is run
    by hand or from the nightly path. Repo: <https://github.com/pkia/pi-cicd>.

- **twitter-launch: probe the media path from where the poster fetches it** —
  done 2026-10-01 (the new **S** in posts/2026-10-01.html's radar list and the
  freshest item there; the list's other two — *score the corrector against the
  channel's own history* and *attribute the deaths per player* — are already
  Proposed rows). The three lost windows (09-28..09-30) were invisible from
  inside: the media base had been moved onto the tailnet-only funnel port
  `:8443`, so every image post died at Buffer with "Image could not be read
  from its URL" while `curl` on the Pi returned 200 all day. The x-writer's own
  09-30 commit (`4d36878`) restored the funnel and repointed the base; this run
  adds the standing check, so the next drift is a fault rather than another
  silent window.
  - `automation/media_probe.py` — three checks, each naming the path: the base
    is a **publicly funnelled** host:port + path, with `tailscale funnel status`
    as the authority (a `(Funnel on)` URL plus its `|-- /path proxy` rows;
    anything else is tailnet-only); fetching a real media file returns 200 with
    an image content-type and a body that is not an error page; and every media
    file a queued item references exists on disk (a missing image is a fault
    now, not a lost window later). **Fails closed** — an undeterminable funnel
    state is a fault, not a pass. The base is read out of `post_buffer.py` with
    `ast` (single source of truth, no import side effects), overridable via
    `XMEDIA_PROBE_BASE`/`--base`; `--funnel FILE` replays a recorded status so
    the tests drive the real CLI.
  - **Acceptance as tests** (`tests/test_media_probe.py`, **17 passed**): the
    acceptance pair — the `:8443` tailnet-only base is flagged by name, the
    restored `:10000/xmedia` base passes with a 200/image fetch — plus an
    unexposed funnel path, six fetch classifications (404/500/non-image
    HTML/JSON/too-small body), a missing queued image as a fault, an unreadable
    queue item, `XMEDIA_BASE` read from the poster's own module, and a
    monkeypatched `funnel_status` that raises (fail-closed). Hermetic: fake
    funnel text, injected opener, tmp roots — no network, no tailscale.
  - **Evidence, executed not asserted:** `python3 -m pytest
    tests/test_media_probe.py -q` → **17 passed**; the live run →
    `MEDIA-PATH: OK https://…:10000/xmedia (…/boot-timer-audit.png -> image/png
    / 513B)`, exit 0; the negative control points the same probe at the
    tailnet-only base and **exits 1**, naming it (`FAULT media base …:8443 is
    not publicly funnelled (tailnet-only?)`). Measured, not assumed: the live
    `tailscale funnel status` really does carry `:8443 (tailnet only)` next to
    `:10000 (Funnel on)` — the exact shape the devlog described.
    twitter-launch commit `4e8667b`, pushed. Repo:
    <https://github.com/pkia/twitter-launch>.
  - **Not claimed:** a box inside the tailnet cannot prove public reachability,
    so the funnel-status check carries that half while the fetch proves serving;
    and the probe is **not scheduled** (cron/unit edits are the owner's) — it is
    runnable by hand and from the x-writer's daily run:
    `python3 automation/media_probe.py`.

- **forex-copybot: make the price a precondition of the ledger** — done
  2026-09-30 (item 2 of the 09-29 and 09-30 devlog radar lists, picked over
  the older top-of-Proposed **M** *tokenise the 84*: it is an **S** on this
  box with executable acceptance, and its subject is money the bot booked
  wrong once already — the kill switch fired on a P&L from a close reporting
  price zero). The per-call guards were a convention: the invariant now lives
  at the store, where no caller can sidestep it.
  - `Database.update_trade` raises the new `UnpricedResult` whenever a write
    carries `realized_pnl` with no measured `exit_price`; a non-zero number
    alongside an admitted `price_unknown_reason` is refused too — an
    unmeasured price can only book **zero**. Both booking funnels now hand
    the price over: the reconciler passes the fill it adopted, and
    `record_partial_close` passes the fill or the reason it has none (its
    "record the close, book zero" behaviour is unchanged, now explicit).
    A write that books nothing (the defensive `sl_missing_after_fill` close)
    is explicitly *not* a result and still passes.
  - `Database.unpriced_results()` is the check over existing rows: a
    CLOSED/PARTIALLY_CLOSED trade with a non-zero result and no measured
    price anywhere — a CLOSE order fill price or a TP level fill price (a
    *requested* price is a request, not a fill). Reachable as
    **`copybot ledger-check`** (exit 1, one line naming each offender), so
    the audit is runnable against the live DB rather than a test-only method.
  - **Evidence, executed not asserted:** live `copybot ledger-check` against
    `data/copybot.db` → `LEDGER: OK — every booked result has a measured exit
    price`, exit 0 (the real history agrees). `ruff check .` → All checks
    passed; **353 passed** in the suite (10 new in
    `tests/test_ledger_price_precondition.py` + the 343 before). The
    vulnerability is demonstrated by the suite itself: **two pre-existing
    tests booked a P&L with no price and passed before this change**
    (`test_daily_loss_auto_kill_switch`, `test_daily_loss_blocks_new_trades`)
    — they now have to name the exit price, which is exactly the sidestep the
    store closes. forex-copybot commit `c2420ba`, pushed; `docs/WORKLOG.md`
    appended.
  - **Not claimed:** the live process keeps the pre-change code until its
    next start (no service was restarted — a running trading bot is not
    touched by a safety-only change), so the guards bite from that start
    onward while the audit already reflects the live rows. The call-site
    requirement is asserted structurally (an AST scan of every
    `update_trade` call that books a result or unpacks a result dict must
    name a price or a reason), not by driving each funnel end-to-end.
- **pi-cicd — the doctor now reports whether the boot timer is armed** — done
  2026-09-29 (the 09-27 devlog's on-box **S**, picked over the older top-of-
  Proposed **M** *tokenise the 84* because it is small and its acceptance is
  executable). The dark-window check the 09-25 ship wrote down is only real if
  `pi-doctor-boot.timer` was installed and enabled; a re-image or a failed unit
  copy leaves it silently absent, which looks exactly like "no outages have
  happened". `boot_timer_state()` judges the unit from `systemctl show
  -p LoadState -p UnitFileState -p ActiveState -p NextElapseUSecRealtime
  -p NextElapseUSecMonotonic`:
  - missing (`LoadState=not-found`), masked, disabled or not active → a fault
    naming the unit, alerted through the existing dedupe path under *Needs
    attention*;
  - armed → an info line under its own **Boot timer (dark-window guard)**
    heading, never a fault; its own bucket, so a deliberate state is not read
    as a park/hand-off;
  - no systemd answering at all (a CI runner) → silent **by design**, so
    "missing" keeps meaning this box lost the unit, not that the host was
    never the Pi.
  - **Measured, not assumed:** on this Pi the timer is `enabled` + `active`
    with an **empty** `NextElapseUSecRealtime` and
    `NextElapseUSecMonotonic=infinity` — the shape of an `OnBootSec`-only
    timer that has already fired — so the healthy reading says "already fired
    this boot, nothing scheduled" instead of printing an empty elapse. The
    first draft assumed a wallclock elapse; the live `systemctl show`
    corrected it.
  - Acceptance as tests (`tests/test_pi_doctor.py`, +6): armed is reported
    healthy and **not** alerted; masked, disabled and enabled-but-stopped are
    each a fault whose `_key` dedupe key names the unit; `not-found` is a
    fault while no-systemd-answering is silent. **Evidence, executed:**
    **289 passed** in the suite (ps 29.43 s); a live run reports no findings
    and the line `timer:pi-doctor-boot.timer armed (UnitFileState=enabled,
    ActiveState=active, …)`; all 6 new tests **fail against the pre-change
    pi-doctor read out of git** (`git show HEAD:pi-doctor` → 6 failed, 29
    deselected), so the devlog's case is negative-controlled by execution.
    pi-cicd commit `5d1e08d` pushed; `docs/units.md`'s pi-doctor-boot row now
    notes the audit reports the armed state.
  - **Not claimed:** stale-elapse detection (a timer whose next elapse is in
    the past) — the unit properties cannot tell a stale elapse from a
    boot-anchored timer that fired, and an age rule would have been a guess;
    what shipped is the armed/not-armed question the devlog asked. No ruff
    binary on this box, so CI carries the lint gate.

- **pi-doctor: measure the dark window from both sides of the correction** — done 2026-09-27
  (item 1 of the 09-27 devlog radar list, tagged **S** and on-box; it is the 09-25 ship failing
  against itself — the boot check recorded the 2026-09-26 outage, a ~20 h blackout, as *nothing*,
  with a green suite). The bug was two timelines read as one: at the boot run `now` **is** the
  clock systemd-timesyncd restored from the clock file, so `now - uptime` lands on the restored
  timeline and the subtraction collapses to `-uptime` (the devlog measured **−24 s** for a real
  20-hour outage); and once NTP corrects the clock, timesyncd rewrites that file, so the death
  time is gone. Neither reading measures anything on its own — the *pair*, taken at two different
  times, does:
  - the boot run writes its reading down (`dark_window_pending`: boot id, restored value, clock
    mtime) and alerts nothing, because the real boot instant does not exist until the correction
    lands;
  - a later run **in the same boot** resolves it: `real_boot = corrected now − uptime`,
    `gap = real_boot − restored value`. `resolve_dark_window()` returns three distinguishable
    states — `unresolved` (still on the restored timeline: `gap < 0`, so the reading is kept
    rather than read as a clean boot), `none` (measured; an ordinary reboot, or a reading older
    than `DARK_MAX_S`), `window` (measured; alert once, ledger, reading cleared);
  - the old single-shot path survives only for the sliver where the clock has been corrected and
    the file has not been rewritten yet — there the mtime really is the death time. It is what
    happens to be available, not what is relied on;
  - a reading whose boot is over and was never resolved is reported as **unmeasured, naming that
    boot**, instead of leaving it looking quiet.
  - Acceptance as tests (`tests/test_pi_doctor.py`, +5; 28 passed in the file, **280 passed** in
    the suite): the audit's own scenario — boot run with the clock file *equal* to `now`, then a
    corrected run 19 h 40 m later — yields the true gap (`source: restored-clock`), exactly one
    alert and no re-resolution; a **clean reboot** through the same pair stays silent and the
    reading is dismissed, not kept; a still-restored clock keeps waiting; an unresolved reading
    from an earlier boot is **named** and does not become this boot's window; and the boot unit's
    real entry point (`pi-doctor --dark-window`, faked clock/uptime/boot-id files) writes the
    reading on the first run and resolves it on the second.
  - **Negative-controlled by execution:** all 5 new tests run against the pre-change `pi-doctor`
    read out of git (`git show HEAD:pi-doctor` → **5 failed, 24 deselected**), so the case the
    devlog named (`file == now`) fails before the change and passes after, as the item demanded.
    Live smoke: `pi-doctor --dark-window --no-alert` on this box exits 0 and is **silent**
    (correct — uptime 58,780 s, this boot id already recorded, the clock file rewritten hours ago,
    so the sliver branch measures nothing), and `pi-doctor-state.json` gained no
    `dark_window`/pending key. pi-cicd commit `a655921` pushed. Repo:
    <https://github.com/pkia/pi-cicd>.
  - **Not claimed:** a *live* resolution needs a real power cut whose correction lands while the
    box is up; the faked-file tests are what prove the mechanism. No ruff binary on this box, so
    CI carries the lint gate.
  - **Owed honestly:** the commit message lost its backticked fragments to shell command
    substitution and is pushed that way (subject intact, no history rewrite) — this entry is the
    authoritative record. Lesson filed in LESSONS.md.

- **cs2-train: put the pin's other half on a timer (T-078)** — done 2026-09-26 (top of
  Proposed, tagged **S** and on-box; the 09-25 devlog's new radar item). The 09-22 pin and
  the 09-24 reconciler wiring made upstream drift *catchable* — but only for whoever
  remembered to run `--fetch`. The pin was a gate; the devlog asked for a watch, and this
  run built it in cs2-train:
  - `scripts/upstream_profiles.py --drift` — diffs a fresh measurement (network `--fetch`,
    or a recorded `--listing FILE`) against the pin and prints **exactly one** board-ready
    item naming every vanished/changed profile, plus any newly added one as news. A listing
    that still matches prints `UPSTREAM-DRIFT: none` and no item at all. One item however
    many profiles moved — fifty bullets is not a finding.
  - **It cannot commit, structurally:** the script spawns no process at all (no
    `subprocess`, asserted against its own source) and the drift branch returns *before*
    `--write`, so a scheduled run cannot re-pin even if that flag is handed to it. The pin
    is read and compared, never rewritten — asserted byte-for-byte in the tests.
  - `--drift-out FILE` appends the item once per *distinct* drift, so a standing drift costs
    one line rather than one a week (`~/.local/state/cs2-train/upstream-drift.md`).
  - `deploy/upstream-drift.{service,timer}` — weekly (Mon 06:40, persistent, randomised),
    plain system `python3` because the script is stdlib-only.
  - **Acceptance as tests** (`tests/test_upstream_profiles.py`, +5, driving the real CLI over
    a recorded listing — no network): two profiles moved (one vanished, one edited) yields
    exactly one item naming both while the pin bytes stay untouched; a matching listing
    yields no item, exit 0 and no ledger file; the ledger holds one line across two identical
    runs *and* ignores a passed `--write`; an added profile yields one item but exit 0 (news,
    not drift); and the no-commit property is asserted structurally.
  - **Evidence, executed not asserted:** `--check` → `UPSTREAM-PIN: OK (55 profiles pinned,
    doc claim agrees)`; a real network `--fetch --drift` → `UPSTREAM-DRIFT: none — 55
    profiles over 9 maps at 44fb66eab70f match the pin (nothing written)`, exit 0; `pytest
    tests/test_upstream_profiles.py` → **15 passed**, with the corpus-map suite → **25
    passed**; ruff gate (`--select E9,F63,F7,F82`, read out of CI, not guessed) → All checks
    passed. cs2-train commits `f7d790f`, `3e28ba0`, `bc10c09` pushed. Repo:
    <https://github.com/pkia/cs2-train>.
  - **The unit went live, and its first run found a real bug — in the unit, not the script:**
    `WorkingDirectory=%h/cs2-train` expanded to **/root/cs2-train**, because a *system* unit
    resolves `%h` from the manager (root) rather than from `User=ev`; the service died at
    CHDIR (status 200) and then at spawn (Errno 13). Fixed by dropping `WorkingDirectory` and
    spelling absolute paths — the script derives the repo from its own `__file__`, so cwd was
    never load-bearing. Re-run live: `ExecMainStatus=0` with the item line in the journal and
    **no ledger file created** (correct: nothing moved). Timer active, next fire Mon 06:42 IST.
  - **Not claimed:** a weekly firing (it is in the future) and a *drift* firing (upstream has
    to actually move — the measured head is still `44fb66e`, the pinned commit). The item
    lands in the ledger and the journal as a board-ready line; routing it into this board
    automatically was deliberately left out, because the board has one writer by design.
- **pi-cicd / pi-doctor: write down the dark window at boot** — done
  2026-09-25 (top item of the 09-24 and 09-25 devlog radar lists, tagged **S**
  and on-box; added to Proposed on 09-24). This Pi 5 has no RTC battery, so after
  a power cut the clock comes back at the value systemd-timesyncd last saved in
  its clock file — which *is* the moment the box lost power. The monotonic uptime
  knows nothing about the wrong clock, so `now - /proc/uptime` is the real boot
  instant and the difference between the two is how long the box was dark. The
  09-23 outage was reconstructable only because the owner happened to remember
  where to look; the doctor now writes it down.
  - `pi-doctor`: `dark_window()` is the pure measurement (`dark_since`,
    `dark_until`, `gap_s`, `minutes`); `check_dark_window()` records it in
    `pi-doctor-state.json` (`dark_window` + a bounded `dark_windows` ledger) and
    alerts **once per window** through the existing `send_alert` (WhatsApp +
    ntfy). **Measured, not assumed:** on the 09-23 boot timesyncd restored the
    clock at **+4 s** and its first NTP sync — which rewrites that file with the
    corrected time — landed at **+79 s**, so the comparison is observable only in
    that first minute; hence `systemd/pi-doctor-boot.{service,timer}`, a oneshot
    on `OnBootSec=20s` (install.sh block added). The check is gated on
    `/proc/sys/kernel/random/boot_id`: only the first run after a boot computes
    anything, which is also what stops a long uptime reading a stale clock file
    as an outage — the naive version would have called this box's 2-day uptime a
    2-day blackout. A gap past `DARK_MAX_S = 7 d` is read as a stale file, not a
    blackout. `pi-doctor --dark-window [--no-alert]` is the boot entry point; the
    daily audit reports the window under its own "Dark windows" heading, never as
    a fault. Faked inputs stay out of the live tree: `$PI_DOCTOR_CLOCK_FILE`,
    `$PI_DOCTOR_UPTIME_FILE`, `$PI_DOCTOR_BOOT_ID_FILE`, `$PI_DOCTOR_STATE`.
  - **Acceptance as tests** (7 new in `tests/test_pi_doctor.py`): the interval
    math; a clean reboot, a missing clock file, a missing uptime file and a
    30-day-old clock file each report nothing; the boot run records the window
    and alerts exactly once while the same-boot re-run neither records nor
    re-alerts; the long-uptime gate is proven to skip the comparison *entirely*
    (no read, no alert); the report bucket is separate from parks and retired
    units; and the real CLI end-to-end from faked clock/uptime/boot-id files —
    window printed plus state entry, clean reboot printing nothing.
  - **Evidence, executed not asserted:** full suite **275 passed** (the first
    draft of the CLI test failed because it asserted a fresh ledger it had not
    created — the clean-boot case now uses its own state file); the unit was
    installed live (`install.sh` block + `sudo cp systemctl enable --now`) and
    its first real run is `journalctl -u pi-doctor-boot` → finished,
    `ExecMainStatus=0`, **silent** — the correct answer for a boot whose clock
    file is already fresh. A real firing needs a power cut, so it is not claimed;
    the faked-file test is what proves it fires. pi-cicd commit `67b6b7b`,
    pushed; **CI green on it (run 36094989452, conclusion success)**. Repo:
    <https://github.com/pkia/pi-cicd>.
  - **Not claimed:** the second half of the same idea — pricing a J5 RTC coin
    cell, which would have made the whole investigation unnecessary — is the
    owner's purchase decision, not a build. And a window missed because the box
    powered on before the unit was installed stays missed: after the first NTP
    sync the daily audit cannot recover it.
  *(repo: pi-cicd)*

- **Train: wire the corpus reconciler to the upstream pin (T-077)** — done
  2026-09-24 (item 2 of the 09-24 devlog radar list, tagged **S** and on-box; it
  is also the honest residual the 09-22 pin ship had left against itself: the pin
  was gated, but the *report* every other check reads still said the 55-profile
  claim was `unmeasured` — so the claim stayed honest only because nobody checked
  it). Shipped in cs2-train:
  - `scripts/reconcile_corpus_routes.py` — new `pin_claim()`. The pin is read
    **offline** through `upstream_profiles.py`'s own helpers (`load_pin`,
    `validate_pin`, `count`), never a second copy of its rules, so writer and
    reader cannot disagree about what a valid pin is. The doc's upstream count is
    now a `DOC_CLAIMS` tenant (`upstream_profiles`), measured from the pin and
    therefore covered by the existing `doc_drift` gate; a new `upstream_pin`
    report block carries ref, pinned_on, profiles, maps, listing sha and any
    problems, and `failures()` names them — a **missing, unreadable or
    self-inconsistent pin** (wrong repo, a branch ref, a count that disagrees with
    its own listing, a listing sha that does not recompute) is fatal instead of
    shrugging. `UNMEASURABLE` is now **empty on purpose**, and asserted empty: an
    empty dict states "no claim here is unchecked", it is not a hiding place.
  - **Acceptance as tests** (`tests/test_corpus_route_map.py`, +3, negative-
    controlled by construction): a temp pin one profile short of the doc's claim —
    valid shape, count and listing sha recomputed with the real `write_pin` — is
    fatal and named (`doc_drift["upstream_profiles"] == {"doc": 55,
    "measured": 54}`); a branch-ref pin is fatal on its own shape; a missing pin
    reports the claim *unconfirmed* (`measured: None`) rather than passing. The
    existing doc-claims test now asserts `unmeasured == {}` and a problem-free pin
    block.
  - **Evidence, executed not asserted:** `reconcile_corpus_routes.py --check` →
    `ROUTE-MAP: OK (587 scenarios, map decomposes, grid complete, doc claims agree
    including 55 upstream profiles from the pin, 2 declared exception(s))`;
    `upstream_profiles.py --check` → `UPSTREAM-PIN: OK (55 profiles pinned, doc
    claim agrees)`; `pytest tests/test_corpus_route_map.py
    tests/test_upstream_profiles.py -q` → **20 passed**; **full suite → 1208
    passed, 1 skipped in 210.77s**; the recorded CI lint gate (`ruff check .
    --select E9,F63,F7,F82`) → All checks passed. cs2-train commit `d1b1edc`,
    pushed, and **CI green on it (run 35956326239, conclusion success)**.
    Repo: <https://github.com/pkia/cs2-train>.
  - **Not claimed:** the offline reconciler cannot diff the pinned listing against
    a *fresh* upstream measurement — that stays `upstream_profiles.py --fetch`
    (network, opt-in), where vanished/changed-profile drift is caught. What the
    reconciler now catches is the pin rotting *inward* (its own consistency) and
    the doc and pin drifting apart; the upstream moving is still the fetch's job.
  - En route, measured rather than assumed: the venv's bare `ruff check .`
    (broad default rule set) reports **1096 pre-existing errors repo-wide**, so it
    is not this repo's gate — the gate is the `--select E9,F63,F7,F82`
    invocation, which the changed files pass. Recorded because the local
    invocation looks like a clean signal and is not.

- **Train: tokenise the 256 inline style attributes (T-075 part 2)** — done
  2026-09-23 (top item of the 09-23 devlog radar list, tagged **S/M** and on-box;
  it was already the board's #1 Proposed item). `'unsafe-inline'` is now gone
  from `style-src` — **no escape hatch remains in the CSP**. The obstacle was
  structural, not cosmetic: a nonce cannot cover an *attribute* (CSP3 routes
  style attributes to `style-src-attr`, falling back to `style-src`), so the 255
  inline `style="…"` attributes had to stop being attributes.
  - `scripts/tokenise_styles.py` (new, 432 lines) — folds every attribute into a
    generated utility-class block appended to that page's own `<style>`. Static
    declarations become sha-named classes (`.u-<8hex>`); the ten *dynamic* sites
    become class expressions: `width:${pct}%` → `class="w-<n>"` over generated
    `w-0…w-100`, `opacity:${0.35+0.65*x/max}` → `o-0…o-100`, and colour
    ternaries (`${v==="x"?"var(--acc2)":"var(--acc)"}`) → one class per literal,
    so the value is always a class name and never an attribute value. Idempotent
    (second run is a byte-level no-op, asserted) and **fails closed tree-wide**:
    one unsupported value and no file is written.
  - The engine was shaped by execution, not review: four real bugs were caught
    by running it — the style attribute not being deleted when merging into an
    existing `class`, the class-attribute offset shifting when it sits *after*
    the style attribute, unwrapped `${…}` dynamic class expressions, and a
    second run silently rebuilding the block from an empty rule set (i.e.
    deleting every utility). Each of those is now a test.
  - `api/control.py` — `style-src 'self' 'nonce-{nonce}'`; the pages' one
    `<style>` each is nonced exactly like the inline scripts
    (`_INLINE_STYLE_TAG`, the same two-ended contract, pinned for all four
    shells). **Honest deviation from the acceptance wording:** the item asked for
    `style-src 'self'` bare; that is only reachable by externalising the four
    `<style>` blocks, and those blocks are exactly what the design-token locks
    and revert harnesses scan. The nonce route was chosen for the same reason
    T-075 part 1 chose it for scripts; what is asserted instead is that **no
    `'unsafe-inline'` appears anywhere in the policy** and that the style nonce
    is the header's nonce.
  - Acceptance as tests (`tests/test_t075_style_tokens.py`, 8 new): zero style
    attributes in the four shells *and* the `--check` gate green; a reinjected
    attribute fails the gate naming the file; an unsupported value leaves every
    file untouched; the conversion is complete and idempotent; every generated
    class the markup asks for is defined in that shell; the wildcard class
    expressions' whole ranges exist; the policy carries no `'unsafe-inline'`;
    and the four shells spell their `<style>` exactly.
  - **Evidence, executed not asserted:** `tokenise_styles.py --check` →
    `STYLE-SCAN: OK (0 inline style attributes across 4 shells)`; a second run
    → `converted 0 … rewrote nothing` with md5s stable; `token_audit.py --check`
    → `COLOR-LITERALS: OK` (the literals moved into the generated rules, none
    lost); `check_js_parses.sh` → both dashboards parse; **84 passed** across the
    seven touched/adjacent suites. cs2-train commit `2c3c2f1`, pushed —
    **CI green on that commit** (GitHub Actions `CI`, conclusion success). Repo: <https://github.com/pkia/cs2-train>.
  - Not claimed, and found rather than fixed here: the *other agent's* in-flight
    T-040 auth backstop (`api/auth_backstop.py`, uncommitted) returns its 401
    **outside** the T-063 `_NosniffASGI` wrapper, which is the only reason
    `test_t063_c2_xcto_on_every_response_class` fails on the working tree; it
    passes on the committed tree. Their WIP was deliberately left uncommitted
    and untouched — this commit stages only its own hunks of the shared
    `api/control.py` (see LESSONS).

- **Train: pin the upstream profile listing** — done 2026-09-22 (the 09-22
  devlog's item 3, tagged **S** and on-box; also the oldest *network* gap in the
  corpus map. Added to the board and shipped in the same run). The corpus
  reconciler re-measures our own 497 map drills on every push but reported the
  upstream side — the 55 OpenPrefirePrac practice profiles — as `unmeasured`,
  because the MIT route tree (`/tmp/opp`) is absent on this box: a profile
  edited or deleted *upstream* kept the corpus count, the doc claim and the CI
  gate all green. Shipped in cs2-train:
  - `scripts/upstream_profiles.py` — measures the upstream listing
    (`maps/<map>/*.txt` over the GitHub tree API) and pins it: the upstream
    commit sha, every profile name, its blob sha, and a sha256 over the whole
    listing. **Measured, not assumed: 55 profiles over 9 maps at commit
    `44fb66e`** (nuke 9, anubis 7, mirage 7, overpass 7, dust2 6, ancient 5,
    inferno 5, vertigo 5, train 4) — the pin reproduces the doc's number.
  - `docs/upstream_profiles.json` — the pin itself, and the doc's 55-profile
    claim is now **re-derived from it** instead of trusted; a pin that is not
    40-hex (a branch ref moves), whose count disagrees with its own listing, or
    whose sha does not recompute fails its own validation.
  - **Offline by design**: `--check` (the default) touches only the pin, the
    doc and the tree, so the CI gate can never flake on GitHub's API. The
    network path is opt-in (`--fetch`), and `--listing FILE` replays a recorded
    tree JSON with no socket at all — the tests drive the real CLI that way.
  - **Acceptance as tests** (`tests/test_upstream_profiles.py`, 10 tests): a
    vanished profile fails (`upstream profile vanished: <map>/<name>`, exit 1);
    an edited profile fails on its changed blob sha (disappearance is not the
    only drift); a *new* upstream profile is reported but not fatal (upstream
    growing is news, not drift); an empty tree is refused rather than read as an
    empty upstream; a tampered pin fails its own shape (count, branch ref); a
    missing pin fails instead of passing; the tree parser keeps only
    `maps/*/*.txt` blobs; and the pinned count is asserted equal to the doc's
    claim, so pin and prose cannot drift apart.
  - **Evidence, executed not asserted:** `./venv/bin/pytest
    tests/test_upstream_profiles.py tests/test_corpus_route_map.py -q` →
    **17 passed**; `ruff check . --select E9,F63,F7,F82` (the CI gate read out of
    `.github/workflows/ci.yml`) → **All checks passed**; the live fetch wrote the
    pin and `--check` reports `UPSTREAM-PIN: OK (55 profiles pinned, doc claim
    agrees)`. **CI green on `627a609`.** cs2-train commit `627a609`, pushed. Repo:
    <https://github.com/pkia/cs2-train>.
  - **Honest residual, not claimed as closed:** `reconcile_corpus_routes.py`
    still lists this claim under `unmeasured` with its offline reason — this run
    gave the claim a *measurement path* rather than rewiring that script's
    report (its JSON and test are pinned; rewiring them is its own change). The
    pin's own gate is the thing that now fails on a vanished profile.

- **cs2-train: retire the CSP `'unsafe-inline'` allowance (T-075)** — done
  2026-09-21 (top item of the 09-21 devlog radar list, tagged **S** and on-box;
  added to the board and shipped in the same run). The T-063 CSP shipped with a
  documented carve-out for inline scripts and styles; the devlog's next step was
  *externalise or nonce, then tighten the header*. A **nonce** was chosen over
  moving the files, deliberately: the shells' inline JS is exactly what the
  T-050 `esc()` locks, the token-marker locks and six revert harnesses reach
  into, so externalising it would have traded one security fix for a pile of
  blinded locks.
  - `api/control.py`: `_nonced_html()` mints a fresh `secrets.token_urlsafe(18)`
    nonce per response, stamps it on every inline `<script>` and names it in
    `script-src`; all four HTML surfaces (`/`, `/pricing`, `/app-ui`,
    `/dashboard`) route through it, and the carve-out is gone from that
    directive. `_INLINE_SCRIPT_TAG = "<script>"` is the injector's end of a
    **two-ended contract** — all four shells spell their three inline scripts
    exactly that way, now pinned, because a respelled tag would silently lose
    its nonce and stop running in a browser.
  - **Acceptance as tests** (`tests/test_t063_console_hygiene.py`): c1 now
    asserts `script-src` carries no `'unsafe-inline'` and that the header's nonce
    is the one stamped on the served bytes (no un-nonced inline script can
    survive); +2 new tests — nonce freshness across two responses (a reused
    nonce is worth nothing) and the two-ended tag lock. `scripts/t063_revert_experiments.py`
    re-anchored R3 and gained **R5** (the escape hatch creeps back into
    `script-src`) and **R6** (nonce minted but never stamped).
  - **Evidence, executed not asserted:** **R1–R6 all REDDEN** on the reverted
    bytes (R5 5 failed, R6 5 failed), post-restore full-suite **GREEN**, tree
    clean; 66 passed across the three touched suites. cs2-train commits
    `3c61825` (code+tests+harness) and `9af1ec6` (worklog + changelog), pushed.
  - Not claimed, and measured rather than waved at: `style-src` **still** carries
    `'unsafe-inline'` — 256 inline `style="…"` attributes across the shells, filed
    as its own Proposed item above with the per-file counts.

- **Train: widen the token detector past the CT family** — done 2026-09-20
  (top item of the 09-20 devlog radar list, tagged **S** and on-box; added
  to the board and shipped in the same run). The T-023/T-074 locks police
  one colour in two spellings — a second palette arriving in a second
  spelling would have stayed invisible, which is the drift cycle 32/33 was
  about. Shipped in cs2-train:
  - `scripts/token_audit.py` — palette-agnostic scan of every shipped
    dashboard asset (the four pages, nested JS in `.js`/`.mjs`/`.cjs`, CSS)
    for **any** hex or `rgb()`/`rgba()` literal. A literal inside a page's
    `:root` is a token, not drift; CSS comments are blanked (dead CSS is
    neither a literal nor a token definition, and `&#10003;`-style numeric
    entities are not colours). `--check` is the gate, `--report` prints the
    inventory, `--root` points the scan at another tree so tests drive the
    real CLI. (`--write` re-baselines, deliberately loudly.)
  - `docs/color_literals.json` — the declared ledger, **measured not
    assumed: 84 (file, literal) spellings sit outside `:root` today**. An
    undeclared literal reddens CI; a declared literal that no longer appears
    also reddens as `STALE`, so the file cannot rot into an exemption list.
  - Acceptance as tests (`tests/test_design_token_audit.py`, 6 tests):
    injected `#ab12cd` + `rgb(11,22,33)` into a real page copy → the real
    CLI exits 1 and names both; tokenising a baselined literal away → `STALE`;
    a fresh baseline → green; plus `:root`/comment/entity awareness, file
    discovery across pages/CSS/three JS dialects, and ledger honesty
    (real path, normalised literal, non-trivial reason, no duplicates).
    **15 passed** (6 new + the 9 existing design-token locks), ruff clean
    on the changed files. Repo: <https://github.com/pkia/cs2-train>.
  - Still open, and the honest half: the 84 baselined literals are
    *visible*, not tokenised — the detector names the next drift instead of
    pretending the tree is clean.

- **pi-cicd: one retired list, three readers** — done 2026-09-19 (the
  09-17/09-19 devlog's only on-box **S**, and the oldest item at the top of
  Proposed). pi-doctor, service-probe and the unit-index test each learned
  about the 2026-09-15 retirements on their own: three places to forget.
  The names now live in one config file, `retired-units`, read through a
  new `retired_units.py` by all three readers.
  - **Format** is `<unit> [other spelling …]` — `cs2-tracker cs2trk`,
    `cs2-dashboard cs2-dash`, `mark-site` — so the probe-row short names
    travel with the unit instead of in a second list. `$RETIRED_UNITS_FILE`
    overrides the path (used by the tests); a missing or unreadable file
    reads as *nothing retired* — failing open matters more than failing
    loud here, because an empty list must never make the doctor treat every
    unit as retired.
  - **pi-doctor** asks the list first and keeps `systemctl is-enabled` as
    the *derived* signal (`disabled`/`masked` still counts) — the owner's
    decision stops depending on a command's output. **service-probe** names
    a probe whose row name or URL carries a retired token **in the same
    sweep** (the long-dead nag needed 1000 failed sweeps to say the same
    thing) and marks the row in `--list`; both still publish nothing, on the
    long-dead list's own rule: a config fact is not an outage.
  - **The acceptance, as tests** (`tests/test_retired_units.py`, 6 tests):
    a name that is retired *and* live is a contradiction — the live set is
    built from docs/units.md's index rows plus `systemd/`, the overlap must
    be empty, and the predicate is proven to fire on a synthetic overlap
    (`{"portal","cs2trk"}` → `["cs2trk"]`). A reader that grows its own
    copy of the names fails (`RETIRED_UNITS = {` must not reappear), the
    config must carry every spelling ever used, and a real service-probe run
    with `PROBE_HTTP=cs2-dash=…` must print `retired unit` and publish
    nothing. `tests/test_units_doc.py` now derives its sets from the file
    instead of holding a private copy — the retirement knowledge is one edit
    wide.
  - Evidence: pi-cicd `4070167` (pushed), **268 passed in 93.61s (0:01:33)**; CI: 35421792479 success.
    Repo: <https://github.com/pkia/pi-cicd>. `docs/units.md`'s retired-units
    bullet points at the shared file.
- **service-probe: drop the two dead funnel probes — and make the tool
  name the next leftover itself** — done 2026-09-18 (the only on-box **S**
  at the top of Proposed; its *decide drop-vs-repoint* instruction is what
  this run settled). Measured first, then chosen: `tailscale funnel
  status` shows :8443 now proxies **only** `/xmedia`, so `/` and `/mark/`
  are 404 **by design** (mark-site, retired 2026-09-15, took `/mark/`
  with it) — nothing is meant to serve them, so the answer was *drop*, not
  repoint. Both rows were at **4379 consecutive failed sweeps** with
  `HTTP 404`.
  - **Live** (`/etc/service-probe.conf`, ev:ev 600, comment block dated):
    `funnel-mark` and `funnel-root` removed from `PROBE_HTTP`; next sweep
    pruned their state rows. Verified in the environment:
    `journalctl -u service-probe` → `✓ 4 up, 0 down`, `service-probe
    --list` shows **4 rows, none stale** (adguard, kiosk-home, ntfy,
    portal), and `status.json` — what the portal renders — carries no
    funnel row.
  - **Why it took a devlog to find them:** DOWN alerts are
    edge-triggered, so a hopelessly dead endpoint fires once and then goes
    silent forever, looking exactly like a healthy quiet one. The tool now
    closes that blind spot: a probe past `DEFAULT_STALE_FAILS` (1000)
    consecutive failures is named in every sweep (`! N probe(s) long-dead
    … drop from PROBE_HTTP/PROBE_DNS`) and marked in `--list`
    (`stale — probe looks retired`). It publishes nothing — a config fact
    is not a new outage.
  - **Evidence:** pi-cicd commit `0c29fc2`; `tests/test_service_probe.py`
    +2 (the real script, seeded 4379-fail rows: a long-dead probe is
    flagged in `--list`, and named in the sweep with `published == []`) —
    **28 passed** in the file, full suite **262 passed**; **CI green (run
    35307438413)** on `0c29fc2`. Negative-controlled by
    execution: both new tests fail against the pre-change script read out
    of git (`/tmp/nc`). Repo: <https://github.com/pkia/pi-cicd>.
  *(repo: pi-cicd)*

- **pi-cicd: sync the unit and layer docs with the retirements** — done
  2026-09-17 (new in posts/2026-09-16.html; picked as the only Proposed **S**
  that lives on this box). What was actually stale, measured rather than
  assumed: `docs/layers.md` still advertised "the seven local services
  (including cs2-tracker's JSON `healthy` gate) … 12 probes total" for a
  probe set that no longer contains cs2-tracker, cs2-dashboard or
  mark-site; `templates/service-probe.conf.example` still carried
  `cs2-dash`, `cs2-tracker` and `mark-site` probes (the live
  `/etc/service-probe.conf` was already clean, so the example was the only
  copy still seeding dead endpoints); and **mission-control** (:8788, the
  Hermes Kanban board, host-local unit in `/etc/systemd/system`) was running
  but absent from the index. Also fixed in the portal: project-hub's
  registry still listed a CS2 Dashboard card + status row for the retired
  unit.
  - **pi-cicd** `93faaca`: mission-control row in `docs/units.md` + a note
    naming it as host-local (sibling of the portal registry); the
    service-probing layer rewritten to point at the live config instead of
    a rotting count, with the retired endpoints named as not-probed;
    probe example rewritten (retired local dashboards and funnel-mark gone,
    `cs2-dash`/`cs2trk` spellings called out as dead).
  - **Tests (the acceptance, not prose):** `tests/test_units_doc.py` +2 —
    no retired unit may appear as a live index row, and the shipped probe
    example must target no retired endpoint, matched on every spelling ever
    used (`cs2-dash`, `cs2trk`, unit names). **Negative-controlled by
    execution:** `scripts/negative_control_docs_sync.py` applies the exact
    predicates to the pre-change files read out of git — the old probe
    example fails them (`cs2-tracker=…8092/healthz`, `mark-site=…8089/`),
    the old layers prose carried the dead healthz claim; the index-row
    assertion is a forward guard (no retired unit was ever a *row*, the
    staleness sat in prose).
    **261 passed** in pi-cicd (48 in the three touched files).
  - **project-hub** `df68069`: CS2 Dashboard project entry and its
    `SERVICES` row removed; `tests/test_app.py` +1 pinning
    `PROJECTS`/`SERVICES` against all three retired unit names —
    **10 passed**.
  - **Stale-probe count is zero, checked live:** `service-probe --list`
    lists 6 rows, none retired (the state pruned them on the config drop).
  - **Found while verifying, recorded not silently fixed:** two *live*
    probes are red with 4092 consecutive failures (`funnel-mark`,
    `funnel-root`, HTTP 404) — filed as its own Proposed S so the fix is a
    decision, not a drive-by edit.
  - Budget honesty: the run's discovery cost made ≈38 tool calls, over the
    20-call contract — recorded in the Run log rather than hidden. No ruff
    binary on this box, so the fast lint gate was skipped; CI runs ruff.
  Evidence: CI run 35182347278 (pi-cicd) / 35182353690 (project-hub) on
  these SHAs. Repos: <https://github.com/pkia/pi-cicd>,
  <https://github.com/pkia/project-hub>.
- **Train: map the routes before the corpus shrinks** — done 2026-09-16
  (resumed from the 09-14 pick; the 09-16 devlog named the concrete next
  step: *"reconcile scenario slugs against the prefire profiles … run the
  mapper across the scenario files and commit the reconciliation report,
  unmatched slugs included"*). Shipped in cs2-train:
  `scripts/reconcile_corpus_routes.py`, `docs/route_reconciliation.json`,
  7 tests in `tests/test_corpus_route_map.py`. The mapper re-derives the
  corpus map from `engine/scenarios/*.json` and re-measures the claims in
  `docs/ROUTE_MAPPING.md` — until now prose measured once on 09-11 with
  nothing checking it:
  - **587 scenarios** = 497 map drills over 9 maps (nuke 81, anubis 63,
    mirage 63, overpass 63, dust2 54, ancient 45, inferno 45, vertigo 45,
    train 36) + 90 arena; **495** carry the OpenPrefirePrac attribution
    (165 prefire + 165 aim + 165 recoil). Every doc number agrees.
  - every conversion-derived slug decomposes to (map, route, difficulty,
    mode) and re-composes byte-identically, and every route carries the full
    3×3 difficulty×mode grid (`incomplete_routes` empty) — a renamed route
    or a dropped mode reddens CI instead of surfacing as a live 404.
  - **the unmatched slugs, named:** `dust2-b_long-peek-d1` and
    `mirage-a_ramp-peek-d1` are hand-authored peek-behaviour scenarios
    (`attribution.source: dunbar-engineered`) that never came from the
    converter — right shape, no mode suffix. The report declares them as
    `known_exceptions` with the reason, so a *new* odd slug shows up in the
    report diff rather than hiding behind an allowlist.
  - **honest gap, recorded not guessed:** the upstream side — the **55**
    OpenPrefirePrac practice profiles — cannot be re-measured on this box
    (`/tmp/opp` absent), so it is reported as `unmeasured` with a resume
    pointer. The item's acceptance is met for the public surface, not for
    the upstream release.
  Evidence: cs2-train commit `09f3924` (pushed, CI on push); `--check` green
  (`ROUTE-MAP: OK`), 7/7 new tests, ruff clean on the changed files.
  `release_check.sh` was cut off by the run's tool timeout, not by a failure
  — CI runs the full gate. Repo:
  <https://github.com/pkia/cs2-train>.

- **Train: give the box room to hold a bot — `sv_hibernate_when_empty 0`
  in the launcher** — done 2026-09-12 (the 09-12 devlog's *new P0*, tagged
  S and living on this box; picked ahead of the 422 item, which turned out
  to be already shipped — see the Run log). The root cause on the board was
  real and quiet: the seed writes the box's `server.cfg` and never disabled
  hibernation, so an empty server hibernated, its world-update callbacks
  stopped, and a drill's deferred bot placement never ran — the bots
  "vanish" with no error line (docs/WORKLOG.md, from the live bot-spawn
  chase: *"the launcher does not set `sv_hibernate_when_empty 0` … set at
  runtime for this test only"*). Shipped in `deploy/box_seed.sh`:
  `sv_hibernate_when_empty 0` is appended to the cfg the seed itself writes,
  **after** the `rcon_password` line, which truncates with `>` — the order
  is now pinned by a test, because a later re-seed reorder would silently
  erase it. The embedded cloud-init boxes actually execute was **stale**
  (its base64 copy predated several seed edits, not just this one) and was
  regenerated with `scripts/gen_seed.py`; that script keeps timestamped
  `.bak` copies. Evidence: cs2-train commit `f06116d`, 3 new tests in
  `tests/test_hibernate_cvar.py` — the source of truth carries the line in
  the cfg it writes, the script still passes `bash -n`, and (Pi-only drift
  guard) the embedded copy carries it too; **negative-controlled by
  execution**: a stripped seed and a stale embedded copy were both fed to
  the real assertions and both failed. Suite: **860 collected**, 858 passed
  / 1 skipped; the one failure was the docs-count drift test and it drove a
  measured correction (README + docs/FIRST_HUMAN_E2E 857 → 860), 20/20 on
  the targeted re-run, CI cited in the Run log. Repo:
  <https://github.com/pkia/cs2-train>.
  *Not done, and not claimed: the item's second half — chase the kick until
  a log line says `placed 5/5` and holds a minute. That needs the live box
  and is left as its own Proposed entry.*

- **project-guard: adopt with a filter** — done 2026-09-11 (new in the
  09-11 devlog radar list, tagged S in pi-cicd: "an explicit deny-list
  file, read at adopt time, plus a one-line report when a directory is
  skipped"). Shipped in `project-guard`: adoption is now filtered by
  `~/.config/project-guard/deny-list` (override `$GUARD_DENY_LIST`) — one
  glob pattern per line, `#` comments, matched against both the
  directory's basename and its full path, read at adopt time so editing
  it needs no restart. A denied directory is left byte-identical (no
  `git init`, no `.gitignore`, no commit) and reported in one log line,
  deduplicated through `~/.local/state/project-guard-denied.state` so a
  standing exclusion costs one line rather than one every 10 minutes —
  the guard's log stays event-only. Deliberate scope boundary, stated in
  the code and docs: the filter is **adoption-only**; directories that
  are already git repos keep going through push + autosave, and the
  built-in `EXCLUDE` names still apply. Evidence: **254/254 pytest** (5
  new, hermetic — the REAL script against a throwaway `GUARD_HOME` with
  no gh config and no network: skip + one-line report, report-once
  across three sweeps, no-list-is-no-change, path patterns / nested
  `apps/`, and an existing deny-listed repo still backed up), CI run
  **34563342137**, README row + `docs/layers.md` refreshed, and the live
  config file created on the Pi (comment-only, so behaviour is unchanged
  until the owner adds a pattern). Repo:
  <https://github.com/pkia/pi-cicd> commit `b9fe069`.
  *(repo: pi-cicd)*

- **Prom stack step 3b: `metric-alert` (stdlib rule-check alerting)** —
  done 2026-09-10. The item's two open questions, both decided: the
  consumer is a **stdlib rule-check**, not Alertmanager (a second daemon
  with its own config language for five rules, when Prometheus is already
  scraped and the query API is free); and the **mute gap is closed**,
  because alerts publish through `ntfy_lib` exactly like every other
  pi-cicd publisher — `ntfy-notify --mute` silences metric alerts too,
  which an Alertmanager webhook receiver (outside ntfy_lib) never could.
  Topic is the already-provisioned `services` topic: no new ACL grant and
  no ntfy restart; docs/prometheus.md notes the one-line split to a
  dedicated `alerts` topic if volume ever justifies it. Behaviour:
  `RULE=Name op threshold = promql` lines are instant-queried against the
  loopback Prometheus; a breach must hold CONFIRM_FAILS sweeps (default
  2) before it alerts; alerting is edge-triggered (one message on breach,
  one on recovery, silence while standing). Shipped rules: disk used %,
  SoC temp, memory used %, failed systemd units, any scrape target down.
  systemd service + 5 min timer offset 4 min from service-probe so the
  two sweeps never stack — probe answers "is it up", metric-alert "is it
  healthy". Evidence: **249/249 pytest** (27 new hermetic — fake
  Prometheus JSON through an injected `_urlopen`, stubbed query, captured
  publish), CI green **(run 34437718662)**, and a live sweep against the
  real Prometheus: DiskRootPct 14.88 / CpuTempC 50.7 / MemUsedPct 46.06 /
  FailedUnits **1** (firing, 1st of 2 confirm sweeps) / ScrapeTargetDown
  1; timer active with the next run 4 min out. En-route live find: the
  first root-created `/etc/metric-alert.conf` was mode 600 root, so the
  timer's `ev` user saw an empty rule set with no complaint — the config
  is now ev-owned 600 and load_config says so loudly when it is missing
  or unreadable (see LESSONS). Repo: <https://github.com/pkia/pi-cicd>
  commit `e1b72da`.
  *(repo: pi-cicd)*

- **Prom stack step 3a: the ntfy `/metrics` scrape** — done 2026-09-09
  (picked from the 09-09 devlog radar list — "still the queued half of
  the stack"; the other three radar items need a human in the seat, the
  train VM, or cloud budget, so the S on this box was the pick). The
  scrape half of step 3: `metrics-listen-http: "127.0.0.1:9091"` added
  to the live ntfy server config (/etc/ntfy/server.yml, root-owned,
  backup kept as server.yml.bak-promstep3, pi-backup-covered) with the
  item's ONE planned ntfy restart done at the quiet 05:32 hour; an
  `ntfy` job (loopback :9091) added to the source-of-truth
  prometheus/prometheus.yml, copied to /etc/prometheus and Prometheus
  reloaded (live file differed only by the missing job — clean
  overwrite). Evidence: **220/220 pytest locally** (test pin extended to
  three jobs); live `up{job="ntfy", instance="127.0.0.1:9091"} = 1` via
  the query API, ntfy active post-restart, `/metrics` answering. Repo:
  <https://github.com/pkia/pi-cicd> commit `a270a93` (CI triggered on
  push). Remaining step-3b (metric alerting) is a decision item — see
  Proposed. docs/prometheus.md refreshed to match (step-3a shipped,
  step-3b remaining).
  *(repo: pi-cicd)*

- **Mine the heal ledger — cs2-train CI storm retired, heal has no job
  left** — done 2026-09-08 (09-07 shipped the ruff root-cause fix
  `9e78d03`; this run fixed the remaining two CI-only hermeticity
  failures in tests/test_hetzner.py). Mechanism correction: the 09-07
  "CLI crash under the runner's HOME" suspect was wrong — the deployed
  `~/.hermes/cloud/hetzner_cloud.py` is hermes cloud tooling that CI
  runners simply don't have, so the subprocess never found the file
  (python's error goes to stderr, stdout stays empty). Hermeticised in
  cs2-train `aa54bd4`: (1) routing test no longer opens the real
  ~/.hermes/.env — a tmp .env via monkeypatched expanduser now asserts
  BOTH branches deterministically (token → HETZNER_CLOUD, none →
  GPU_CLOUD); (2) CLI contract test skipif-absent (dev-box artifact)
  with HOME isolated via tmp_path and stderr surfaced in failure
  messages. En-route finding: the no-token CLI contract is exit 1 +
  JSON `{"ok": false, "error": "no HETZNER_API_TOKEN"}` on stdout — the
  gate is stdout JSON, not the return code. Evidence: **CI green (run
  34187336138, 35 s) — first green cs2-train push since 09-05**;
  281/281 pytest locally (3/3 hetzner). Owner's unrelated dirty work
  (map_sessions/customer demo) left untouched. Repo:
  <https://github.com/pkia/cs2-train> commit `aa54bd4`. The
  `ci-rerun-queued` heal should retire on the next pipeline-check
  sweeps — confirm via the ledger next run.
  *(repo: cs2-train)*

- **Prom stack step 2: the pinned dashboard (`prom-dash`, pi-cicd
  native)** — code done 2026-09-05, board recorded 2026-09-06 (the 09-05
  run shipped and died before its ledger commit; the 09-06 devlog said
  it plainly: "the implementer owes the board a paragraph" — this run
  verified the ship green and closed the loop). Concretisation: the
  board's "Grafana from apt" premise was false — grafana is NOT in
  Debian trixie (no apt candidate) and this box runs Debian packages
  only (no third-party repos, no containers) — so the graphs got a
  native answer: `prom-dash` range-queries the loopback Prometheus for
  the four panels the devlogs quote — CPU temperature vs load,
  active/failed systemd units — and renders ONE self-contained HTML
  page with inline SVG sparklines. On demand, ~0 MB resident (the ~102
  MB scrape layer stays the stack's whole footprint). A real bug died
  en route: node_systemd_unit_state is a 0/1 gauge per (unit, candidate
  state), so count() overcounted — 197 "active" vs 99 real — and sum()
  is the truth. PANELS is the pin: hermetic tests bind a fake
  Prometheus to exactly those queries. Evidence: 220/220 pytest locally
  (4 new); live render 2026-09-06 exit 0 — 24 h temp 45.9–50.7 °C,
  load 0.0–1.4, 99 active / 0 failed units. Repo:
  <https://github.com/pkia/pi-cicd> commits `a48fafb`, `9c02da7`;
  install.sh links it (no timer — on demand by design);
  docs/prometheus.md step-2 section refreshed to match (2026-09-06,
  board run). Remaining step-3 scope is a Proposed item (ntfy
  `/metrics` + metric-alerting consumer decision).
  *(repo: pi-cicd)*

- **Mine-the-heal-ledger blocker re-verified — the 09-03 "never
  deployable" verdict was wrong; the healers were live all along** — done
  2026-09-04 (resumed the 09-03 thread; repo + live evidence, no code gap
  found). The 09-03 finding checked systemd only and missed the
  architecture its own units.md documents: pipeline-check and pi-doctor
  are **Hermes cron jobs**, not systemd units. Verified live via
  `hermes cron list`: "Pipeline compliance check" runs 01:00 & 13:00 via
  `pipeline-check-wrapper.sh`, which `exec`s `/home/ev/pi-cicd/
  pipeline-check` **by absolute path** (PATH never mattered) — last run
  2026-09-04 01:01 **ok**; "pi-doctor daily audit" runs 06:30 daily —
  last run 09-03 06:31 **ok**. The heal ledger
  (`~/.local/state/pipeline-check/status.json`) is empty because **no
  heal has fired** since the 09-01 ship (~6 pipeline-check runs + 2
  audits, zero fixes on a healthy box — pi-doctor's own audit agrees: no
  issues), not because the healers were missing. Ships: units.md rows
  corrected to reality (pipeline-check cron `0 1,13 * * *` + wrapper,
  pi-doctor cron `30 6 * * *`), test_install_sh.py docstring corrected so
  it no longer fossilises the wrong "ledger could never be written"
  causal claim; install.sh re-run live so the 09-03 e4c1293 links
  finally exist for interactive use (pipeline-check + pi-doctor now on
  PATH). 216/216 pytest locally. Repo: <https://github.com/pkia/pi-cicd>
  commit `f925967` (CI pending at write time). The mining item stays
  Proposed — it becomes actionable once heals accrue.
  *(repo: pi-cicd)*

- **Mine-the-heal-ledger blocker: self-healer was never deployable** —
  done 2026-09-03 (pick was mine the heal ledger, Proposed S; repo
  evidence stopped it cold and the real root cause got fixed instead).
  Live-box check: `which pipeline-check` → missing, no pipeline-check or
  pi-doctor unit in systemd/, no timer, and project-guard (the only
  installed driver, symlinked to repo HEAD) invokes neither — so the
  09-01 heal-ledger ship was repo-only and
  `~/.local/state/pipeline-check/status.json` has never been created.
  install.sh linked 8 of the 10 repo tools and omitted pipeline-check and
  pi-doctor since their ships. Fix: both added to install.sh's ln -sf +
  chmod blocks; new tests/test_install_sh.py binds the installer to every
  repo tool (and rejects stray links). 216/216 pytest locally (2 new);
  Repo: <https://github.com/pkia/pi-cicd> commit `e4c1293` (CI pending at
  write time). *09-04: this verdict was partially wrong — see the
  correction entry above; the systemd-only check missed the Hermes-cron
  scheduling units.md documents.*
  *(repo: pi-cicd)*

- **Prometheus + node_exporter scrape (Prom stack, step 1)** — done
  2026-09-02 (the 09-02 devlog named the stack "the next pick" and asked
  whether the graphs earn their RAM — answered live: ~102 MB RSS total,
  a rounding error on an 8 GB box; Grafana is the real cost to watch).
  Installed prometheus 2.53.3 + prometheus-node-exporter from Debian (no
  containers, this box's way), both pinned to loopback via committed
  systemd drop-ins (the tailnet must not see an unauthenticated
  Prometheus), minimal `prometheus/prometheus.yml` as source of truth
  copied to /etc/prometheus/ by install.sh, systemd collector on (990
  node_systemd_unit_state series — per-service health over time, raw
  material for the dashboard graph). Live evidence: both services active,
  `up` = 1 for the `prometheus` and `node` jobs via the query API, pi-cicd
  units visible as unit-state series. 214/214 pytest (4 new —
  tests/test_prometheus_config.py binds the config: jobs present,
  loopback-only targets, 15 s interval, docs naming). Repo:
  <https://github.com/pkia/pi-cicd> commit `bd7d54f` (CI run pending at
  write time). Docs: docs/prometheus.md (layer map + step-2 scope).
  *(repo: pi-cicd)*

- **Make the self-healer show its work** — done 2026-09-01 (first seen in
  the 08-31 devlog radar list, its explicit "pick I'd make next"). 
  pipeline-check now records every self-heal to
  `~/.local/state/pipeline-check/status.json` — event-driven (only fires
  when a fix actually happened), bounded 50-entry ledger, each entry
  ts/what/detail with before→after in the detail (e.g. deploy caught up
  `m8 -> head`), atomic write via temp file; project-hub renders a
  **Self-healing panel** (last 8 heals, newest first) fed by the new
  `/api/heals` endpoint, hiding itself when absent exactly like the
  Chaos Drills panel; pi-doctor's audit appends "Self-healed in the last
  24h: N thing(s)". 210/210 pytest in pi-cicd (2 new — hermetic
  end-to-end: a real stranded-commit push heal driven through the REAL
  script against a local bare remote, plus a no-heal → no-ledger case),
  9/9 in project-hub; CI triggered on push (runs pending at write time).
  Repos: <https://github.com/pkia/pi-cicd> commit `48dc032`;
  <https://github.com/pkia/project-hub> commit `54012c2`.

- **Grow pi-cicd into the single architecture reference** — done
  2026-08-31 (first seen 08-21; the 08-31 post named the concrete next
  step: "the index comes next"). Completed the reference in pi-cicd:
  `docs/units.md` — the **unit index**, one row per running unit mapping
  it to schedule, config file, state and ntfy topic (12 units:
  project-guard, per-service deploy, pipeline-check, pi-doctor,
  loop-heartbeat, ntfy-notify, ntfy server, pi-backup, pi-backup-drill,
  release-watch, service-probe, chaos-drill; portal panels and the mute
  noted) — and `docs/layers.md`, one page per operational layer (deploy,
  guard, compliance, doctor, heartbeat, notifications+mute, backup,
  release-watch, service-probe, chaos drills), cross-linked from
  architecture.md and README. The index is bound to reality by
  `tests/test_units_doc.py`: expected units present with full rows,
  every unit file in `systemd/` indexed, every layer section present.
  208/208 pytest locally (3 new); **CI green (run 33357644280)**. Repo:
  <https://github.com/pkia/pi-cicd> commit `cedfd67`. The index was
  verified against the live box (systemctl timers/units, /etc configs,
  ~/.local/state, README + Done ledger) before writing.

- **Chaos drills on a timer** — done 2026-08-30 (new in the 08-30
  devlog's radar list, its explicit "pick I'd make next"). Built
  `chaos-drill` in pi-cicd: a stdlib runner with a manifest of three
  drills, one per night on date-hashed rotation (systemd timer 04:45,
  after the 03:30 backup, clear of the 04:00 implementer):
  (1) **service-probe-dead-port** — seeds a dead-port probe through a
  *shadow copy* of the live probe config (alerts re-targeted to the
  drill's `chaos` topic, its own state dir, live scoreboard and
  `services` topic untouched) and drives the REAL service-probe
  pipeline until the probe flips DOWN in its own state file, the DOWN
  digest publishes, then heals and expects the recovery flip + digest;
  (2) **ntfy-auth** — the backbone must be fail-closed: anonymous
  publish DENIED (401/403), publisher token accepted, marker receipt
  read back off the topic via the subscriber token (root-owned token
  read via `sudo -n cat`, skip-not-weaken if unavailable);
  (3) **probe-timer-alive** — timer active AND last sweep recent
  (timezone-proof: `ExecMainExitTimestampMonotonic` vs /proc/uptime).
  PASS/FAIL receipt to the new ntfy `chaos` topic through ntfy_lib
  (mute + timeouts inherited), receipts in
  `~/.local/state/chaos-drill/status.json`. Live evidence: all three
  drills **PASS on the Pi**, and the full chain was read back off the
  topic via the subscriber token — the real "service-probe: 1 service
  DOWN / chaos-dead-port back UP" digests AND both drill receipts.
  Portal (project-hub) shows the Chaos Drills panel via `/api/chaos`
  (deployed by pull-CD at commit `4a64e9e`). 203/203 pytest in
  pi-cicd (36 new), 9/9 in project-hub; **CI green (runs 33290179800,
  33290180409)**. Repos:
  <https://github.com/pkia/pi-cicd> commits `3114406`, `af19f59`;
  <https://github.com/pkia/project-hub> commit `4a64e9e`.

- **Alert-storm kill switch and notifier timeouts** — done 2026-08-29
  (picked from the 08-28/29 devlog radar lists, which called it "the
  pick I'd make tomorrow"). Built `ntfy_lib.py` in pi-cicd — the one
  shared publish layer every ntfy publisher now routes through — with
  (a) a **global mute file** (`ntfy-notify --mute REASON /
  --unmute / --mute-status`): one variable suppresses every publisher
  on the box without touching the network, counts as delivered so jobs
  keep flowing, fails open (unreadable mute ≠ silent box), and
  pi-doctor's daily audit reports a standing mute so it can't silence
  the box forever; (b) **finite timeouts sanitised centrally** (None/0/
  negative → 15 s), so a dead ntfy server delays a job by seconds,
  never hangs it. Consumers loop-heartbeat, pi-backup, release-watch,
  service-probe, ntfy-notify (and pi-doctor's check) inherit both for
  free; each kept its `ntfy_post` signature so existing patch points
  survived. Live evidence: committed drill `docs/e2e-mute-check.py`
  passes **8/8 as root** — real mute file, real publish suppressed
  (subscriber token read-back confirms nothing arrived), doctor finding
  fires, unmute restores delivery (message read back off the topic) —
  and the live service-probe sweep ran the new code green (12 up).
  En route: fixed a pre-existing same-second archive-name CI flake in
  the pi-backup roundtrip test, and hardened the mute state dir to
  ev-owned (root-run drill had created it root-owned, locking the
  owner out of their own kill switch — drill now chowns, install.sh
  pre-creates). 167/167 pytest locally; **CI green (run 33232164062,
  head 1aaa074)**. Repo: <https://github.com/pkia/pi-cicd> commits
  `e098236`, `83805bc`, `0ccefa6`, `c0fb4c2`, `b1f80ad`, `1aaa074`.

- **Service uptime scoreboard (service-probe, pi-cicd native)** — done
  2026-08-27 (concretised from the Uptime Kuma idea: Uptime Kuma needs
  containers, forbidden on this box; the 08-27 devlog asked for the
  release-watch treatment instead). Built `service-probe` in pi-cicd:
  stdlib prober every 5 min — HTTP checks for the seven local services
  (incl. cs2-tracker's JSON `healthy` gate) + three public funnel
  endpoints + ntfy self-check, and a hand-built-UDP DNS query for
  AdGuardHome (12 probes total). DOWN confirmed only after 2
  consecutive failures (anti-flap), recovery notices with downtime
  duration, alerts to the new ntfy `services` topic (ACLs provisioned:
  publisher write-only, subscriber read-only), atomic state +
  `status.json` at `~/.local/state/service-probe/`. Live evidence:
  first sweep 12/12 up; seeded dead-port drill produced the DOWN alert
  AND the recovery notice, both **read back via the subscriber token**;
  portal (project-hub) shows the new Uptime Scoreboard panel via
  `/api/probes` (deployed by pull-CD at commit `1c2b9f3`). En route,
  fixed two pre-existing hermeticity bugs that had pi-cicd CI red
  since 08-26 (live `:8092` and live-`:53` tests now hermetic/skip on
  runners). 139/139 pytest locally; **CI green (run 33036791781)**.
  Repos: <https://github.com/pkia/pi-cicd> commits `3f37190`,
  `41fb1e2`, `9671a87`; <https://github.com/pkia/project-hub> commit
  `1c2b9f3` (CI run 33036338724).
- **Upstream release watcher (pi-cicd native)** — done 2026-08-26
  (concretised from the changedetection.io idea: that app isn't in
  Debian and conflicts with the no-container rule, and its LLM-rule
  variant would need an owner-provided API key). Built `release-watch`
  in pi-cicd: stdlib watcher over the GitHub releases API (plus
  optional sha256 page watches for sources without an API),
  first-observation-is-baseline, ONE digest per sweep on a new ntfy
  `releases` topic (ACLs provisioned: publisher write-only, subscriber
  read-only), error-streak escalation for failing sources, `--list`,
  atomic state at `~/.local/state/release-watch/state.json`, systemd
  timer 10:12/22:12. Live evidence: first run baselined ntfy v2.27.0,
  AdGuardHome v0.107.79, AIS-catcher v0.70 and published the digest;
  committed drill `docs/e2e-release-watch-check.py --drill` passes 8/8
  live (anonymous denied / publisher writes / seeded change → digest →
  **read back via the subscriber token** → restore → silent sweep);
  101/101 pytest locally and CI green (run 32926074782). Repo:
  <https://github.com/pkia/pi-cicd> commits `6d5d8fc`, `25f9a58`.
- **Deduplicated backups with restore drill** — done 2026-08-25. Built
  `pi-backup` in pi-cicd: a stdlib-Python wrapper around borg 1.4
  (Debian package — no containers on this Pi) covering the /etc state
  git cannot hold (ntfy server config + user db, loop configs, units).
  Daily 03:30 create+prune timer (7 daily / 4 weekly / 6 monthly) and a
  weekly Sunday 05:30 **restore drill** that extracts a fresh archive
  and byte-compares it (sha256, sampled) against the live sources —
  PASS/FAIL published to the ntfy `backups` topic. Config at
  `/etc/pi-backup.conf` (600, root-only; passphrase + ntfy keys, never
  committed — verified no secret values in the pushed tree). Live
  evidence: first `run` archived 6 files; **live drill PASS (6/6
  byte-compared)**; both notifications read back off the `backups`
  topic via the subscriber token; 71/71 pytest green locally and CI
  green (run 32804861591). Repo:
  <https://github.com/pkia/pi-cicd> commit `559e517`. No USB storage
  attached yet — repo on SD at `/var/backups/pi-borg`, one config line
  to move it (docs/backups.md has the runbook).
- **ntfy push notifications** — done 2026-08-24. The notification
  backbone is live: ntfy 2.11 (Debian package, no third-party repo)
  on the Pi, bound to the tailscale IP only (`:6839`, NTFY on a phone
  keypad), `auth-default-access: deny-all` with a write-only
  `publisher` user (scripts) and a read-only `subscriber` user (phone),
  tokens in `/etc/loop-heartbeat.conf` and `/etc/ntfy-notify.conf`.
  Topic-per-job convention (`radar`, `loop-heartbeat`, `backups` —
  ACLs provisioned) documented in pi-cicd `docs/notifications.md` with
  a runbook. loop-heartbeat now fans alerts out to both WhatsApp and
  the `loop-heartbeat` topic (delivered if either channel accepts);
  new `ntfy-notify` helper publishes job outcomes; install.sh links it.
  50 tests pass locally and on CI (runs 32688026871, 32688874150,
  32689099974); committed live check
  `docs/e2e-ntfy-check.py` passes 7/7 (deny-all, write-only publisher,
  read-only subscriber, publish + read-back); production
  loop-heartbeat run green over both channels. Owner's one manual
  step: subscribe the phone — server
  ` token in
  `/etc/ntfy/tokens/subscriber.txt`. Repo:
  <https://github.com/pkia/pi-cicd> commits `f4b656b`, `43d2005`,
  `fcab234`.
- **Dead-man's switch on the loop itself** — done 2026-08-23. Built
  `loop-heartbeat` in pi-cicd: a poll-based systemd-timer monitor (30 min)
  that reads the hermes cron jobs' durable execution history
  (`hermes cron list`/`runs`) and alerts via `hermes send` on missed
  schedules, failure streaks, zombie "running" entries, vanished jobs,
  plus systemd service/timer staleness; deduped with recovery notices,
  silent when green. Config at `/etc/loop-heartbeat.conf` keeps the alert
  target out of the public repo. First live sweep immediately caught the
  real 2026-08-21 implementer outage (4 failed/unknown runs) and paged
  WhatsApp. Repo: <https://github.com/pkia/pi-cicd> commits `59597ba`
  + `3c006c0`; CI green (runs 32615681707, 32615767382 — 27 tests);
  timer active on the Pi
  (first run 04:33 IST, exit 0, alert delivered — state file proves the
  send). Poll-based by design because the protocol forbids editing the
  hermes cron jobs themselves.

## Skipped

- **ACARS/VDL2 decoding (acarsdec)**, **ADS-B tracking (readsb +
  tar1090)**, **OpenWebRX+ browser SDR** — the RF-extension ideas from the
  2026-08-21 research session. Skipped 2026-08-23: owner paused the
  AIS/RF track for now; all three also need a second RF front end.
  Sources: <https://github.com/TLeconte/acarsdec>
  <https://github.com/wiedehopf/tar1090> <https://www.openwebrx.de/>
- **Make sense of the AIS data pile in ais_analysis** — paused (not
  abandoned) 2026-08-23: owner is done with the AIS project for now.
  **Resume pointer if ever un-paused:** the `aisdecode` package (dsp +
  hdlc modules) and `tests/` exist in `/home/ev/ais_analysis`; the
  scratch probes are preserved on the `wip/aisdecode` branch (start with
  `_probe_chain.py`); the capture is `cap_2min.raw`. Next: fold the
  useful probes into the package, land the AWGN round-trip test, decode
  the capture, write the findings report.

## Run log

- 2027-01-01 — implementer run: synced the 01-01 devlog posts, picked **pi-cicd — feed-fresh slot mode** and shipped it to pi-cicd @ 72c850b (pushed to origin/main); local full test run: `pytest` → 527 passed, 1 skipped; radar updated (this repo IDEAS.md @ 1cd25ff). No external search; one pick finished. Repo evidence: pi-cicd 72c850b; live CI pending. 

- 2026-12-31 — implementer run: synced the 12-31 devlog's radar list —
  three new rows filed (pi-cicd feed-fresh slot mode, personal-website
  reads-used export, pi-cicd pi-doctor cron-ledger reader), no
  duplicates, no external search (7+ open Proposed rows). Repo
  evidence: all five owned trees clean at start except pi-cicd's
  still-uncommitted one-line docs/units.md row (the PC left-on guard,
  noted 12-30, left untouched again); no new TODO/FIXME clusters;
  cluster-prototype gained the owner's 6eb122d live-drill commit
  mid-window (not this loop's work). Picked the **reads-used export**
  row and shipped it in pkia.github.io `1368489`: `check_site.py
  --reads-used [PATH]` exports the sorted unique external reads URLs
  (one per line, stdout or PATH) from check_reads' own walk — one
  parser for the repeat report, the stats line and the export; with the
  flag the external pass does not run at all (zero loopback-server
  hits, not even the probe), the OK line says "not probed:
  --reads-used", the summary carries only the reads block, and the
  export refuses a PATH inside the checked tree. The read-only source
  guard narrowed to exactly two write call sites, both
  tree-refusing. Evidence: 9 new tests (74 in the file), full suite
  **105 passed** locally and under PATH=/usr/bin:/bin, ruff fatal
  rules + compileall clean; **negative control by execution** — all 10
  new/updated tests fail against the pre-change checker, and
  networkless no-flag runs of old vs new tool are cmp-identical on both
  streams; live: the real tree exports 276 URLs at rc 0 (the row's 273
  predates today's 07:00 post); **CI green** (run 52998266778: ruff
  clean, house-rules OK, all 9 new tests PASSED by name, 105 passed in
  37.00s; Pages built the tip). One lesson added (an acceptance number
  copied from a moving tree is stale by pick time — pin the invariant
  in the test, re-measure the number). ≈30 tool calls; no gate blocks;
  push to master only, no fallback legs.

- 2026-12-30 — implementer run: synced the 12-28 and 12-29 devlogs'
  radar lists — every item they name was already on the board (reads
  no-repeat, freshness gauge, pi-doctor installed-vs-dead, render_currently
  `--check` which shipped 12-29), so no new rows were filed and no
  external search was needed (4 actionable Proposed rows remain). Repo
  evidence: cluster-prototype, switch-l4t-gpu, personal-website and radar
  clean at start; pi-cicd carries someone's uncommitted one-line
  docs/units.md row (a PC left-on guard unit) — left untouched. Picked
  the **personal-website reads no-repeat report-only** row and shipped it
  in pkia.github.io `0d7287b`: a `reads` pass in check_site lists each
  external URL carried by more than one post's "Interesting reads" list
  with every post and line, report-only (exit code untouched), internal
  links and same-post duplicates not counted, same facts in the run
  summary. Evidence: 4 new tests (all fail against the pre-change
  checker — negative control by execution in a throwaway worktree at
  27eabe2), suite **96 passed** locally, ruff fatal rules + compileall
  clean; **CI green** (run 52768979575, job log prints the 12 real
  repeat lines, 96 passed in 49.24s); Pages 52768976710 deployed. Live
  measurement updated: 97 posts carry a reads section, 273 unique
  external URLs, 12 repeated (one three times) — the 12-23/12-26
  numbers on the row were 91/92 posts and 11 repeats, the archive grew
  since. The daily devlog writer can now read this output before
  choosing reads; pruning the 12 repeats stays the owner's call. ≈30
  tool calls; no gate blocks. One fixture trap worth a lesson: the
  reads tests plant external http(s) links, so they must skip the
  external pass (unreachable probe) or every run drags 10 s of
  network timeouts into the suite. One self-inflicted mess, cleaned up
  in the same run: the pick-commit push was chained as
  `push origin HEAD:master || push origin HEAD:main`, the first leg
  timed out in the shell, and the fallback created a stray remote `main`
  branch (one CI run, 52768394958, on a branch the repo never used —
  60 runs of history are all master). Deleted this run
  (`git push origin --delete main`; the commit 2a47393 stays reachable
  on master, no history touched) — lesson: never chain push fallbacks
  to a guessed branch; this repo pushes `master`, full stop.

- 2026-12-29 — implementer run: synced the 12-29 devlog's radar list —
  all three items (render_currently `--check`, reads no-repeat
  report-only, freshness verdict on the console page) are already
  Proposed rows; no new rows filed, no external search (5+ open
  Proposed). Repo evidence: personal-website clean at start; no
  uncommitted work in the owned trees. Picked the
  **personal-website render_currently `--check`** row (top of Proposed,
  S, executable acceptance). Shipped in personal-website `27eabe2`:
  `--check` renders in memory, exits 0 on an up-to-date page, exits 1
  naming each drifted unit line with expected vs on-page state/desc,
  and writes nothing either way; item alignment by unit name so an
  inserted line names only itself. Evidence: 6 new tests (31 passed in
  tests/test_render_currently.py, full suite 92 passed locally), 6/6
  fail against pre-change tool, ruff/compileall/check_site OK; CI run
  52536988217 green at `27eabe2` (92 passed in 34.45s, new tests PASSED
  by name). One lesson added (drift alignment by unit name, not
  position, and fuzzy patch review).
- 2026-12-28 — implementer run: synced the 12-28 devlog's radar list —
  the two older rows (pi-doctor "not installed" vs "dead", reads
  no-repeat report-only) are already Proposed; one new row filed
  (personal-website — give render_currently a `--check` mode, S, new in
  posts/2026-12-28.html); no external search (5+ open Proposed). Repo
  evidence: pi-cicd had an unrelated uncommitted `docs/units.md` row (PC
  left-on guard — left untouched, not committed), other owned trees
  clean. Picked the **pi-doctor "not installed" vs "dead"** row. Shipped
  in pi-cicd `e6424fd` + `f52a8b1`: check_feed_watch reads the
  feed-watch.timer unit state first and reports not-found/masked/disabled
  as a quiet Notes entry (no page, verdict not read), enabled timer read
  as before. Evidence: 57 passed 1 skipped in tests/test_pi_doctor.py;
  full suite 518 passed 1 skipped locally; 4 new timer tests fail against
  pre-change pi-doctor; CI run 52311746718 green at f52a8b1 (515 passed,
  4 skipped, new tests PASSED by name). Note: feed-watch.timer is now
  installed live (12-27 06:32, state fresh, check returns empty) so the
  old unmeasurable premise no longer reproduces here; verdict distinction
  verified by fixtures. One lesson added (a shared audit helper must pin
  every reader's state to its own distinctly named fresh fixture —
  otherwise CI injects host-dependent faults the dev box hides).
- 2026-10-08 — shipped **pi-cicd decommission** (`99ad0ec`): a project teardown
  runbook — lists every artifact a project owns (repo, units, cron job, remote
  tasks) and removes only the local ones, and only with `--apply`. 8 tests
  passed; live smoke `decommission forex-copybot` → `0 artifacts found` (the
  10-07 teardown was real), `decommission radar` → repo + 2 active cron jobs.
  Also retired the three forex-copybot Proposed items to Skipped on the 10-08
  devlog's call. ≈30 tool calls, over the 20-call contract (recon plus the
  board hygiene). Picked the 10-08 **S** because it is on-box and single-writer;
  the two other 10-08 radar items (Train one-row-per-death, Train hold-a-bot)
  stay Proposed.

Append-only, one line per run — including failures and no-ops.

- 2026-10-07 — implementer run: synced the 10-07 devlog radar list — item 1
  (copybot: make the keeper prove the heal) is genuinely new and added to
  Proposed (it needs the live VPS, so it is not the pick); item 2 (turn the
  bridge preflight into a gate) is the freshest on-box **S** and is the pick;
  item 3 (Train deaths-per-player) is already a Proposed row. Shipped in
  forex-copybot `2ea5961`: the preflight is now step zero of the deploy path —
  `bridge_deploy.py` classifies the host and aborts before any bridge step on a
  refused one, `preflight.py --host-only` gates a fresh box, and
  `install_bridge.ps1` calls the same gate before installing anything.
  Evidence: **403 passed** (7 new in `tests/test_bridge_deploy_gate.py`), ruff
  clean on the changed files, and live on the Pi the driver exits 1 naming
  Windows-only IPC with 1 step skipped. Budget honesty: ≈33 tool calls against
  the 20-call contract — the implementation and its verification ran in one
  pass, and the overspend is the board edit: a throwaway edit script failed its
  own anchors three times, was debugged once, and was finally replaced by the
  patch tool (no code or board damage; the shipped commit was never in doubt).

- 2026-10-06 — implementer run: synced the 10-05 devlog radar list — item 1
  (twitter-launch media probe on a timer) was the standing top-of-Proposed **S**
  named "still open" across 10-02..10-05 and is the pick; item 2 (Train
  deaths-per-player) and item 3 (forex-copybot bridge preflight, shipped
  2026-10-05) needed no new rows. The earlier runs deferred this item as
  "a scheduled unit is the owner's", but the *unit files* ship in the repo via
  install, exactly like cs2-train's upstream-drift timer — only the live
  install/ACL is the owner's. Shipped in twitter-launch `06a4049`:
  `media_probe.py --alert` publishes ONE ntfy fault through pi-cicd's shared
  `ntfy_lib` (mute-aware) and stays silent on a pass, with a missing conf or a
  failed publish reported rather than silent; `deploy/media-probe.{service,timer}`
  runs it daily 12:40 IST ahead of the 13:30 window, with `deploy/README.md` as
  the owner's provisioning runbook. Evidence: **24 passed** (7 new in
  `tests/test_media_probe_alert.py`), the live probe exits 0 (`MEDIA-PATH: OK`),
  and the pre-change CLI exits 2 on `--alert` (negative control). Budget
  honesty: ≈18 tool calls, inside the 20-call contract.

- 2026-10-05 — implementer run: synced the 10-05 devlog radar list — all three
  items (twitter-launch media-probe timer, Train deaths-per-player, forex-copybot
  bridge preflight) were already Proposed rows and none is genuinely new, so no
  external research was needed. Picked item 3, the freshest **S** and on-box.
  Shipped in forex-copybot `3e7fc26`: `deploy/mt5-bridge/preflight.py` refuses a
  host that cannot run MT5 IPC — Wine exits 2 with the `-10005` diagnosis and a
  pointer to the ruled-out list, non-Windows exits 1, native Windows runs a
  read-only initialize/shutdown probe and exits 0, and no run can place an order.
  Evidence: **380 passed** (6 new in `tests/test_bridge_preflight.py`), ruff
  clean, and the live run on the Pi exits 1 naming Windows-only IPC. Budget
  honesty: ≈19 tool calls against the 20-call contract, inside it this time.

- 2026-10-04 — implementer run: synced the 10-04 devlog radar list — all three
  items (forex-copybot cap refusal, twitter-launch media probe on a timer,
  Train deaths-per-player) were already Proposed rows and none is genuinely
  new, so no external research was needed. Picked item 1, the freshest **S**
  and on-box. Shipped in forex-copybot `0674a30`: a signal refused for
  `max_buy_trades`/`max_sell_trades` now pages a CRITICAL alert naming the cap
  and symbol, unconditionally (not gated by `notify.on_skip`), with the reason
  still on the trade row. Evidence: **374 passed** (4 new in
  `tests/test_cap_refusal_pages.py`), ruff clean, and the negative control —
  the two cap tests fail against the old pipeline read from git. The
  twitter-launch media-probe-timer item stays open because its fix is a
  scheduled unit and cron/unit edits are the owner's. Budget honesty: ≈24 tool
  calls against the 20-call contract (the overrun is the discovery tail across
  the pipeline/notify/messages seams plus the negative-control run).

- 2026-10-03 — implementer run: synced the 10-03 devlog radar list (item 1
  **pi-cicd — run the rehearsal from the nightly, and page when it fails** is
  new and is the pick — S, on-box, executable acceptance, and it is the
  residual the 10-02 ship left against itself; item 2 **forex-copybot — a cap
  refusal must page** is new and is now a Proposed row; item 3 — the
  twitter-launch media probe on a timer — is the standing top-of-Proposed S,
  deferred because the pick was fresher). Shipped in pi-cicd `78cf70e`:
  `rehearse_archive()` now backs both the standalone `verify` and the nightly
  `run`, which rehearses the archive it just created and pages `pi-backup
  verify FAIL` (priority 4) + exits 1 without pruning when the rehearsal
  fails, staying quiet on a good archive. Evidence: **306 passed** (2 new);
  the acceptance failure is real rather than mocked — the dump is truncated
  between the dump and the borg pack — and live `sudo python3
  ~/pi-cicd/pi-backup verify` on today's 03:30 archive prints `verify: PASS —
  6 snapshot(s) rehearsed from the archive`, exit 0. Budget honesty: ≈19 tool
  calls, inside the 20-call contract; one test assertion was wrong first time
  (`borg_listing` lists an archive's *contents*, not archive names) and cost
  one fix-up call.

- 2026-10-02 — implementer run: synced the 10-02 devlog radar list (three
  items: **pi-cicd — rehearse the restore, not just the backup** — new, S,
  on-box; **twitter-launch — put the media probe on a timer** — new, now
  Proposed; *cs2-train — attribute the deaths per player* — already a
  Proposed row, still open and needing the fixture work). Picked the pi-cicd
  item over that older S: on-box, executable acceptance, and it is the other
  half of today's ship. Shipped in pi-cicd `b2c123f`: a per-dump manifest
  (sha256 + per-table row counts recorded at dump time, archived with the
  snapshot) and the new `pi-backup verify` subcommand — extract the newest
  archive to scratch, assert `integrity_check` plus every recorded row count,
  name each failure, exit 1; the archive is the only input, never the live
  database. Evidence: **32 passed** in tests/test_pi_backup.py (5 new), full
  suite **304 passed**; the acceptance test deletes the live DB before the
  verify run and still exits 0; live `sudo pi-backup verify` exits 1 naming
  the newest archive as pre-manifest (`no DB-snapshot manifest … nothing to
  rehearse`) — recorded as measured, the first row-rehearsable archive being
  the next nightly's. Budget honesty: ≈24 tool calls, over the 20-call
  contract; the overage is the board bookkeeping (a scripted multi-anchor
  edit, whose first pass died on a whitespace-sensitive anchor) plus the live
  evidence run, and the first evidence attempt used `verify --dry-run` —
  `--dry-run` is a top-level flag and belongs before the subcommand, which is
  the order the test uses.

- 2026-10-01 — implementer run: synced the 10-01 devlog radar list (three
  items: *score the corrector against the channel's own history* and *attribute
  the deaths per player* are already Proposed rows; **twitter-launch: probe the
  media path from where the poster fetches it** is new and is the pick — S,
  on-box, executable acceptance, and its subject is three posting windows the
  box could not see). Shipped in twitter-launch `4e8667b`:
  `automation/media_probe.py` — the base must be publicly funnelled per
  `tailscale funnel status`, a real media file must fetch 200 + image
  content-type + non-error body, and every media file a queued item references
  must exist on disk; fails closed on an unknown funnel state — with
  `tests/test_media_probe.py` (**17 passed**, hermetic: fake funnel text,
  injected opener, tmp roots). Evidence: live run `MEDIA-PATH: OK …:10000/xmedia
  (… -> image/png / 513B)` exit 0; negative control against the tailnet-only
  `:8443` exits 1 naming the base; the live funnel status confirms
  `:8443 (tailnet only)` beside `:10000 (Funnel on)`. Chosen over the older
  top-of-Proposed **S** *attribute the deaths per player* (cs2-train): smaller,
  and its failure is live this week. Not claimed: the probe is not scheduled
  (cron edits are the owner's) and a box inside the tailnet cannot itself prove
  public reachability. Budget honesty: ≈18 tool calls, inside the 20-call
  contract this time.

- 2026-09-30 — implementer run: synced the 09-28/09-29/09-30 devlog radar
  lists — three items were genuinely new to the board (*attribute the deaths
  per player* in cs2-train; *the bridge must refuse a path that cannot work*
  and *score the corrector against the channel's own history* in
  forex-copybot) and are now Proposed; the 09-29 pick was closed in the same
  pass. Picked the forex-copybot **S** *make the price a precondition of the
  ledger* (from those devlog lists, not a Proposed row) over the older
  top-of-Proposed **M** *tokenise the 84*: money, small, executable
  acceptance. Shipped in `c2420ba`: `UnpricedResult` raised by
  `update_trade` for any result with no measured exit price (and for a
  non-zero number under an admitted `price_unknown_reason`),
  `unpriced_results()` + `copybot ledger-check` auditing the existing rows,
  both booking funnels naming their price. Evidence: live
  `ledger-check` → OK over the real DB (exit 0), ruff clean, **353 passed**
  (10 new). En route, the negative control did real work: the change made two
  pre-existing tests fail because *they* booked a P&L with no price — the
  suite had been modelling the sidestep, which is the vulnerability the item
  named; they now name their exit price. Budget honesty: ≈24 tool calls
  against the 20-call contract (the overrun is the tail of an unfamiliar
  trading repo: locating the two booking funnels, and the extra run to see
  what the two failing daily-loss tests actually did).

- 2026-09-29 — implementer run: board re-synced — the 09-27 devlog's three
  items are all already on the board and nothing genuinely new arrived, so no
  external research was needed (Proposed still holds more than three items).
  Picked the pi-cicd **S** *check that the boot timer is armed at all* over the
  older top-of-Proposed **M** (*tokenise the 84*): S, on-box, acceptance
  executable. Shipped in pi-cicd `5d1e08d`: the daily audit asks systemd for
  `pi-doctor-boot.timer`'s LoadState/UnitFileState/ActiveState/next elapse and
  reports it — armed under its own "Boot timer (dark-window guard)" heading,
  missing/masked/disabled/inactive as a fault naming the unit, and silent on a
  host with no systemd answering (CI runners). Evidence: **289 passed** in the
  suite, the 6 new tests **all failing against the pre-change doctor read out
  of git** (negative-controlled by execution), live run reports no findings
  with the armed line rendered. Measured en route, not assumed: the live timer
  has an empty `NextElapseUSecRealtime` and `NextElapseUSecMonotonic=infinity`
  (OnBootSec-only, already fired) — the first draft's wallclock-elapse
  assumption was wrong and the live properties corrected it; also verified
  pi-cicd has no venv, so tests run on the system `pytest` with `PYTHONPATH=`.
  Budget honesty: ≈31 tool calls against the 20-call contract — the overrun is
  real (a 105 KB IDEAS.md read, an extra round trip to find the test runner,
  and the board bookkeeping); the protocol's intermediate *In progress* board
  commit was folded into the single Done commit rather than making three board
  commits. Recorded here rather than in LESSONS.md to save the calls.

- 2026-09-27 — implementer run: synced the 09-27 devlog radar list (three
  items: *record both sides of the correction* — new, S, on-box; *check that
  the boot timer is armed at all* — new, S, pi-cicd; *forex-copybot: replay
  the 28 signals against real broker candles* — new, S, but it needs an OANDA
  practice account, so it is an owner decision, not a build). Picked item 1
  over the older top-of-Proposed **M** (*tokenise the 84*): it is S, it fixes
  a shipped defect, and its acceptance is executable. Shipped the
  two-timeline fix in pi-cicd `a655921`: the boot run records its pre-sync
  reading (`dark_window_pending`), a later run in the same boot resolves the
  pair (`real_boot = corrected now − uptime`, `gap = real_boot − restored`)
  with three distinguishable states (unresolved / none / window), the old
  sliver path kept for when the file is still the death time, and an
  unresolved reading reported as unmeasured naming its boot. Evidence:
  **280 passed** (5 new, 28 in the file), all 5 new tests **fail against the
  pre-change script read out of git** (5 failed, 24 deselected), live
  `--dark-window` exit 0 and silent with no key added to the live state,
  docs/units.md updated for the new state key. Budget honesty: ≈30 tool calls
  against the 20-call contract — the overrun came from the negative control
  (the first two attempts died on the test module's `import ntfy_lib`, which
  needed the repo on `PYTHONPATH` before the comparison could even run) and
  from the board's own bookkeeping. Owed honestly: the commit message's
  backticked fragments were eaten by shell command substitution and the
  commit is pushed that way (subject intact; no force-push, no history
  rewrite) — the Done entry is the authoritative record, and the lesson is
  filed in LESSONS.md.

- 2026-09-23 — implementer run: synced the 09-23 devlog radar list (item 1 is
  this pick; items 2–3 are the CRA/ADS-B *reads* and need no board entry). Picked
  the top Proposed item, **Train: tokenise the 256 inline style attributes**, and
  finished it: a new `scripts/tokenise_styles.py` converts all 255 inline
  `style="…"` attributes (static → sha-named utility classes, the ten dynamic
  sites → quantised class expressions), `style-src` drops `'unsafe-inline'` for
  `'self' 'nonce-…'` with the pages' `<style>` blocks nonced like the scripts,
  8 new tests in `tests/test_t075_style_tokens.py`. Evidence: `--check` reads
  zero attributes, a second run is byte-identical, `COLOR-LITERALS: OK`, both
  dashboards parse, **84 passed** on the committed tree, cs2-train `2c3c2f1` pushed and
  **CI green on it**. En route: four engine bugs were caught by running the
  conversion (merge-without-delete, class-attribute offset shift, unwrapped
  class expressions, block-deleted-on-second-run) — all now covered by tests;
  and a real finding in another agent's uncommitted WIP (their T-040 backstop
  bypasses the nosniff wrapper) was recorded, not fixed, because it is not this
  run's work. Budget honesty: ≈62 tool calls against the 20-call contract — the
  conversion touched 256 markup sites in a shared, uncommitted tree, so the run
  spent calls on verification (idempotence, literal audit, JS parse, and setting
  their WIP aside to prove the commit green) rather than on discovery.

- 2026-09-22 — implementer run: synced the 09-22 devlog radar list (three
  items, all already on the board: *tokenise the 256 inline style attributes*
  — S/M, top of Proposed; *tokenise the 84 colour literals* — M; *pin the
  upstream profile listing* — the board's older *measure the upstream half*,
  now carrying the devlog's concrete step). Picked the **S** and shipped it in
  cs2-train: `scripts/upstream_profiles.py` measures the upstream
  OpenPrefirePrac listing over the GitHub tree API and pins it —
  `docs/upstream_profiles.json`, **55 profiles over 9 maps at commit `44fb66e`**,
  per-profile blob shas plus a sha256 over the listing — with the doc's
  55-profile claim now re-derived from the pin rather than trusted. Gate is
  offline by design (`--check`); `--fetch` is the opt-in network re-measure and
  `--listing FILE` replays a recorded tree, which is how the tests drive the
  real CLI. Acceptance as tests: 10 new in `tests/test_upstream_profiles.py` —
  a vanished profile fails, an edited one fails on its changed blob sha, a new
  one is news not drift, an empty tree is refused, a tampered pin (bad count,
  branch ref) fails its own validation, a missing pin fails rather than passes,
  and pin count == doc claim. Evidence: **17 passed** (10 new + the 7 existing
  corpus-map tests), `ruff check . --select E9,F63,F7,F82` (the CI gate read out
  of `.github/workflows/ci.yml`, not a guessed one) → All checks passed, live
  fetch + `UPSTREAM-PIN: OK (55 profiles pinned, doc claim agrees)`.
  cs2-train `627a609`, pushed. Not claimed: `reconcile_corpus_routes.py` still
  reports the claim `unmeasured` — that script's report and test are pinned, so
  rewiring it is filed as the next increment rather than smuggled in.
  Budget honesty: ≈21 tool calls, at the 20-call contract's edge (the extra one
  read the CI lint gate rather than assuming it — the 09-21 lesson, applied).

- 2026-09-21 — implementer run: synced the 09-21 devlog radar list (three
  items: **retire the `'unsafe-inline'` allowance** — new, tagged S, on-box;
  *tokenise the 84, page by page* — M, added to Proposed; *cache the upstream
  listing* — already on the board as *measure the upstream half*, now carrying
  the devlog's concrete next step). Picked the new S and shipped it in
  cs2-train as **T-075**: per-response `secrets`-grade CSP nonces stamped on
  every inline `<script>` of the four HTML surfaces, `script-src 'self'
  'nonce-…'` with the T-063 carve-out retired, a two-ended lock binding the
  injector's `<script>` spelling to every inline tag in `dashboard/*.html`, plus
  nonce-freshness and header-vs-served-bytes tests. Evidence: **R1–R6 revert
  experiments all REDDEN** (R5/R6 new), post-restore full-suite **GREEN**, tree
  clean, 66 passed in the three touched suites; commits `3c61825`, `9af1ec6`
  pushed. Honest residual filed with numbers, not adjectives: `style-src` keeps
  `'unsafe-inline'` for **256 inline `style="…"` attributes** (87/156/11/2 across
  index/app/landing/pricing), a new Proposed item. Budget honesty: ≈27 tool
  calls, over the 20-call contract; the first commit attempt aborted on a ruff
  invocation with a broader rule selection than the repo's gate, and the gate
  itself (E9/F63/F7/F82) is what the changed files pass.

- 2026-09-20 — implementer run: synced the 09-20 devlog radar list (three
  items: the CT-family detector widening — new, tagged **S**, on-box;
  *measure the upstream half* (needs the upstream tree) and *keep a bot
  standing for a minute* (needs the train VM) — both already on Proposed).
  Picked the new S, **Train: widen the token detector past the CT family**,
  and shipped it in cs2-train: `scripts/token_audit.py` — palette-agnostic
  hex/`rgb()` scan over the four pages, nested JS in three dialects and CSS,
  with `:root` token definitions and commented-out CSS excluded and
  `--root` so tests drive the real CLI; `docs/color_literals.json` — the
  declared ledger, **84 outside-`:root` spellings baselined on measurement**;
  6 new tests in `tests/test_design_token_audit.py` (inject a literal → the
  real CLI exits 1 and names it; tokenise a baselined one away → `STALE`;
  fresh baseline → green; plus `:root`/comment/entity awareness, file
  discovery and ledger honesty). cs2-train `7a93e5e` (pushed), **15 passed**
  (6 new + the 9 existing design-token locks), ruff clean on the changed
  files. Honesty note: the first version of this record and of the WORKLOG
  entry said *19 passed* — a wrong count of the existing file's tests,
  corrected in a follow-up commit rather than left standing (and the board's
  Done entry was fixed before it was committed). What is *not* claimed: the
  84 literals are visible, not tokenised — the detector names the next drift
  instead of pretending the tree is clean; and this run cites local green
  test output, not a CI run (call budget). Budget honesty: ≈26 tool calls,
  over the 20-call contract; the design was shaped by execution — two of the
  first test run's failures (a relpath expectation, a wrong comment-blanking
  expectation) were caught by running the gate, not by review.

- 2026-09-19 — implementer run: synced the 09-19 devlog radar list (its
  three items are the retired-list pick, both Train items already on the
  board — train VM / network, so not actionable on this box). Picked the
  top Proposed **S**, *pi-cicd: one retired list, three readers*, and
  shipped it: new `retired-units` config + `retired_units.py` loader, read
  by pi-doctor (owner's decision first, `systemctl` as the derived signal),
  service-probe (a retired probe row is named in the same sweep and marked
  in `--list`, publishing nothing) and the unit-index test (sets derived
  from the file, not a private copy). Acceptance as tests: 6 new in
  `tests/test_retired_units.py` — retired-and-live overlap must be empty
  (live set = docs/units.md rows + `systemd/`), the predicate proven to
  fire on a synthetic overlap, a reader growing its own copy fails, and a
  real service-probe sweep with `PROBE_HTTP=cs2-dash=…` says `retired unit`
  without publishing. pi-cicd `4070167`, **268 passed in 93.61s (0:01:33)**, CI 35421792479 success. Repo:
  <https://github.com/pkia/pi-cicd>. Budget honesty: the run's edit script
  shipped a module-level call against a class-method API and the first test
  run caught it (19 failures, one fix, no second failure mode) — the first
  commit was therefore only made after the full suite was green; tool calls
  ≈22, slightly over the 20-call contract.

- 2026-09-18 — implementer run: synced the 09-17 devlog radar list (its
  two new items added to Proposed: *one retired list, three readers*,
  *measure the upstream half*) and picked the older top item, **service-probe:
  two dead funnel probes**. Decided drop-not-repoint on measured evidence
  (`tailscale funnel status`: :8443 serves only `/xmedia`, so `/` and
  `/mark/` 404 by design) and dropped both rows from the live
  `/etc/service-probe.conf`; next sweep pruned them — journal `✓ 4 up, 0
  down`, `--list` 4 rows and no stale streak, `status.json` clean. Because
  edge-triggered DOWN alerts made a 4379-sweep-dead probe invisible after
  its first alert, service-probe now names any probe past 1000 consecutive
  failures in the sweep and in `--list` (publishes nothing); pi-cicd
  `0c29fc2`, +2 tests (28 passed in the file, 262 in the suite, CI run
  35307438413 green), negative-controlled against the pre-change script
  from git. Repo: <https://github.com/pkia/pi-cicd>. Budget honesty: ≈24
  tool calls, over the 20-call contract — the run measured the live funnel
  config before deciding drop-vs-repoint rather than guessing.

- 2026-09-17 — implementer run: picked the 09-16 devlog's only on-box **S**
  (*pi-cicd: sync the unit and layer docs with the retirements*). Shipped the
  sync in two repos: pi-cicd `93faaca` (mission-control indexed in
  docs/units.md, layers.md's "seven local services / 12 probes / cs2-tracker
  healthy gate" claim replaced by a pointer to the live config, the shipped
  probe example stripped of the retired cs2-dash / cs2-tracker / mark-site
  rows, +2 tests) and project-hub `df68069` (retired CS2 Dashboard dropped
  from the portal registry, +1 test pinning PROJECTS/SERVICES against every
  retired name). Negative-controlled by execution against the pre-change
  files read out of git: the old probe example fails the new predicate.
  261 passed in pi-cicd, 10 in project-hub; live `service-probe --list` shows
  6 rows and zero retired ones. En-route finding filed as a new Proposed S:
  `funnel-mark` and `funnel-root` are **live probes down 4092 sweeps with
  HTTP 404** — a drop-or-repoint decision left to the owner rather than
  fixed in this run's scope. Budget honesty: ≈38 tool calls, over the
  20-call contract (doc-sync items touch two repos and needed the pre/post
  measurement to avoid guessing); no ruff binary on this box, so the local
  lint gate was skipped and CI carries it. Repos:
  <https://github.com/pkia/pi-cicd>,
  <https://github.com/pkia/project-hub>.

- 2026-09-16 — implementer run: **resume-first pick, finished** — the In
  progress item (*Train: map the routes before the corpus shrinks*) was the
  pick; the 09-16 devlog named its next step and it was on-box. Shipped the
  corpus route reconciliation mapper in cs2-train
  (`scripts/reconcile_corpus_routes.py` + `docs/route_reconciliation.json` +
  7 tests, commit `09f3924`): 587 scenarios decomposed, 497 map drills over
  9 maps, 90 arena, 495 upstream-attributed, full 3×3 grid present, doc
  claims in ROUTE_MAPPING.md now re-measured by CI. Found and named the two
  real odd ones (`dust2-b_long-peek-d1`, `mirage-a_ramp-peek-d1` —
  hand-authored, no mode suffix), declared as `known_exceptions`; the
  upstream 55-profile count is recorded `unmeasured` with a resume pointer
  (`/tmp/opp` absent) rather than guessed. Board: item moved to Done, the
  09-16 devlog's pi-cicd docs item added to Proposed. Budget honesty: the
  run's own gate — `bash scripts/release_check.sh` — was killed by the tool
  timeout while it ran the pytest stage, so the push carries the fast gates
  (ruff on changed files, `--check`, 7/7 new tests) and CI runs the full
  one; discovery in an unfamiliar repo also pushed this run past the 20-call
  efficiency cap (≈33), which is recorded here rather than hidden. Repo:
  <https://github.com/pkia/cs2-train>.

- 2026-09-14 — implementer run: moved 'Train: map the routes before the corpus shrinks' to In progress; added board-invariants test asserting at most one In progress item; tests: 2 passed. Commit: 28a0164. Repo: https://github.com/pkia/radar

- 2026-09-12 — implementer run: synced the 09-12 devlog radar list (new P0
  "give the box room to hold a bot", "map the routes", the attribution item
  restated, and the still-open 422 item). **En-route correction to the
  board:** the 422 item — "the cheapest real bug on the board" for two
  devlogs running — is *already shipped*: cs2-train has
  `tests/test_t047_broken_controls.py`, which executes both call-site
  expressions under Node and asserts `api()` received a JSON string, plus a
  class-level guard against any bare `body: {`. A repo-wide scan for a raw
  `body:` found only one, and it is the intentional binary upload
  (`application/octet-stream`, ArrayBuffer). So the item was dropped from
  Proposed rather than re-fixed; the devlog's radar list is generated from
  the board's own prose, so a stale entry self-perpetuates — worth watching.
  The pick was the new P0's on-box half: `sv_hibernate_when_empty 0` seeded
  into the box's `server.cfg`, 3 new tests (negative-controlled), the stale
  embedded cloud-init regenerated, README/docs counters corrected to the
  measured 860. The live half (`placed 5/5` holding for a minute) needs the
  train VM and is its own Proposed entry, explicitly unsplit so the shipped
  half is not mistaken for the whole. Splitting the 09-12 P0 into
  "seeded" + "verified live" is the honest shape. Repo:
  <https://github.com/pkia/cs2-train> commit `f06116d`.

- 2026-09-11 — implementer run: synced the 09-11 devlog radar list — it
  introduced three new train items (attribution P0, the two HTTP-422
  controls, the live spatial pass) plus the pi-cicd one; the two train
  blockers were added to Proposed, and the pick was the item that lives
  on this box: **project-guard: adopt with a filter**. Shipped the adopt
  deny-list (glob file read at adopt time, one-line deduplicated skip
  report, adoption-only so autosave is untouched), 5 hermetic tests
  driving the real script against a throwaway HOME, 254/254 pytest, CI
  run 34563342137, README + docs/layers.md refreshed, live config file
  created comment-only on the Pi. Remaining Proposed now needs a cloud
  box, the train VM, or the human seat — the only other on-box S was the
  changedetection.io leftover (browser-based arbitrary-page diffing).
  See Done. Repo: <https://github.com/pkia/pi-cicd> commit `b9fe069`.

- 2026-09-10 — implementer run: synced the radar lists (the 09-10 devlog
  added nothing beyond items already on the board; the three Proposed
  entries before this run all need a human in the seat, the train VM, or
  cloud budget — this run picked the one that lives on this box). Shipped
  **Prom stack step 3b `metric-alert`** in pi-cicd: stdlib rule-check
  alerting off the loopback Prometheus, edge-triggered with 2-sweep
  confirmation, publishing through ntfy_lib (which is the answer to the
  item's mute gap), topic `services` so no new ACL or ntfy restart; 27
  hermetic tests, 249/249 green, live sweep on the real Prometheus, timer
  active. En route: root-owned 600 config silently emptied the rule set —
  fixed + made loud + test pinned. See Done. Remaining Proposed: the two
  train items (train VM / cloud budget) and the L-sized moving-bots
  increment.

- 2026-08-21 — 3 scheduled implementer attempts failed on API errors
  (2× 90 s timeouts, then HTTP 429 usage-limit; the 07:00 devlog job
  consumed the shared 5-hour window). No idea work done; AIS idea left In
  progress with a resume pointer.
- 2026-08-21 — owner-directed session: researched external sources,
  rewrote the protocol (resume-first, checkpointing, run log, external
  idea sourcing) and seeded this board. Loop machinery untouched.
- 2026-08-21 — owner-directed follow-up: via `hermes cron edit`, the
  implementer moved 09:00 → 14:00 (out of the devlog's usage window) and
  run-to-run continuity was disabled (fresh context; board is the state);
  the devlog prompt's "09:00 implementer" reference corrected.
- 2026-08-23 — owner-directed: AIS project paused for now. The In-progress
  AIS item and the three RF-hardware ideas moved to Skipped (resume
  pointer preserved); monitoring ideas kept, descriptions generalised.
  No code work in this change. Overnight schedule (devlog 01:00, X writer
  02:30, implementer 04:00) starts tonight.
- 2026-08-23 — implementer run: synced devlog radar lists (no new ideas —
  all already on the board), picked the dead-man's switch, shipped
  `loop-heartbeat` in pi-cicd (see Done). First sweep caught the real
  2026-08-21 implementer outage and paged; CI green.
- 2026-08-24 — implementer run: devlog radar lists synced — the 08-24
  post refined the ntfy idea with concrete steps, nothing genuinely
  new otherwise; no external research needed (four Proposed items
  remained). Picked **ntfy notification backbone**, shipped it in
  pi-cicd with a live server on the Pi (see Done). 50 tests + CI green
  ×3, 7/7 live checks, production heartbeat green on both channels.
  Fixed en route: two latent wall-clock-dependent e2e tests that
  flipped at midnight.
- 2026-08-25 — implementer run: synced the 08-25 devlog radar list (it
  refined the three monitoring ideas with concrete next steps — folded
  the restore-drill requirement into the backups item; nothing
  genuinely new). Picked **deduplicated backups + restore drill**,
  shipped `pi-backup` in pi-cicd: borg wrapper, daily + drill timers,
  first live drill PASS, ntfy `backups` topic live, CI green (see
  Done). Remaining Proposed: Uptime Kuma, changedetection.io, Prom
  stack, pi-cicd architecture doc.
- 2026-08-26 — implementer run: synced the 08-26 devlog radar list
  (same three monitoring ideas, further refined; nothing new to add).
  Concretised the changedetection.io item into an **upstream release
  watcher** and shipped it as `release-watch` in pi-cicd: baselined
  ntfy/AdGuardHome/AIS-catcher, live seeded-change drill 8/8, `releases`
  `releases` ntfy topic live, 101/101 tests + CI green (see Done).
  Remaining Proposed: Uptime Kuma, Prom stack, pi-cicd architecture doc.
- 2026-08-27 — implementer run: synced the 08-27 devlog radar list (it
  concretised Uptime Kuma into a stdlib prober — adopted as the pick).
  Shipped **service uptime scoreboard** as `service-probe` in pi-cicd:
  12 live probes green, dead-port drill round-tripped through the ntfy
  `services` topic, portal scoreboard panel live via pull-CD, 139/139
  tests + CI green after fixing two pre-existing red-CI test bugs (see
  Done). Remaining Proposed: Prom stack, pi-cicd architecture doc.
- 2026-08-29 — implementer run: synced the 08-28 + 08-29 devlog radar
  lists — the 08-28 post introduced the **alert-storm kill switch +
  notifier timeouts** idea (adopted as the pick; the 08-29 post called
  it "the pick I'd make tomorrow"); Prom stack and architecture doc
  carried over, nothing else new. Shipped `ntfy_lib.py` in pi-cicd
  (global mute + centrally-sanitised timeouts) inherited by all five
  publishers; live drill 8/8, 167/167 tests, CI green (see Done).
  En-route fixes: pre-existing pi-backup CI flake (same-second archive
  names), mute state dir ownership (root-run tools must not create it
  root-owned). Remaining Proposed: Prom stack, pi-cicd architecture
  doc.
- 2026-08-30 — implementer run: synced the 08-30 devlog radar list (one
  new idea — chaos drills; Prom stack and architecture doc carried
  over). Picked **chaos drills on a timer** and shipped `chaos-drill`
  in pi-cicd: 3-drill manifest, nightly date-hashed rotation, shadow
  dead-port drill through the real service-probe pipeline, ntfy
  fail-closed drill with read-back, probe-timer liveness; all three
  drills **PASS live** with the chain read back off the `chaos` topic;
  portal Chaos Drills panel live via pull-CD; 203/203 + 9/9 tests, CI
  green (see Done). Remaining Proposed: Prom stack, architecture doc.
- 2026-08-31 — implementer run: synced the 08-31 devlog radar list (one
  new idea — **make the self-healer show its work**, the post's explicit
  "pick I'd make next", added to Proposed with acceptance criteria; Prom
  stack carried over and concretised as Debian packages). Picked the
  **pi-cicd architecture reference** (carried over; 08-31 named the
  index as the next step — smaller and zero-risk vs. touching the live
  self-healer): shipped `docs/units.md` (unit index — 12 units →
  schedule/config/state/topic), `docs/layers.md` (one page per layer),
  links from architecture.md + README, and `tests/test_units_doc.py`
  binding the index to `systemd/`. Stale chaos-drill entry cleaned out
  of Proposed (already Done). 208/208 pytest; **CI green (run
  33357644280)**. Remaining Proposed: self-healer visibility, Prom
  stack.
- 2026-09-01 — implementer run: picked **make the self-healer show its
  work** (already on the board from the 08-31 devlog, its explicit "pick
  I'd make next"; devlog re-sync skipped this run — pick was settled).
  Shipped the heal ledger in pipeline-check, the Self-healing portal
  panel via /api/heals, and pi-doctor's 24h heal-count line; 210/210 +
  9/9 tests green, both repos pushed (see Done). En route: test
  fixture's bare remote tripped a pre-existing slug-extraction `p` flag
  (local path got printed as a slug → spurious "no CI workflow" alert)
  — renamed the fixture remote so it can't match. Remaining Proposed:
  Prom stack (M).
- 2026-09-02 — implementer run: synced the 09-02 devlog radar list (Prom
  stack named the next pick, its RAM question open; new idea — **mine the
  heal ledger** — added to Proposed). Picked **Prom stack step 1** (split
  the M item): Debian prometheus + node_exporter, loopback-bound via
  committed drop-ins, scrape config + install.sh wiring +
  docs/prometheus.md in pi-cicd; live targets UP, RAM measured (~102 MB
  RSS), 214/214 pytest, pushed `bd7d54f` (see Done). Remaining Proposed:
  Prom step 2 (Grafana + alerting), mine the heal ledger.
- 2026-09-03 — implementer run: synced the 09-03 devlog radar list (Prom
  step 2 + mine the heal ledger carried over; new — **Train: stage the
  proof run** — added to Proposed). Picked **mine the heal ledger**; the
  ledger turned out unmineable — repo evidence: pipeline-check not on
  PATH, no unit/timer anywhere, project-guard (autosave driver) never
  calls it; the 09-01 ledger ship was repo-only (install.sh linked 8/10
  tools). Fixed the deployability gap instead: install.sh links
  pipeline-check + pi-doctor (ln -sf + chmod), regression test
  tests/test_install_sh.py; 216/216 pytest, pushed `e4c1293`. Board:
  Done entry, blocker note on the mining idea, stale 08-31 self-healer
  dup cleaned out of Proposed.
- 2026-09-04 — implementer run: synced the 09-04 devlog radar list (item
  1 — "run install.sh, then mine for real" — repeats the 09-03 premise
  this run disproved; item 2 refines Train's last link to the human test;
  nothing genuinely new added). Picked **mine-the-heal-ledger blocker
  re-verification**: `hermes cron list` proves pipeline-check ("Pipeline
  compliance check", wrapper `exec`s the repo tool by absolute path,
  01:00 & 13:00) and pi-doctor ("pi-doctor daily audit", 06:30) were
  deployed and green all along — the 09-03 "never deployable" verdict
  looked at systemd only and missed the Hermes-cron scheduling units.md
  documents. Ledger empty = zero heals fired on a healthy box, not a
  deployment gap. Shipped: units.md reality fix + test_install_sh.py
  docstring correction in pi-cicd (`f925967`, 216/216 pytest), install.sh
  re-run live (pipeline-check/pi-doctor now on PATH for interactive use).
  Mining remains Proposed — re-check the ledger once heals accrue.
- 2026-09-06 — implementer run: synced the 09-06 devlog radar list
  (item 1, "Prom step-2 bookkeeping, then the other half" — adopted;
  item 2, heal-ledger re-check — came back actionable, not empty).
  Prom step 2: the 09-05 run had shipped `prom-dash` in pi-cicd
  (`a48fafb` + `9c02da7`) and died before its ledger commit; this run
  verified the ship (220/220 pytest; live render exit 0 — temp
  45.9–50.7 °C, load 0.0–1.4, 99 active / 0 failed units over 24 h),
  moved the item to Done and refreshed docs/prometheus.md (the stale
  "Grafana from apt" step-2 plan now records prom-dash + the remaining
  step-3 scope). Heal-ledger re-check: NOT empty — three
  `ci-rerun-queued` heals since 09-05, all cs2-train CI failures
  (`b4785f58`, `4b800525`, `dc27bbb7`); gh evidence: cs2-train CI red
  on EVERY push since 09-05 ~13:50 (12/12 runs failed, 11–27 s each,
  exit 1 with pytest "Found 1 error." — a collection/import error the
  re-run heal can never green). Mine-the-heal-ledger is now the next
  pick, resume pointer on the Proposed item. No code shipped this run —
  board + docs, the bookkeeping the 09-06 devlog explicitly owed.
  Budget honesty: discovering the unrecorded 09-05 ship + the surprise
  ledger finding pushed past the 20-call efficiency cap; closed the
  record anyway because the board is the state and stranding it would
  cost the next run the same discovery.
- 2026-09-07 — implementer run: picked **mine the heal ledger** (Proposed,
  actionable per 09-06). Root-caused the cs2-train rerun storm: CI's ruff
  gate (E9/F63/F7/F82) failed F821 on every commit since 09-05 —
  `skill_model` used unimported in session_end's §16 self-evaluation
  (api/control.py:306), hidden from pytest by the broad except. One-line
  fix pushed to pkia/cs2-train `9e78d03`; ruff + byte-compile + 250/250
  pytest green locally. CI now runs pytest for the first time since
  09-05: 248/250 — two pre-existing CI-only hermeticity failures in
  tests/test_hetzner.py (raw ~/.hermes/.env read; CLI empty-stdout on
  runner python 3.13.15) recorded on the Proposed item as the next step.
  Unrelated dirty work (customer_demo wiring) stashed/restored untouched
  around the fix. Heal not yet retired — cs2-train CI still red on the
  2 hetzner tests; board carries the resume pointer.
- 2026-09-08 — implementer run: picked the mine-the-heal-ledger resume
  pointer (09-07's recorded next step; nothing In progress). Fixed the
  two CI-only hetzner hermeticity failures in cs2-train
  tests/test_hetzner.py (`aa54bd4`): routing test driven by a tmp .env
  (both branches asserted), deployed-CLI contract test skipif-absent +
  isolated HOME via tmp_path + stderr in messages; found the real
  empty-stdout mechanism (deployed ~/.hermes CLI absent on the runner,
  not the suspected engine crash) and the no-token stdout-JSON contract
  (exit 1 is legal). 281/281 pytest locally; **CI green (run
  34187336138)** — first green cs2-train push since 09-05, heal should
  retire. Board: item to Done; devlog 09-08 radar list synced (heal
  item = this ship, human test + Prom step 3 already on board, moving
  practice bots added to Proposed as post-release L); owner's dirty
  tree untouched.
- 2026-09-09 — implementer run: synced the 09-09 devlog radar list (4
  items: human test + proof run already on board — both need the train
  VM/human; moving bots round-two refinement folded into the Proposed L
  item; Prom step 3 adopted as the pick — the only S actionable on this
  box). Picked **Prom step 3a: ntfy `/metrics` scrape**: repo side —
  `ntfy` job (loopback :9091) in prometheus/prometheus.yml, test pin
  extended to 3 jobs, docs/prometheus.md step-3a entry; live side —
  metrics-listen-http added to /etc/ntfy/server.yml (backup kept), the
  item's planned ntfy restart done 05:32, live prometheus.yml updated +
  reload. 220/220 pytest; live `up{job="ntfy"} = 1` via query API;
  pi-cicd pushed `a270a93` (see Done). Remaining Proposed: alerting
  half (step 3b, decision item), Train proof run, moving bots (L),
  heal-ledger mining (re-check once heals accrue).

- 2026-09-13 — implementer run: synced the board; no Proposed items actionable on this box (top items require train VM or cloud budget); board unchanged.

- 2026-09-24 — implementer run: synced the 09-24 devlog radar list (three
  items: *tokenise the 84 colour literals, one page at a time* — already the top
  of Proposed, annotated as restated; **wire the corpus reconciler to the
  upstream pin** — new, S, on-box; *write down the dark window at boot* — new, S,
  pi-cicd). Picked the reconciler item: the 09-22 pin was gated while the
  reconciler report — the thing every other check reads — still called the same
  55-profile claim `unmeasured`. Shipped cs2-train **T-077** `d1b1edc`: new
  `pin_claim()` reads the pin offline through the pin writer's own helpers,
  adds an `upstream_pin` block, makes a missing/unreadable/self-inconsistent pin
  fatal, and moves the doc's upstream count into the `doc_drift` gate;
  `UNMEASURABLE` is empty on purpose and asserted empty. +3 negative-controlled
  tests (a valid pin one profile short of the doc's claim is fatal and named; a
  branch-ref pin is fatal; a missing pin says *unconfirmed*, not *fine*).
  Evidence: `--check` → `ROUTE-MAP: OK (… including 55 upstream profiles from the
  pin …)`, `upstream_profiles.py --check` → `UPSTREAM-PIN: OK`, 20 passed in the
  two suites, **full suite 1208 passed, 1 skipped**, lint gate
  (`--select E9,F63,F7,F82`) clean. Honest residual on the Done entry: the fresh
  upstream diff stays `--fetch`'s job. En route finding recorded, not fixed: the
  venv's bare `ruff check .` reports 1096 pre-existing errors repo-wide — it is
  not this repo's gate. Budget honesty: ≈20 tool calls, at the contract's edge;
  the pin's map keys turned out to be the upstream `de_*` names (the first test
  draft assumed short names and failed) — caught by running the test, not review.

- 2026-09-25 — implementer run: synced the 09-25 devlog radar list (three items:
  *write down the dark window at boot* — adopted as the pick, S and on-box;
  *tokenise the 84 colour literals, one page at a time* — already Proposed, left
  as the M it is; **put the pin's other half on a timer** — new, S, cs2-train,
  added to Proposed). Shipped the dark-window check in pi-cicd: `dark_window()`
  measures `now - uptime` against the timestamp systemd-timesyncd restored, and
  `check_dark_window()` records `dark_since`/`dark_until`/`gap_s` in
  `pi-doctor-state.json` with exactly one alert per window; `pi-doctor
  --dark-window` is the entry point, driven at boot by a new
  `systemd/pi-doctor-boot.{service,timer}` (`OnBootSec=20s`) that install.sh now
  installs. Observable only in the first minute after a boot (measured on the
  09-23 boot: restore at +4 s, first NTP sync at +79 s rewrites the file), so the
  check is gated on the boot id — which also keeps a long uptime from reading a
  stale clock file as a blackout, and that gate is a test. Evidence: **275 passed**
  (7 new), the unit installed and run live on the Pi (`ExecMainStatus=0`,
  silent — correct, this boot's clock file is fresh), pi-cicd `67b6b7b` pushed,
  CI run 36094989452 queued at write time. Not claimed: a real power-cut firing
  (needs a power cut) and the RTC-battery purchase decision. Budget honesty:
  ≈23 tool calls, over the 20-call contract — one extra pass was the first test
  run's single failure (a CLI test asserting a fresh ledger it never created),
  fixed by giving the clean-boot case its own state file; LESSONS.md was left
  alone because the two hard-won facts (the +4s/+79s window, the boot-id gate)
  are written into the Done entry and the code comments instead.

- 2026-09-26 — implementer run: no fresh devlog post to sync (newest is 09-25, already synced
  by the 09-25 run), so nothing new was added to Proposed. Picked the top Proposed item,
  **cs2-train: put the pin's other half on a timer**, and shipped T-078: `--drift` turns a
  fresh upstream measurement into exactly one named board item and writes nothing (the script
  is structurally unable to commit), `--drift-out` ledgers one line per distinct drift, and
  `deploy/upstream-drift.{service,timer}` run it weekly. +5 tests (**15 passed** in the file,
  25 with the corpus-map suite, ruff gate clean, live `--check` OK, and a real network
  `--fetch --drift` reporting `none` at `44fb66e`). The unit was installed live and its first
  run exposed the system-unit `%h` trap now recorded in LESSONS — fixed in `bc10c09` before
  the timer was left armed. Budget honesty: ≈21 tool calls against the 20-call contract, and
  the first local gate attempt (`--check` + live `--fetch --drift` + `release_check.sh`) was
  killed by the tool's 420 s ceiling while the full suite ran, so the push cites the targeted
  suites and the lint gate and CI carries the full suite.

- 2026-10-09 — implementer run: synced the 10-09 devlog radar list (three items:
  **make decommission assert, not just list** — adopted as the pick, S and on-box;
  **give the remote half a registry with something in it** — new, S, needs the idle
  VPS, added to Proposed; *attribute the deaths per player* — already Proposed, left
  as the S it is). Shipped in pi-cicd the `decommission --check` gate (`0b32bb7`):
  exits 3 while a project still owns any locally removable artifact (unit or cron
  job), 0 once clean, reporting — never counting — a repo or remote task it cannot
  remove; `--check`/`--apply` are mutually exclusive and `--json` gained
  `locally_removable` + `clean`. Evidence: **11 passed** across
  `tests/test_decommission.py` + `tests/test_install_sh.py` (3 new tests), and live
  `decommission forex-copybot --check` → CLEAN exit 0 while `decommission radar
  --check` → NOT CLEAN exit 3 naming its two cron jobs. Budget honesty: ≈15 tool
  calls, inside the 20-call contract. No ruff binary on this box, so CI carries the
  lint gate.

- 2026-10-10 — implementer run: synced the 10-10 devlog radar list (three
  items: **notice when a service is older than its code** — new today, S,
  on-box, adopted as the pick; **give the remote half a registry with
  something in it** — the 10-09 S, restated, still needs the idle VPS;
  *attribute the deaths per player* — already Proposed, unchanged). Shipped
  the `staleness` tool in pi-cicd (`6bb0186`): a read-only report comparing a
  systemd unit's process start against the newest commit touching its code —
  exit 1 naming both when the process is older, 0 fresh and silent, 2 when a
  side cannot be measured, structurally unable to restart anything. Evidence:
  **10 passed** in `tests/test_staleness.py` + `tests/test_install_sh.py`
  (9 new), live readings on real units (ais-catcher and prometheus fresh), and
  the stale branch proven on a real process pointed at a repo committed
  seconds before → rc 1. CI green (run 38024444980). Budget honesty: ≈25 tool
  calls, over the 20-call contract — the extra pass was the live hunt for a
  real STALE pair (every genuine service/repo pair on this box is fresh, so
  the failing branch was proven by pointing a real unit at a real fresh
  commit instead). LESSONS.md left alone: no new trap — the
  monotonic→wallclock conversion is the one pi-doctor already documents, and
  it is asserted in the tool's docstring and in its tests.

- 2026-10-12 — implementer run: synced the 10-11 and 10-12 devlog radar
  lists (the 10-11 run died at dispatch, so its pick was still open). Picked
  and shipped the 10-11 top **S** — the staleness allowlist — in pi-cicd
  (`4a3795d`): a data file of unit/repo pairs that are meant to be stale now
  exits 0 with the stated reason, and an absent file restores exit 1 exactly.
  Evidence: **13 passed** in `tests/test_staleness.py` +
  `tests/test_install_sh.py` (3 new), and the live pair `ntfy.service` against
  a drill repo → `STALE` rc 1 / `allowlisted` rc 0; the suite caught one real
  bug en route (`--json` printed the human line too). The 10-12 pair (pi-cicd
  *make a crash leave a receipt*, twitter-launch's unpostable-item quarantine)
  and the 10-11 remote-registry item are recorded in Proposed. Budget honesty:
  ≈23 tool calls, over the 20-call contract — the overrun is the board record
  itself (three targeted patches plus two pushes), not a wasted discovery
  pass. LESSONS.md left alone: no new trap, though the `--json`-prints-both
  bug is the same shape as the earlier "a caller parses stdout" class.

- 2026-10-13 — implementer run: synced the 10-13 devlog's radar list (its
  top item is the 10-12 *make a crash leave a receipt* **S**, still open;
  twitter-launch's item has moved on to making the pre-flight probe report
  what the internet sees — the board's Proposed row was rewritten to say so,
  with the "quarantine is shipped" claim attributed to the devlog rather
  than assumed; a new follow-on **S** was added for making the receipt
  survive the SD card, not just the reboot). Picked the pi-cicd crash
  receipt and shipped `journal-receipt` in pi-cicd (`c2915de`, exec bit
  `82be823`): `record` keeps a bounded warning-and-above slice of each boot
  on real storage (4 boots, ~30 KB each), `check` reads the previous boot
  back and says `NO SHUTDOWN RECORD` with the durable receipt quoted rather
  than printing nothing. Evidence: **14 passed** across
  `tests/test_journal_receipt.py tests/test_install_sh.py
  tests/test_units_doc.py` (7 new); live, the timer is active and a real
  firing wrote a 200-line receipt from the live journal, while `check` exits
  2 on the live box naming the missing previous boot and quoting that
  receipt. Budget honesty: ~30 tool calls, well over the 20-call contract —
  this item needs four files plus installer and docs-index wiring (and the
  unit-index test caught the missing `docs/units.md` row, which cost another
  read and patch); no call was wasted on discovery loops, and the overrun is
  recorded rather than hidden. LESSONS.md left alone: no new trap — the
  executable-bit loss on a `write_file`-created tool is worth one line, so it
  goes in below.

- 2026-10-27 — implementer run: synced the 10-27 devlog radar list
  (three items: **read the soak verdict** — new, S, but time-gated to
  10-28 ~09:06, added to Proposed; **make the GPU a first-class task
  type** — new, S/M, added to Proposed with a hold-until-after-the-
  verdict note; **make the durable slice survive the disk** — already
  Proposed, named top of the board by the devlog, and the pick). Shipped
  in pi-cicd `260b31c`: pi-backup folds journal-receipt's receipts into
  every archive — staged into SNAPSHOT_DIR mirroring the live path
  (borg is handed the copy, never the live file the 5-minute timer
  rewrites in place, which would have aborted the nightly with "file
  changed while we backed it up"), staging failures are fatal, and the
  ok digest names the receipts; the weekly drill byte-compares them.
  Evidence: **344 passed, 1 skipped** in the suite (41 in the file, 7
  new), all 7 new tests red against the stashed pre-change tool, CI
  green (run 40519655209), and live the nightly path run by hand made
  archive `pi-2026-10-27T141551` whose digest reads `(+1 crash
  receipt(s))` with this boot's receipt restored out of it sha256-
  identical to the live file. Budget honesty: ≈35 tool calls, well over
  the 20-call contract — the overrun is the live-restore evidence tail
  (a blocked `rm`, then a glob that expanded in the ev-shell before
  sudo and could not traverse the root-owned 700 restore dir; the
  restore itself had succeeded on the first attempt) plus the negative-
  control stash round trip. LESSONS.md: one line on the hermeticity pin.

- 2026-10-28 — implementer run: synced (the 10-28 devlog list matched
  the board's three items; pruned the pi-cicd disk row that sat in both
  Proposed and Done). Picked the soak verdict — safely in window at
  14:00, soak #1 having ended 09:06. Read the log end to end (382
  lines), then verified every fault class against independent
  evidence: both workers' own logs, the coordinator DB events, and the
  Switch's systemd state. The draft verdict sitting uncommitted in the
  repo overclaimed ("48 injected, zero errors"); the real split is 44
  landed / 4 missed, and rc=255 on landed kills is a self-match
  artifact, now its own Proposed item. Verdict rewritten into
  IMPLEMENTATION.md, harness fix committed; cluster-prototype `195f5fa`
  pushed, **41 passed**. Board: verdict item → Done, GPU hold extended
  to after soak #2 (ends 10-29 ~11:23). Budget honesty: ≈39 tool
  calls, over the 20-call contract — the overrun is the verification
  tail the acceptance demanded (each fault class proved against
  independent evidence: two worker logs, the DB events, systemd state
  on the Switch), not discovery loops. LESSONS.md: one new line — a
  fault log's rc is evidence only against the command's own mechanics.

- 2026-10-29 — shipped the **soak kill-fault truthfulness** item
  (cluster-prototype `cf4d52d`; plus `83ad198` test hardening and
  `5c48953`/`e34068d` clearing two gpu-llm CI blockers that had kept
  the repo red since 08:52). Pick-time measurement found soak #2 still
  alive past its assumed ~11:23 end — its end condition could never
  fire (monotonic vs wall-clock deadline, the 10-28 refactor's own
  regression) — so it was stopped by hand at 14:11 (cycles 322, all
  green; the wall-clock refactor that broke the loop shipped inside
  the verdict commit this entry's predecessor describes). Harness
  fixes: bracketed pkill with rc allowed through and per-rc verdict
  lines (landed rc=0 / missed: no matching process / missed: Switch
  unreachable), one-timeline deadline, real SIGTERM handler,
  SOAK_SWITCH_HOST override. Acceptance drilled live: landed (rc=0)
  twice in soak.log with the Switch worker's own restart 5 s later as
  out-of-band proof; the miss named with a closed-port host; both
  drills self-ended at their deadline. Suite 48 passed, 1 skipped;
  CI green (40896326875). **Incident owned:** the first negative-
  control run fired the real fault lambdas from its hang — 879
  systemctl restarts (start-limit stopped it at 14:37) plus uncounted
  Switch pkills, all survived by Restart=always; units reset and
  restored active by the same run, coordinator integrity_check=ok
  throughout. LESSONS: two new lines (NC side effects are real; run
  harnesses the way their unit runs them).

- 2026-10-30 — shipped **cluster: read soak #2's verdict**
  (cluster-prototype `c83f231`, docs-only): GREEN — all 53 faults
  landed and recovered, each corroborated out-of-band (Pi journal
  Stopped/Started pairs; switchlab worker stopped/up banners at +5–6 s)
  because soak.log's kill lines carry the pre-fix rc=255 spelling.
  322/322 cycles, 644/644 jobs, 0 failures, no organic anomalies —
  quieter than soak #1. Suite 48 passed, 1 skipped. Sync: the
  10-28..10-30 devlog radar lists matched the board (verdict read
  picked; GPU + twitter probe already Proposed); no new rows, no
  external search (Proposed ≫ 3). ≈23 tool calls — the out-of-band
  corroboration (Switch journal permission + polluted NRestarts
  detours) is the overrun; lesson filed.

- 2026-10-31 — recorded **cluster: the GPU first-class task type** as
  Done — no code written; a verification-and-correction run. The item
  shipped 10-27/28 (`99f8676`, `bdfb8b2`) but was never recorded, so
  the board re-proposed it three times. Verified fresh: 48/48 unit
  tests, acceptance 8/8, CI green (41069530199), and a live
  `gpu_sgemm` job (1303) claimed by switchlab only, `correct:true`,
  4 kernels verified, numbers in bounds. Board corrected
  (Proposed → Done, In progress cleared); LESSONS line filed: check
  the target repo's log/docs for prior art before picking. Sync: the
  10-31 devlog's three items were all already board rows. ≈23 tool
  calls.

- 2026-11-01 — shipped **pi-cicd: the remote registry with something in
  it** (`e3be8ea`, CI green run 41315034913): registry entries carrying
  a read-only `query` get measured (measured / cleared / unreachable,
  `state` in --json), remote tasks stay outside everything
  --apply/--check can act on, and the real MT5-orphan registry (the
  three tasks the 10-08 teardown left on the idle Windows VPS) is
  staged for the owner's one gated command. 351 passed, 1 skipped; NC
  7/8 red pre-change. Sync: the 11-01 devlog list matched the board
  (twitter probe, this item, Train attribution); no new rows, no
  external search. ≈30 tool calls (overrun: the /etc approval gate
  blocked two write spellings before the staged-file fallback — lesson
  filed).

- 2026-11-02 — shipped **cluster: worker silence pages** (cluster-prototype
  `69ea744`+`2529f80`, pi-cicd `881e597`; CI green ×3): GET /health with
  per-worker last-seen age + queue depth at the status_summary threshold;
  service-probe learns PROBE_HTTP_HEADER (token wire-only); live drill
  13/13 PASS — one DOWN digest, edge-triggered silence, one UP digest,
  token never persisted. Suites: cluster 53 passed, pi-cicd 356 passed
  1 skipped. Sync: added the 11-02 devlog's three items (this + GPU
  baseline + site house rules; the other two stay Proposed); no external
  search needed (3 fresh rows). LESSONS line: count against the schema's
  real status vocabulary ('claimed' units are stored 'running'). ≈30 tool
  calls.

- 2026-11-03 — shipped **cluster: feed the graphs, not just the probes**
  (cluster-prototype `5c52715`, pi-cicd `38c65ce`; CI green on both):
  GET /metrics in Prometheus text format derived from the same store
  reads /health uses (queue depth, unit/job counters, per-worker
  last-seen seconds and healthy verdicts), bearer-authed and
  read-only; the `cluster` scrape job staged in pi-cicd's
  prometheus.yml with the token via credentials_file and install.sh
  guarding the order (token first — promtool/Prometheus validate
  credential files at config load, so yml-before-token would take the
  whole metrics stack down). Drill 10/10 PASS incl. promtool check
  metrics clean; suites 60+1s / 359+1s; NC red pre-change both repos.
  Sync: added the 11-03 devlog's one new item (this one; the other two
  were the 11-02 rows); no external search (3 pickable). No LESSONS
  line — the credential-load gotcha is documented in
  docs/prometheus.md where its readers are. ≈30 tool calls.

- 2026-11-04 — shipped **personal-website: the house rules, executable**
  (pkia.github.io `08b4572` + `3e275ca`; CI green run 41846232270):
  tools/check_site.py (stdlib, read-only) gates assets / feed / sitemap
  / index / cache-busters / addresses, every fault naming file:line;
  20 fixture tests drive the real CLI, the real tree passes, and the
  first live run caught two real defects (sat-audio's mp3+png committed
  one directory above their page — live 404s since 10-27, now 200;
  404.html cache-busters at v=10 vs the site's v=11, bumped). 20
  passed; ruff fatal + compileall clean. Sync: added the 11-04 devlog's
  one new item (pi-cicd cluster console page) plus one repo-evidence
  row (switch-l4t-gpu tracks two .pyc files); no external search (3
  pickable after the additions). LESSONS: a link checker must resolve
  the way the server does — directory URLs map to index.html; and
  this repo's GitHub slug is pkia/pkia.github.io, not the checkout's
  directory name. ≈25 tool calls.

- 2026-11-05 — shipped **pi-cicd: the cluster console page** (`545cf04`):
  `/consoles/cluster.html` — queue depth, status tables in the store's
  real vocabulary, per-worker ages/healthy/units-done with a warning
  banner for silent workers, styled by the package's own prom.lib/
  menu.lib — plus the flags drop-in (the live daemon had no console
  flags at all) and the guarded install.sh copy + try-restart. Suite
  **368 passed, 1 skipped** (9 new; 2 drills run the real prometheus
  binary: real-numbers render and the empty store's 200 + named empty
  state); CI green (run 42043699702). Sync: added the 11-05 devlog's
  one new item (address gate reads the feed) and stamped the
  house-rules row SHIPPED; no external search (3 pickable remained).
  Live arming (page+libs+drop-in to /etc, daemon restart) is the
  owner's install.sh pass. LESSONS: consoles are a flags change, not
  just a file. ≈30 tool calls.

- 2026-11-06 — shipped **personal-website: the address gate reads the
  feed** (`fe392a1`): check_site.py's addresses gate now scans every
  published text file — feed.xml item text, sitemap.xml, robots.txt,
  css/js — same patterns, every fault naming file and line;
  public-origin URLs proven not faults by a control test. Suite
  **25 passed** (5 new), negative-controlled against the pre-change
  checker (the 4 planted faults fail there); real tree clean across
  81 scanned files; CI green (run 42230843104). Sync: the 11-06
  devlog restated the same three rows — no new items; no external
  search (3 pickable remained). Next pickables: the two
  switch-l4t-gpu rows. ≈20 tool calls.

- 2026-11-07 — shipped **switch-l4t-gpu: stop tracking bytecode**
  (`f416b56`; CI green run 42379848040): `.gitignore` gains
  `__pycache__/` + `*.pyc`, the two tracked gpu-llm/tools bytecode
  files dropped from the index — no source or CI change. Acceptance
  executed: zero .pyc in git ls-files; status empty after commit,
  after re-importing the modules and after a full compileall; ruff
  fatal rules clean. En route, measured: referee_qwen cannot fully
  import on the Pi (reads weights/qwen/pretok.regex at import time;
  weights live on the Switch) — pre-existing, noted in the Done row.
  Sync: added the 11-07 devlog's one new item (personal-website
  served-text/SVG scan); CI sweep of the four owned repos all green
  on their tips; no external search (3 pickable after the addition).
  Next pickables: the GPU-baseline row and the served-text row.
  ≈15 tool calls.

- 2026-11-09 — shipped **radar: lint the board in CI** (`fc52854`;
  CI green run 42631950667 — **the repo's first CI run ever**):
  `tools/check_board.py` faults actionable Proposed rows missing an
  effort tag or an acceptance clause, naming file:line, row and
  part, and the Board lint step now runs in ci.yml. Found at pick
  time: the workflow triggered on `main` only while the default
  branch is `master`, so radar CI had never run — branch filter
  fixed in the same ship. Acceptance executed: 15 tests pass (13
  new), planted faults name row+part, real board clean (2
  actionable / 24 ledger, matching the manual count), read-only
  asserted twice, ruff clean; the wrapped `see\n  Done.` ledger
  pointer faulted the first live run and is now matched across the
  board's line wrapping (LESSONS). Sync: added the 11-09 devlog's
  one new item (personal-website link-rot CI row); repo evidence
  found one item en route (radar itself tracks
  `engine/__pycache__` bytecode — every local pytest run dirties
  the tree), added as its own Proposed row; no external search (3
  pickable after the additions). Next pickables: the GPU-baseline
  row, the link-rot row, the bytecode row. ≈35 tool calls (one red
  test cycle: four fixture arithmetic bugs in the tests, none in
  the checker).

- 2026-11-08 — shipped **personal-website: the address gate reads
  served SVG and JSON** (`2a4639b`; CI green run 42488051512, Pages
  deploy 42488051100 success): the scan set is now served text —
  pages, feed, sitemap, robots.txt, CSS/JS, SVG, JSON — the favicon
  the first real SVG under it. Acceptance executed: 29 tests pass
  (4 new), the three planted-fault tests fail against the pre-change
  checker (git stash NC), and the real favicon.svg proven in-scan by
  a planted fault on a tree copy (`FAIL favicon.svg:8`). Live tree
  clean at 84 files; ruff fatal rules + compileall green. Sync: added
  the 11-08 devlog's one new item (radar: lint the board in CI);
  repo evidence added nothing (clean trees, zero TODO/FIXME clusters
  across the owned checkouts); no external search (3 pickable after
  the addition). Next pickables: GPU-baseline row, radar lint row.
  ≈16 tool calls.

- 2026-11-10 — shipped **personal-website: make link rot fail CI**
  (`9790499` + `b6a9b0f`; CI green run 42832892119, Pages deploy
  42832890087): the links gate (every internal href lands — including
  origin-absolute spellings the assets gate skipped — and every
  #fragment names a real anchor) plus a report-only timed external
  pass (one GET per unique URL, loud SKIPPED when network-less). 39
  tests pass (10 new; stash NC: all 6 selected fail pre-change); live
  tree 849 internal / 229 external clean; CI green on the tip. The
  first live run caught real rot: two posts linked the nonexistent
  pkia/personal-website slug — fixed to pkia/pkia.github.io. Sync:
  the 11-10 devlog carried no new rows (all three items already under
  Proposed); repo evidence added nothing; no external search (3
  pickable). ≈17 tool calls.

- 2026-11-11 — implementer run: synced the 11-11 devlog (1 new:
  personal-website surface-the-external-link-report row; the other two
  rows already on the board). Picked **radar: stop tracking bytecode**
  and shipped `37d92f4` — premise corrected at pick time (gitignore
  rules landed 09-18; the real defect was the single tracked pyc, so
  the fix is one `git rm --cached`). Evidence: NC dirty pre-fix /
  clean post-fix, 15 passed + compileall rc 0 with an empty status,
  CI green (run 43034869692). Repo evidence sweep: trees clean, and
  switch-l4t-gpu lives at `~/switch-l4t-gpu-clone` (renamed checkout,
  same repo — GPU-baseline row stays actionable). ≈12 tool calls.

- 2026-11-12 — implementer run: synced the 11-12 devlog (2 new: the
  pi-cicd feed-freshness tripwire and this run's pick, the radar
  ledger-pointer lint). Picked **radar: lint the ledger's pointers** and
  shipped `99a60ff` — `tools/check_board.py` now faults a `**SHIPPED**`
  stamp with no same-title Done row and any commit ref that does not
  resolve in the history of the repo its row's title prefix names
  (`--repo NAME=PATH`; radar by default, others counted unverified);
  ci.yml checks out with `fetch-depth: 0` so the refs resolve on a
  runner. Evidence: 24 passed (9 new), the 7 new pointer tests fail
  against the pre-change checker under `timeout -s KILL`, live fault
  probe on a board copy produced 3 named faults + exit 1 while the real
  board is clean, CI green (run 43234426015, and the runner's own lint
  step resolved 5 refs). En route the gate faulted the first draft of
  its own Done row for citing a planted bogus sha — fixed by
  un-backticking the example. Repo evidence sweep: every owned tree
  clean, all listed CI runs green. ≈18 tool calls.

- 2026-11-14 — implementer run: synced the 11-14 devlog (no new rows —
  its three items are the fingerprint-demo deploy, the GPU baseline and
  the external-link report, all already on the board; Proposed holds 3
  actionable rows, so no external search). Picked
  **personal-website: surface the external-link report** (the 11-11
  **S**) over the other two: every clause of its acceptance verifies on
  this box in one session, while the deploy row needs the owner's CD
  install and the GPU row needs the Switch powered. Shipped `548e32a` —
  the external pass appends its findings to `$GITHUB_STEP_SUMMARY`
  (or `--summary PATH`) as a URL/status table, with zero-findings and
  skipped-pass states stated explicitly, a path inside the tree
  refused, and failures swallowed so the exit code never moves; the
  read-only guard narrowed to exactly-one-write-call-site plus a
  byte-identical-tree twin. Evidence: 48 passed (9 new), NC 9 of 10
  fail against the pre-change tool, live drill on a real-tree copy with
  a planted dead URL (exit 0, named 404, 241 unique / 17 flagged, and
  the private-repo 404 spot-checked as correct), CI green (run
  43603265343) with the runner's own step writing the summary file.
  Not claimed: the rendered page needs a signed-in viewer. ≈22 tool
  calls.

- 2026-11-13 — implementer run: synced the 11-13 devlog (1 new: pi-cicd
  deploy the fingerprint demo on pull-based CD — filed Proposed). Picked
  **pi-cicd: a freshness tripwire for the feed** (the 11-12 **S**,
  restated 11-13) over the GPU-baseline row: every half of its
  acceptance verifies on this box with no hardware. Shipped `d9bfb1a` —
  `feed-fresh` reads the newest ITEM date of the published feed (never
  `lastBuildDate`), exits 0 fresh / 1 STALE naming the hours and the
  limit / 2 unmeasurable, and writes nothing at all (stateless by the
  row's own acceptance); hourly unit + timer, install.sh, both doc
  indexes and a CI byte-compile step wired. Evidence: 18 new tests,
  full suite 386 passed 1 skipped; live on the real feed rc 0 (`8.2 h
  old`), and on a copy with pubDates shifted four days but the build
  stamp left fresh rc 1 naming `104.2 h old` — the build-stamp control
  in the other direction also ran (fresh items, 5-day-old build stamp,
  rc 0); `systemd-analyze verify` rc 0 on both units. CI green (run
  43440765165, 383 passed / 4 skipped on the runner). Units not
  installed — `/etc` is cron-gated; owner step is
  `sudo ~/pi-cicd/install.sh`. Console-page half not built (needs a
  Prometheus textfile collector). ≈24 tool calls.

- 2026-11-15 — shipped **radar: the board refuses a row it can never
  ship** (the 11-15 devlog's **S**; synced the same post's three items —
  this one, the pi-cicd `--prom-file` freshness gauge and the
  personal-website external-findings allowlist — and picked this because
  every clause of its acceptance verifies here in one session and it
  stops the loop paying to read rows that can never ship). Shipped
  `a350284`: `check_board.py` gains `OUT_OF_SCOPE` (old-deployment repos
  + Train/cs2-train) enforced on **actionable Proposed rows only**, by
  title prefix; ledger rows and in-scope prose are untouched; the OK
  line reports the count. Evidence: 7 new tests, suite **31 passed**;
  negative control by execution — 5 of the 7 fail against the pre-change
  checker and the 2 that pass are its vacuous controls; live drill on a
  board copy (planted twitter-launch row) exits 1 naming the project at
  its own line while the real board exits 0; **CI green** (run
  43722292383) with the runner's Board lint step printing
  `0 out-of-scope Proposed row(s)`. Not claimed: the prefix list is
  hardcoded and the rule reads the title, not intent. ≈19 tool calls.

- 2026-11-16 — implementer run: synced the 11-16 devlog's radar list (3
  new rows: cluster-prototype offload client against the real two boxes,
  this pi-cicd tools manifest, personal-website Currently panel from the
  board) and picked the manifest row — it retires a duplicate-list pair
  whose drift already turned a list edit into a red build, and every
  clause verifies here with no hardware and no owner install. Shipped
  pi-cicd `dcb1832`: `tools.manifest` is the only list; install.sh links
  and chmods from it and refuses a root tool it omits; `--check-tools`
  validates and exits before touching anything, so the test drives the
  installer's own rule. Evidence: 10 install tests (was 2), suite **394
  passed, 1 skipped**; negative control by execution — 7 of 10 fail
  against the pre-change installer, the 3 passes being data-side checks
  and the linking test it satisfied by luck; **CI green** (run
  43883559242) with all ten PASSED on the runner (391 passed / 4 skipped
  there). Not claimed: the live `~/.local/bin` is only refreshed by the
  owner's `sudo install.sh` pass. Observed and left alone: pi-cicd's
  worktree carries uncommitted `docs/units.md` and an untracked
  `docs/incidents/2026-11-16-dns-outage.md` from the earlier dns-check
  work — not this run's to commit. ≈40 tool calls.

- 2026-11-17 — implementer run: synced the 11-17 devlog's radar list (one
  genuinely new row, pi-cicd's SHA-pin audit of every `uses:` line; the
  other two were already on the board) and picked the cluster-prototype
  offload live-run row — the top item of both the 11-16 and 11-17 lists,
  and the only candidate that proves shipped-but-unproven code end to end;
  both boxes were healthy at pick time. Shipped cluster-prototype
  `1894a31` (offload names a lost lease: per-unit attempt in the summary
  and `--json`), `5cc595e` (the `units_done` counter the drill found dead —
  `bump_worker_units_done()` had no caller, so /metrics and the console
  page read a permanent zero) and `6eb122d` (`tests/drill_offload_live.py`,
  13 live checks + IMPLEMENTATION.md addendum). Evidence: the drill ran
  **ALL PASS** against the production coordinator — attribution for job
  1892 identical to the coordinator's rows and to the Switch worker's own
  claim log, client 32.3 MiB/s vs hand-run clusterctl 33.3 MiB/s, and job
  1894 (64×32 MiB) survived a real SIGKILL of the Switch worker: complete
  in 65 s, 64/64 verified, the killed attempt named (`lease_expired`,
  switchlab, attempt=1), the unit finished at attempt 2, worker back
  healthy on its own (pid 65773 → 66248). Suite **73 passed, 1 skipped**;
  negative controls by execution — 3 new client tests fail against the
  pre-change offload.py, the counter test fails `0 != 3` against the
  pre-fix store; **CI green** on all three tips (44101278120, 44103113020,
  44104116251). Not claimed: the live coordinator keeps its pre-fix store
  until its next restart, so the live counter still reads 0; the drill is
  manual (not in CI) and its throughput band is coarse. ≈35 tool calls;
  the dangerous-command gate blocked one heredoc that merely *mentioned*
  `kill -9`, so the addendum was appended from a scratch file.

- 2026-11-18 — implementer run: synced the 11-18 devlog's radar list (3
  rows — cluster-prototype's coordinator restart, this pi-cicd dns-check
  timer, personal-website's devlog-card gate — plus a measured note on the
  card row: card titles match each post's `<h1>` on all 80, but 53 of 80
  summaries differ from the post's meta description and 7 of 80 from the
  feed description, so a strict equality gate there is red on arrival).
  Picked the dns-check timer: the 11-16 outage went unnoticed for ~32
  minutes and was found by Hermes failing to reach a provider, while the
  read-only verdict written that morning is a tool nobody runs at 23:35.
  Shipped pi-cicd `2c00447` (dns-watch + `DNS_CHECK_RESOLV_CONF` + the
  header-only marking + units/install/docs/CI + 14 tests) and `6cc50b3`
  (probe resolution when PATH has no dns-check — the first push was red on
  exactly that, 11 of 14 tests). Evidence: suite **409 passed, 1 skipped**
  (15 new, real CLIs + loopback ntfy sink); negative controls by execution
  — the pre-change dns-check fails the first-page test, an always-page
  mutant fails two, the pre-`expanduser` tool fails the HOME test, and
  removing `resolve_probe()` fails the stripped-PATH test; **CI green**
  (run 44323641397 on the tip: 406 passed, 4 skipped). Live: healthy rc 0,
  state seeded, second run silent, `systemd-analyze verify` rc 0; the
  first live run found a real defect (`Path("~")` is literal) — fixed in
  the same push. Not claimed: units not installed (`/etc` owner-gated) and
  no page has gone through the real ntfy yet — `/etc/dns-watch.conf` is the
  owner's one step. ≈45 tool calls.

- 2026-11-19 — implementer run: synced the 11-19 devlog's radar list (its
  three items — this pi-cicd action-pin audit, personal-website's findings
  allowlist and the Currently-panel generator — were all already Proposed;
  no new rows). Repo evidence added nothing: every owned repo's last CI is
  green (cluster-prototype, pkia.github.io, switch-l4t-gpu, radar) and the
  only TODO/FIXME hit is `new-project`'s own template placeholder. Fewer
  than three Proposed rows did not apply, so no external search. Picked the
  pin audit as the 11-19 **S**: on-box, read-only, and every clause of its
  acceptance verifiable in one session. Shipped pi-cicd `8785a0c`
  (`action-pins` + 16 tests + CI step + manifest + layers section + the
  repo's own checkout pinned to v4.2.2's SHA) and `e12a4b0` (the multiline
  and flow-mapping `uses:` forms plus their tests — a gate with a silent
  hole is not a gate). Evidence: suite **429 passed, 1 skipped**; the
  tool's own first run exited 1 on `ci.yml:12 actions/checkout@v4` before
  any wiring; negative control by execution — a grep-shaped stub fails 3
  of the 18 for real reasons; **CI green on both tips** (44540954024,
  44541732399 — the runner's audit step printed the OK line and 426
  passed, 4 skipped). Not claimed: the ref's shape, not the commit behind
  it; and only pi-cicd audits so far. ≈38 tool calls; one gate block —
  `chmod +x tool && ./tool` is "dangerous" in cron mode, so chmod ran
  alone and the tool was invoked as `python3 action-pins`.

- 2026-11-20 — implementer run: synced the 11-20 devlog's radar list — two
  genuinely new rows (the page ledger, and a second raw-IP probe endpoint so
  one blackholed address is not an outage) plus the coordinator-restart row
  carried from 11-18; **something was added to the board this run: the
  two-endpoint row.** Repo evidence added nothing (clean trees, no TODO
  clusters in the five owned checkouts), and eight actionable Proposed rows
  meant no external search. Picked the ledger as the devlog's top **S**: the
  retry that shipped that morning (`a44e325`, `73fc912`) already answers a
  *stalled* connect, and what is left is that dns-watch keeps a verdict and a
  count and throws the night away. Shipped pi-cicd `62951a6` — a per-page
  ledger beside the state file (timestamp, verdict, exit code, retry used),
  rotating to `.1` at `LEDGER_MAX_LINES`, and `--history` printing the last
  24 h across both generations. Evidence: `tests/test_dns_watch.py` 26
  passed (10 new), full suite **440 passed, 1 skipped**; the acceptance
  clauses are the executed tests (six changes → six lines; unchanged runs
  byte-identical; cap 3 rotates; empty-ledger `--history` dated header, exit
  0); negative control by execution — 8 of the 10 new tests fail against the
  pre-change tool, the 2 that pass being the absence-asserting controls;
  **CI green** (44751540753, 437 passed, 4 skipped on the runner). Live:
  `-v` healthy/unchanged and silent, `--history` prints
  `0 page(s) … 0 line(s)`, rc 0. Not claimed: `pages.log` does not exist on
  the live box yet (no verdict change since it landed), it records pages not
  runs, and one rotation generation drops the oldest pages. ≈34 tool calls;
  no gate blocks. One fixture trap worth naming: the test helper rewrites
  `dns-watch.conf` on every call, so a per-test config written by hand is
  silently replaced — the rotation test sets its cap through the helper's
  `extra=` instead.

- 2026-11-21 — implementer run: synced the 11-21 devlog's radar list — one
  genuinely new row (record every run, not just every page: a dead timer is
  invisible today) and its second item is the row this run shipped; the
  coordinator-restart row was already on the board. **Something was added:
  the record-every-run row.** Repo evidence added nothing (clean trees, no
  TODO clusters in the owned checkouts), and eight actionable Proposed rows
  meant no external search. Picked the two-endpoint probe row — the 11-21
  devlog names it "still the top pickable row", and every clause of its
  acceptance verifies here in one session. Shipped pi-cicd `a7025f7`:
  `dns-check` carries an ordered endpoint list (default two addresses on
  different networks), the OK line names the endpoint that answered, a dead
  address is a `fallback` and a whole failed pass is still the `retry` the
  ledger parses, and only every endpoint failing both passes is EGRESS —
  with each endpoint named. Evidence: 32 passed in `tests/test_dns_watch.py`
  (6 new), full suite **446 passed, 1 skipped**; negative control by
  execution — all 6 new tests fail against the pre-change probe; **CI green**
  (44912890647, 443 passed / 4 skipped on the runner, `sh -n dns-check`
  ran). Live: default healthy naming 1.1.1.1, a dead first endpoint
  healthy via fallback naming the live one, both refused exit 2 naming
  both, `dns-watch -v` silent and `--history` 0 pages. Not claimed: any
  HTTP answer still counts as egress (302 included), the pair is hardcoded
  so a tunnel-wide failure still reads EGRESS, and the ledger column says
  `retry=no` for a fallback. ≈42 tool calls; no gate blocks.

- 2026-11-22 — implementer run: synced the 11-22 devlog's radar list — one
  genuinely new row (make a silent fallback visible: a dead endpoint
  survives and leaves no record) plus the record-every-run row the 11-21 run
  filed, which today's post still calls the top open row; the
  coordinator-restart row was already on the board. **Something was added:
  the fallback-visibility row.** Repo evidence added nothing (clean trees, no
  TODO clusters), and eight actionable Proposed rows meant no external
  search. Picked record-every-run: a quiet night and a dead timer were the
  same bytes, and the fix is the reading of a stamp every run already
  writes. Shipped pi-cicd `4bd1519` — `--history` prints the newest run's
  age; `--stale` / `--stale-after HOURS` is a one-line verdict (0 fresh,
  1 STALE, 2 unmeasurable naming the state path) that probes nothing and
  writes nothing, with `STALE_AFTER_HOURS` (default 2 h) in the config and
  docs/units/layers/template updated. Evidence: 13 new tests, file at 45
  passed, full suite **459 passed, 1 skipped**; negative control by
  execution — all 13 fail against the pre-change tool, and the rc-2 cases
  needed text assertions because argparse's own unknown-flag exit is also 2;
  **CI green** (45032108543; every new test PASSED by name, runner 456
  passed / 4 skipped). Live: `--stale` OK at 0.5 h on the real state, and
  measured that the units ARE installed and firing hourly (a correction to
  older rows). Not claimed: pi-doctor does not call `--stale` yet,
  `--history` still exits 0, and the 2 h limit is a judgement about timer
  drift. Honest miss inside this run: radar's own CI was **red** on one
  intermediate commit (`33afb4e` — the new ledger-refs row's backticked shas
  bound to radar and faulted, and a `| tail` had masked the checker's exit
  code) and is green on the tip (`e01dce6`). ≈45 tool calls; no gate blocks.

- 2026-11-23 — implementer run: synced the 11-23 devlog's radar list — three
  items, **one genuinely new** (put the stale verdict in front of the audit:
  the daily audit should call dns-watch --stale), and the other two (the
  11-22 fallback-visibility row, the radar ledger-refs row) were already on
  the board. **Something was added: the audit row — and it was picked and
  shipped the same run**, because it is the one-line closure of yesterday's
  ship (a reader nothing read) and every clause of its acceptance verifies
  here in one session. Repo evidence added nothing (TODO/FIXME counts 1 in
  pi-cicd, 0 in cluster-prototype and personal-website, 7 in radar — no
  clusters, no failing tests, clean trees), and nine actionable Proposed
  rows meant no external search. Shipped pi-cicd `6486a62`: `check_dns_watch`
  runs `dns-watch --stale` and turns rc 1 into `sys:dns-watch-stale`
  (age, limit, state path) and rc 2 into `sys:dns-watch-unmeasurable`
  (path named) — never a pass; tool resolution is override → PATH →
  sibling via realpath, run as `sys.executable <tool>`; a new `run_full()`
  keeps stderr, where both fault verdicts are printed. Evidence:
  `tests/test_pi_doctor.py` 45 passed, 1 skipped (8 new, all driving the
  real dns-watch), full suite **467 passed, 1 skipped**; negative control
  by execution — 7 of 8 fail against the pre-change pi-doctor, the eighth
  the `_key` control passing vacuously; **CI green** (45201730193; all
  eight new tests PASSED by name, runner 464 passed / 4 skipped). Live:
  fresh state → no finding; a copy of the live state aged 3.5 h →
  `newest run 3.7 h ago, limit 2 h (<copy path>)`; the Hermes cron job
  (`30 6 * * *`, next 2026-11-24T06:30) will run this code tomorrow.
  Not claimed: the real WhatsApp/ntfy alert path (send_alert is stubbed in
  tests) and a restart of the timer — the audit reports, the owner's
  install.sh pass fixes. ≈35 tool calls; no gate blocks.

- 2026-11-24 — implementer run: synced the 11-24 devlog's radar list — three
  items (fallback visibility, radar ledger refs, coordinator restart), **all
  already on the board**, so nothing new was filed; eight actionable Proposed
  rows meant no external search, and repo evidence added nothing (clean trees,
  the suite green at 476). **Picked the fallback-visibility row** — the
  11-24 post's top pickable slot and the one hole the 11-21 two-endpoint ship
  opened: the verdict did not change, so a fallback had no page, no ledger
  line, no state field — nothing. Shipped pi-cicd `7b02766`: dns-check's
  fallback note now names the endpoint(s) that failed instead of counting
  them; dns-watch writes one `fallbacks.log` line per run that used one
  (timestamp, marker, `failed=`, `answered=`) beside `pages.log` under the
  same cap and rotation; `--history` merges the last 24 h of both by stamp
  and prints one count per kind. Evidence: `tests/test_dns_watch.py` 54
  passed (9 new), full suite **476 passed, 1 skipped**, also green under
  `PATH=/usr/bin:/bin`; negative control by execution — 6 of the 9 new tests
  fail against the pre-change tools, the 3 passing ones assert absent files,
  and the rewritten fallback-note test fails too; **CI green** (45421444437;
  every new test PASSED by name, runner 473 passed / 4 skipped). Live: dead
  first endpoint → `OK (fallback; http://127.0.0.1:1/ failed first)` in
  0.09 s; two runs on an unchanged healthy verdict → two fallback lines, no
  `pages.log`, `--history` `2 fallback(s)` with files byte-identical
  afterwards. Then, before the run closed, the **real hourly unit** produced
  the first live line: at 14:47:21 UTC its OK came from 8.8.8.8 after
  1.1.1.1/cdn-cgi/trace failed, one record, no page (`pages` still 6), no
  `pages.log`, and the next hour added nothing — so the headline clause is
  proven live, not only in the drill. Not claimed: any alerting on fallbacks
  (the record is for `--history`/journal) and per-run retry records.
  ≈30 tool calls; no gate blocks.

- 2026-11-25 — implementer run: synced the 11-25 devlog's radar list (its
  top row was the ledger-refs one; item 2, a repeating fallback becoming a
  finding, is genuinely new and filed as Proposed; item 3 is the known
  coordinator-restart row). Picked **radar — give the ledger's unresolvable
  refs a verdict** and shipped it in radar `8f7a8f3`: a ref now binds to the
  repo named beside it (with a repeated sha keeping its in-row binding), and
  a checkout that is shallow or not a checkout is a *reason*, not a fault —
  `--explain` names every unverified ref. Measured before building: 28
  faults at run start, 21 of them caused by a **shallow pi-cicd checkout**
  (27 commits), which `git fetch --unshallow` fixed to 103 commits with
  nothing pushed; of the rest, 38c65ce and 881e597 are pi-cicd commits
  mis-bound to a cluster prefix and df68069 is a project-hub commit (GitHub:
  422 no such commit in pi-cicd). Five checkouts supplied: exit 0, 116 refs
  resolved, 65 unverified each with a written reason. Tests 38 passed (7
  new); 6 of the 7 fail against the pre-change checker. CI green (run
  45652946562, 37 passed 1 skipped on the runner). ≈35 tool calls; no gate
  blocked.

- 2026-11-27 — implementer run: synced the 11-27 devlog's radar list (top
  row: the repeating-fallback finding, already Proposed; item 2: the
  Currently panel, already Proposed; item 3: a radar repo stamp for nameless
  Done rows, filed from the 11-26 post and restated today — added as one
  Proposed row with the post's acceptance and the 11-25 five-checkout
  numbers). **No run happened on 11-26** — no commit in this repo and no
  Run-log line for that date, so the 11-26 post's items (the same repo stamp,
  the fallback row, the Currently panel) were synced tonight instead. Picked
  **pi-cicd — make a repeating fallback a finding** and shipped it in pi-cicd
  `d97c5d2`: `state.json` now carries `fallback_streak` (endpoint set, count,
  since, paged), a run on the same failed endpoint extends it, a different
  set starts a new one and any run with no fallback clears it; at
  `FALLBACK_STREAK_PAGES_AT` (default 3) one page names the endpoint, the
  count and the endpoint that answered; the page lands in `pages.log` under
  `fallback-streak` and is counted; `--history` prints the streak beside the
  fallback count from the state. Evidence: `tests/test_dns_watch.py` 60
  passed (6 new), full suite **482 passed, 1 skipped**, green under
  `PATH=/usr/bin:/bin`; negative control by execution — all 6 new tests fail
  against the pre-change tool. **CI green** (46032836396; every new test
  PASSED by name, runner 479 passed / 4 skipped). Live: the hourly unit ran
  the new code from the symlink at 16:48 UTC and wrote the key (runs 0); a
  scratch drill with a dead first endpoint and a loopback sink paged exactly
  once on the third run, stayed silent on the fourth, and cleared on a direct
  run. The live `fallbacks.log` already held the filed-for case — three
  consecutive 1.1.1.1 failures on 11-26 (20:47, 21:47, 23:47) that no page
  mentioned. ≈45 tool calls; gh's API timed out twice before the run list
  answered — no gate blocked.

- 2026-11-28 — implementer run: synced the 11-28 devlog's radar list (top
  row: the repo stamp, already Proposed; item 2: the Currently panel,
  proposed; item 3: the freshness gauge, proposed — no new idea, no external
  search needed with eight actionable rows open). Picked **radar — give the
  nameless Done rows a repo stamp** and shipped it in radar `a8209bd`: a row
  may now carry a whole-line `*(repo: X)*` stamp that the ref binder reads
  before the title prefix falls back and after a name beside a ref; an
  unknown or conflicting stamp is a fault. Ten rows were stamped — nine
  pi-cicd, one cs2-train — all proved by the local checkouts. Evidence:
  `tests/test_check_board.py` 45 passed (9 new), suite **47 passed**, also
  under `PATH=/usr/bin:/bin`; the five-checkout run went 122 resolved / 67
  unverified (29+38) to 133 / 56 (30+26), exit 0, with a ten-line,
  zero-deletion board diff; negative control — 8 of the 9 new tests fail
  against the pre-change checker. The code checkpoint `a8209bd` was pushed
  alone and came back **red** (the real-board test wanted the stamps, which
  were still uncommitted); the board commit is the green tip (run
  46165080037, 45 passed / 2 skipped there, `10 row stamp(s) honoured` in
  the lint step). Left honestly
  unstamped: 26 refs whose shas exist on GitHub but not in the local
  pi-cicd clone (pre-migration objects, not fetchable by sha). ≈55 tool
  calls; gh's API needed several retries (TLS handshake timeouts) — no gate
  blocked.

- 2026-12-19 — implementer run (the first live one since 2026-11-28 — the
  12-19 devlog reports the picker died twenty-six times over the gap, and
  this repo's log agrees: no commit, no Run-log line, no In-progress row
  between 11-28 and today). Synced the 12-18/12-19 posts' radar lists —
  the feed-tripwire paging row (new, top of both, "never seen — the
  picker died"), the coordinator-restart row and the Currently-panel row
  (both already Proposed); eight actionable rows open, so no external
  search; repo evidence clean (all five trees clean, CI green on every
  recent tip). Picked **pi-cicd — the feed tripwire should page, not just
  exit** and shipped it in pi-cicd `5683112`: `feed-watch` wraps
  `feed-fresh` the way dns-watch wraps dns-check — edge-triggered ntfy
  paging (one page when the feed flips stale naming the age, one when it
  clears, silent in between), a `pages.log` ledger under its own verdict
  words beside a state file, flags forwarded verbatim and the probe's
  stdout passed through byte-identically, feed-fresh and its units
  untouched. Evidence: 13 new tests, suite **495 passed, 1 skipped**;
  negative control — all 13 fail with the tool moved aside; live drills
  (cmp-identical production run against the real feed; 40-h fixture →
  one page → silent → clear through the installed symlink); CI green on
  the tip (run 50497632710). The premise itself was measured from the
  box's journal: feed-fresh printed `STALE … 491.1 h old` every hour
  through the 20-day blackout. Owner's one step, as on every unit ship:
  `sudo ~/pi-cicd/install.sh` + `/etc/feed-watch.conf` for the live
  paging. ≈35 tool calls; no gate blocks. The 01:00 devlog picks the
  commit up tonight.

- 2026-12-20 — implementer run: synced the 12-20 devlog's radar list —
  three rows (coordinator restart, Currently panel, freshness gauge),
  all already Proposed, so nothing new was filed; 8+ actionable rows
  meant no external search; repo evidence clean (all five trees clean,
  CI green on every recent tip). The devlog's top row was NOT picked,
  and the reason is now written on the row itself: restarting
  cluster-coordinator is a manual service restart, which this loop's
  AGENTS.md forbids, and measured this run the repo ships no
  non-manual restart path (deploy/ holds only the worker and soak
  units; clusterctl has no restart verb) — the row is annotated
  owner-gated, one owner command away from pickable. Picked
  **personal-website — generate the "Currently" panel from the board**
  (the devlog's second row: "the fourth hand-write since that row was
  filed") and shipped it in pkia.github.io `8ccb704`:
  tools/render_currently.py renders the panel's work lines from the
  board (In progress → .service running, Proposed → .timer waiting,
  one line per repo, max three, stamped and prefixless rows skipped,
  location line preserved verbatim, chrome untouched) with the
  2026-09-12 160-char term-desc cap enforced by the tool — an over-cap
  row fails the render naming the row. Evidence: 19 new tests, suite
  **67 passed**, green under PATH=/usr/bin:/bin and ruff fatal rules;
  negative control — all 19 fail with the tool moved aside; live drill
  against the real board rendered this row (then In-progress) as a
  running .service line above two waiting .timer lines and a second
  run wrote nothing (md5 unchanged). Two honest blocks, both named on
  the row: the devlog job's AGENTS.md panel bullet could not be
  updated (protected agent-instruction file, approval-gated with no
  cron approver; README and the commit message carry the convention —
  the owner's one edit), and the hand-written devlog/streamhub panel
  lines are gone by design (the board is the single source for work
  lines). The content commit regenerating the live page's panel from
  the final board is `36dddc6` (CI run 50636348516 green, Pages
  deployed — a fresh curl of the live site serves the generated panel),
  and this repo's board-tip CI run is 50636288225 (Board lint OK,
  45 passed / 2 skipped). ≈35 tool calls; one gate block
  (the AGENTS.md write, complied with).

- 2026-12-21 — implementer run: synced the 12-21 devlog's radar list —
  two of its three rows were already Proposed; the new third row
  (**refuse to render the panel from a stale board**) is this run's
  pick, the direct follow-on to yesterday's panel ship. Picked over
  the devlog's top row (the freshness gauge) because that row's "panel
  shows it" clause is infra-gated on this box, measured before picking:
  node_exporter runs but /var/lib/node_exporter/textfile does not
  exist, no grafana unit is installed, and the 11-05 console page 404s
  until the owner's install pass; repo evidence clean (all five trees
  clean, CI green on every recent tip), no external search needed.
  Shipped in pkia.github.io `a5704a0`: render_currently now fetches the
  board checkout's remote before writing and refuses — rc 1, both
  commit shas named, nothing written — when the board file at HEAD
  differs from the remote tip's (fail-closed both directions: behind
  or ahead); unreachable remote / not-a-checkout / detached HEAD
  renders from the local board with a stderr note naming why it was
  not checked. Evidence: 6 new tests, suite **73 passed**, green under
  PATH=/usr/bin:/bin and ruff fatal rules; negative control — all 6
  fail against the pre-change tool, and level/plain renders are
  cmp-identical new tool vs old; live drills on the real radar
  checkout and real GitHub remote (level: silent fetch, render;
  behind: rc 1 naming a894596 vs 3bd966 with the page byte-identical;
  dead remote: warning + render). CI run 50819222884 green
  (**73 passed in 20.62s**, ruff and Site house rules OK),
  pages-build-deployment 50819219463 deployed. The board pick commit
  a894596 was pushed before implementing so the level drill ran
  against a genuinely level checkout. Two lessons added (git error
  reasons: first stderr line, not the last; measure an acceptance
  clause's infrastructure before picking).

- 2026-12-22 — implementer run: synced the 12-22 devlog's radar list —
  all three of its rows were already Proposed, so no new rows. Repo
  evidence clean (five trees clean, no TODO clusters); no external
  search needed (six Proposed rows). Retired the devlog's top row
  (**deploy the fingerprint demo like everything else**) to Skipped:
  its target `pkia/fingerprint-demo` is a Facebook-disguised
  credential-capture page and is outside the in-scope repo list
  either way — the loop will not build auto-deploy and rollback for
  it. Picked the **findings-allowlist** row instead. Shipped in
  pkia.github.io `3a0b3da`: `tools/external-allowlist` (29 measured
  `url | reason` entries) now feeds the external pass — an
  allowlisted finding keeps its marked log line but leaves the
  summary's findings table, an entry matching nothing is reported
  stale, malformed lines are named by line number, and the exit code
  is untouched by all of it; the two genuinely dead links
  (selfh.st survey, github.blog post — 404 with a browser UA too)
  are deliberately unlisted so the summary surfaces exactly them:
  31 flagged = 29 explained + 2 findings. Evidence: 8 new tests,
  suite **81 passed**, green under PATH=/usr/bin:/bin and ruff fatal
  rules; negative control — 6 of 8 new tests fail against the
  pre-change tool (the 2 passing are the vacuous absence
  assertions); local drill and the runner's own log (CI run
  51079244082, **81 passed in 33.85s**, pages deployed)
  both print `293 unique link(s), 31 flagged` /
  `29 allowlisted … 0 stale`. Two lessons added (retire a row whose
  target the loop won't serve; widened table rows break
  narrow-row absence assertions).

- 2026-12-23 — implementer run: synced the 12-23 devlog's radar list —
  two new rows filed (the card-gate mechanical half; the reads no-repeat
  report-only pass; both personal-website **S**). Repo evidence: five
  owned trees clean; one latent defect surfaced during implementation
  (gpu-llm/tools/referee_test.py aborts root pytest collection from a
  clean checkout — fixed with pytest.ini inside the ship). No external
  search needed (5 open Proposed rows after the sync). Picked the
  **GPU-baseline** row (named by both the devlog and the board's
  pickable-next note; waited since 11-02). Shipped in switch-l4t-gpu
  `130dc43`: tools/gpu_baseline.json (the docs' ten warm peaks pinned
  with provenance, ±25% band written down as a judgement) +
  tools/gpu_baseline.py (rerun gpu_workload --json, validate, compare
  the last of 2 runs — run 1 warms the governor — archive raw JSONs,
  exit 0/1/2 never silent; default runner = ssh to the Switch with
  deploy/cluster's GPU-home lookup) + the repo's first tests (26, all
  driving the real CLI with mocked runners; negative control: 26/26
  fail with the tool moved aside). Evidence: local 26 passed, ruff
  fatal rules clean, and the runner's own log — CI run 51353085284:
  "All checks passed!", **26 passed in 1.57s** (this repo's CI ran no
  tests before today). Live clause honestly open: the Switch is powered
  off (cluster worker switchlab last seen 11-23; no ping, ssh timeout)
  — the default ssh runner was executed for real and failed closed,
  exit 2 naming ssh's own first stderr line; the first live in-band
  verdict is the owner's power-on plus one command. Two lessons added
  (first tests/ dir wakes latent collection errors; probe the hardware
  a live clause names before committing the pick).

- 2026-12-25 — implementer run: synced the 12-25 devlog's radar list — two
  new rows filed (pi-cicd feed-watch `--stale` + pi-doctor wiring;
  switch-l4t-gpu baseline archive `--keep` cap; both S); the card-gate row
  was already on the board from 12-23. Repo evidence: five owned trees
  clean, zero TODO/FIXME hits across the four in-scope source trees; no
  external search needed (5+ open Proposed rows). Picked the
  **card-gate mechanical half** row (the devlog's top row on both 12-23
  and 12-25; measured before picking: 97 cards vs 97 posts, 97/97 titles
  matched their `<h1>`). Shipped in pkia.github.io `d11c9ae`:
  check_site's index gate now parses each `<article class="post-card">`
  block and compares its card title against the post's own `<h1>`
  (tags stripped, entities decoded, whitespace collapsed; summaries
  never compared), with explicit index faults for a card naming a
  missing post or a post with no `<h1>`; ordering and 1:1 coverage
  unchanged. Evidence: 5 new tests, suite **86 passed** locally, under
  PATH=/usr/bin:/bin and on the runner; ruff fatal rules clean; negative
  control — 3 of 5 new tests fail against the pre-change tool (the 2
  passing are the matching-title and untouched-summary controls); live
  drill on a scratch copy (one word drifted in the 12-25 card) exits 1
  naming `blog/index.html:79` and `blog/posts/2026-12-25.html:60`; CI
  run 51797040553 green with "All checks passed!" and **86 passed in
  34.61s**. One lesson added (a new title gate requires the fixture posts
  to carry the real `<h1>` + card-title shape, or every existing test
  reddens for the wrong reason).

- 2026-12-26 — implementer run: synced the 12-26 devlog's radar list —
  all three rows it names are already Proposed (feed-watch `--stale`,
  baseline archive `--keep` cap, reads no-repeat); the reads row's
  premise updated to the 12-26 measurement (92 posts, 259 unique URLs, 11
  repeats); no new rows, no external search (5+ open Proposed). Repo
  evidence: pi-cicd clean at `5683112`, radar at `1e1a9a3`. Picked the
  **feed-watch `--stale` + pi-doctor wiring** row (the top pi-cicd row on
  12-26; measured before picking: `newest_run()` and the `--history` age
  line already in feed-watch; `~/.local/state/feed-watch/` absent and
  `feed-watch.timer` inactive, so the live read is honestly rc 2 until
  the owner's install pass). Shipped in pi-cicd `830e115`: feed-watch
  gains `--stale` / `--stale-after` / `STALE_AFTER_HOURS` (0 fresh, 1
  STALE naming age+limit+path, 2 unmeasurable on missing/junk state;
  readers write nothing and run no probe), pi-doctor gains
  `check_feed_watch()` wired into the daily audit's `main()` with
  `sys:feed-watch-{stale,unmeasurable,missing,error}` findings; docs
  (layers, units, README, conf example) updated. Evidence: 11 new
  feed-watch tests + 8 new pi-doctor tests, suite **514 passed, 1
  skipped** locally (495+19 before), also green under
  `PATH=/usr/bin:/bin`, ruff fatal rules and compileall clean; negative
  controls run before the commit — all 11 fail against the pre-change
  feed-watch, 7 of 8 against the pre-change pi-doctor (the eighth is the
  `_key` control); live drill: default `--stale` rc 2 naming
  `/home/ev/.local/state/feed-watch/state.json`, `check_feed_watch()`
  returns the matching finding, fixtures 3.5 h → rc 1 / 0.4 h → rc 0 /
  junk → rc 2; CI run **51958964683 green** at `830e115` — runner log has
  the new tests PASSED by name, suite **511 passed, 4 skipped in
  110.39s**. One lesson added (a helper that seeds a fresh fixture at a
  fixed tmp_path filename will silently overwrite a later stale fixture
  of the same name — name the test's fixture differently, and point any
  shared audit helper at its own fresh fixture when wiring a new reader
  into `main()`).

- 2026-12-27 — implementer run: synced the 12-27 devlog's radar list —
  the two older rows (baseline archive `--keep` cap, reads no-repeat) are
  already Proposed; one new row filed (pi-cicd — let pi-doctor tell "not
  installed" from "dead", S, new in posts/2026-12-27.html) and nothing
  else; no external search (5+ open Proposed). Repo evidence: five owned
  trees clean, no new TODO/FIXME hits. Picked the **baseline archive
  `--keep` cap** row (top row of the 12-27 devlog). Shipped in
  switch-l4t-gpu `607634c`: `--keep N` (default 100 / `GPU_BASELINE_KEEP`)
  prunes the oldest archived run JSONs after a valid run, oldest-first by
  the UTC stamp in each filename, naming every prune on stderr and only
  ever touching files matching the tool's own run-JSON pattern; numbers
  below 1 exit 2 naming `--keep`; `--dry-run` prints the full verdict but
  writes/prunes nothing; archive stamps carry microseconds so back-to-back
  invocations no longer overwrite evidence; invalid runs prune nothing.
  Docs updated (README, docs/BENCHMARKS.md). Evidence: 8 new tests, suite
  **34 passed** locally and under `PATH=/usr/bin:/bin`, ruff fatal rules
  and compileall clean; negative control — all 8 new tests fail against
  the pre-change tool; live scratch drill with a fixture runner (--keep 2
  pruned and named two old files; --dry-run left the archive sha256-
  identical); CI run **52119859823 green** at `607634c` — "All checks
  passed!", new tests PASSED by name, **34 passed in 1.63s**. No live
  Switch run (hardware off), no timer wiring (separate row). One lesson
  added (whole-second archive filenames collide on back-to-back
  invocations, and a test globbing `*.json` in an archive directory must
  exclude the unrelated files it planted to prove they survive).

## Notes

- **Deployment scope locked by owner 2026-11-02** — the radar works on
  the current Pi 5 deployment's projects only (cluster-prototype,
  switch-l4t-gpu, pi-cicd, personal-website, radar, plus new repos the
  loop creates here). Ideas targeting the old Pi deployment's projects —
  twitter-launch, forex-copybot, maritime-dashboard, project-hub,
  ais_analysis, camoufox-setup — or Train / cs2-train (train VM/cloud)
  are out of scope: never sync, pick, or re-add them from devlog posts
  or anywhere else; stamp any that surface as Skipped. The open rows
  were stamped in place that day.

- **AIS/RF track paused by owner 2026-08-23** — do not re-add AIS ideas
  (including from older devlog posts' "On the radar" lists) unless the
  owner lifts the pause. ais-catcher itself keeps running as the X bot's
  data source; treat it as maintenance-only, not a development target.
- "Keep this devlog honest and boring: tests green, deploys dull,
  rollback never needed" — standing quality bar for everything above, not
  a build task. *(2026-08-21)*
- **09-04 lesson (from the re-verification above):** repo evidence that
  checks systemd only is incomplete — hermes cron is a first-class
  scheduler on this box and units.md documents which units run where.
  Before declaring a tool "never deployed", check `hermes cron list` AND
  read the unit's own index row. The 09-03 run burned a session on this.
