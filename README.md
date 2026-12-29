# World-Office Website

Landing page for [world-office.graphwiz.ai](https://world-office.graphwiz.ai): the independent,
open-source document editing suite built in Rust ([World-Office on Codeberg](https://codeberg.org/World-Office)).

- Single-file static page (`index.html`): no build step
- Mirrors the mykovolt-landing pattern: nginx:alpine + Traefik labels, `traefik-web` network
- Brand assets from [World-Office-artwork](https://codeberg.org/World-Office/artwork) (deconstructivist geometric style: deep indigo, electric cyan, warm gold)

## Demo sandbox

Test page at `world-office.graphwiz.ai/demo/` (directory-mounted → git pull propagates live).

**Primary: our own Rust stack.** The World-Office Document Server (Rust, `wo-docserver` + the
`documenteditor-react` UI) is already deployed on **legion** at `editor.cloud.graphwiz.ai`
(integrated with ocis via WOPI, the production setup, deployed via
`/home/weiss/compose-cutover/docker-compose.yml`, image `worldoffice/documentserver:latest`,
rebuilt by `.github/workflows/build-docserver-image.yml` on the legion runner; editor UI
staged at `/home/weiss/editor-ui-b2c1c282`). All five editors (`/word/ /sheet/ /slide/
/pdf/ /diagram/`) auto-load the baked-in `demo.docx` via the docserver's own `/demo/info` +
`/demo/document` endpoints (DocumentStore.ts defaults: no ocis, no auth), `UserCanWrite:
true`. Typing is in-session only; a save would need a WOPI token/lock that the demo doc
never gets, so nothing persists. CSP `frame-ancestors 'self' cloud.graphwiz.ai` → the demo
page links out (`target=_blank`), no iframe.

**Reference: upstream OnlyOffice** engine at `world-office-demo.graphwiz.ai` (kept for
comparison, embedded in `/demo/`).
Visitors pick a **predefined document** (`demo/files/*.docx`, generated minimal OOXML; regen via
`python3 gen-demo-docx.py demo/files` pattern in git history) and type in it. **No upload, no login.**
The embedded editor comes from `world-office-demo.graphwiz.ai` (upstream OnlyOffice Document
Server, the engine the fork is based on; swap its image once codeberg publishes the fork's own).

Wiring: `document.url` points at the public site URL (passes the DS private-IP SSRF filter,
reachable via hairpin from the demo container, verified); save callbacks hit
`/wo-demo/callback` in `nginx-default.conf`, a JSON no-op (`{"error":0}`) so nothing persists.
Doc key = `<file>-<YYYY-MM-DD-HH>` → same-hour visitors co-edit live; the hourly purge
(recreates the DS container) wipes redis+cache, so the next visitor starts pristine.
The engine host is noindexed via `X-Robots-Tag` middleware; `EXAMPLE=true` was dropped
(the example service never starts in this image; supervisor shows `ds:example STOPPED`).

No-harm properties: container-local storage (docs vanish on `docker compose down`),
mem 3G / no swap, 2 CPUs, OOM score 500, traefik rate limit 50 rps avg / 100 burst,
JWT disabled (nothing to protect), example app pre-seeded with sample docs.

```bash
# on CI, from ~/git/wo-website
sudo docker compose -f demo/docker-compose.yml up -d
# reset the sandbox (wipes all demo documents)
sudo demo/purge.sh
```

Automatic purge: hourly root cron on CI (`15 * * * *`) runs `demo/purge.sh`,
recreating the container and wiping all demo content (~15 s outage at :15 each hour).

## Deploy

```bash
ssh weiss@195.90.216.159   # CI host (DNS world-office.graphwiz.ai → 195.90.216.159)
cd ~/git/wo-website
sudo docker compose config --quiet && sudo docker compose up -d
```

Traefik issues the Let's Encrypt certificate automatically on first HTTPS hit.

## The comparison demo at `/demo/` (rebuilt 2026-12-29)

`/demo/` is no longer a bare sandbox page: it is a side-by-side editor comparison rig.
Left: the OnlyOffice reference engine. Right: our own ribbon-leptos editor (207 controls,
the Leptos/wasm port of the OO ribbon), switchable to the compact word-dom editor
(35 controls). Both load the same document bytes (`demo.docx`, `Bericht.docx`,
`Notizen.docx`). A guided tour (`/demo/tour/`, 7 steps) walks Open → Format → Table →
Comment → Track changes → Collaboration → Export and names, per step, which editor drives
it and which ledger row and verdict it carries.

Every figure on the page is copied from a committed measurement artifact of the
World-Office repo (paths relative to `wo-test-harness/`), with the source path rendered
next to the number. None is invented, none is measured live in the browser:

| Figure (as served at `/demo/`) | Source artifact (`wo-test-harness/`) |
| --- | --- |
| `PARITY ribbon-leptos controls=207 ok=160 err=1 dead=0 nodispatch=0 gaps=0` | `census/ledger/complete-gate-logs/x15-parity.log` |
| `PARITY word-dom controls=35 ok=35 err=0 dead=0 nodispatch=0 gaps=0` | `census/ledger/complete-gate-logs/x15-parity.log` |
| `TOTAL gaps=4 across 6 editors` (the sweep ends rc 1 on purpose; a vacuous total is refused) | `census/ledger/complete-gate-results.json` · `census/ledger/COMPLETE-GATE.md` (FINDING 2) |
| Pixel match 97.0 % at 827×1064 (1553 px sampled, 2 regions masked, tolerance 40); X15 rerun on merged HEAD: 97.2 % | `census/ledger/complete-gate-logs/x11-ribbon.log` · `census/ledger/complete-gate-logs/x15-ribbon.log` · golden: `apps/web/apps/ribbon-leptos/gate/oosurface/oo-fullscreen-golden.png` |
| ODT keep-rate 57/94 (94 mutations measured, 57 survive the canonical ODT save→reboot, 37 lost, 0 session-state) | `census/census/census-odt-acts.json` (generated 2026-12-29T08:05:00.869Z) · `census/ledger/COMPLETE-GATE.md` |
| oosurface 10/10 tabs PASS, ribbon height [OO, WO] = [116, 116] on every tab | `census/ledger/complete-gate-logs/x15-oosurface-verdicts/verdict-<tab>.json` (10 files) · scorer: `apps/web/apps/ribbon-leptos/gate/oosurface/score-tab.sh` |
| Ledger 549 rows: L0 0 / L1 0 / L2 176 / L3 151 / L4 222 | `census/ledger/ledger.json` (generated 2026-12-29T11:17:10Z) · `census/ledger/LEDGER-REPORT.md` |
| Roundtrip 28/28 survived (commands 27/27), reproduced twice on the local merged-HEAD docserver; the staging converter :8086 loses the same legs (26/28), a deployment finding, not HEAD | `census/ledger/complete-gate-logs/x15-roundtrip-local1.log` + `x15-roundtrip-local2.log` · `census/ledger/ROUNDTRIP-GAPS.md` |

The page states WHICH OnlyOffice it compares against, by name, date and digest:

- Comparison basis: the golden capture `apps/web/apps/ribbon-leptos/gate/oosurface/oo.json`,
  `capturedAt 2026-11-27T22:47:41.960Z`, document `Bericht.docx`, locale `de-DE`,
  viewport 827×874. The WO side is captured with `gate/oosurface/capture.sh --tag
  demo827-de-DE` at the same width and locale.
- The two OO containers on the host do not share one image label: `nc-ooh-onlyoffice-1`
  runs `onlyoffice/documentserver` digest-pinned at `3ab6ebc7c605e5a32b7ae3ff19daed4925090245acc8100ce2230bd766c88212`,
  `oo-rig-ds` runs image ID `9f1f9ada40561752ba2597da8fe6e51fe7e09ba2b76cebdb4377ce004d88e5a3`
  (built 2026-07-22). Verified 2026-12-29 via `docker inspect`: the `9f1f9ada…` image's
  RepoDigests are exactly `3ab6ebc7…`, so both containers resolve to the same image bytes;
  the two LABELS differ, the bytes do not.
- The live pane embedded in the page loads its OO API from `world-office-demo.graphwiz.ai`,
  a separate deployment that is NOT digest-pinned to this page. At page creation
  (2026-12-29) its `api.js` md5 was `595e88012a6521aae3e12cbebe76eb9e`, different from the
  `oo-rig-ds` build (`17f19f7851343e7b7100294585071b7d`). A re-fetch later the same day
  returned `c35a0bb301cff0e148ca163e43ee71cf`: the live pane's build DRIFTS. That is
  exactly why the page presents the 2026-11-27 capture as the comparison basis and the
  live pane as look-only, never as evidence.

## What this demo does NOT prove

This project already had to withdraw a release that claimed "0 gaps" while the audit
measured 4 (`docs/release-v1.0.0-withdrawal-2026-12-29.md` in the World-Office repo). A
demo that hides the gaps and gets checked is worse than no demo. So, plainly:

1. **The suite is not gap-free.** The sweep's TOTAL is `gaps=4 across 6 editors`, every
   gap NAMED: `sheet-leptos Insert:cmd-insert-table` (insertTable),
   `presentation-leptos Home:cmd-format-painter` (formatPainter),
   `presentation-leptos Insert:cmd-insert-icons` (insertIcons),
   `visio-leptos View:cmd-toggle-editor-mode` (toggleEditorMode). The two editors shown on
   this page (ribbon-leptos, word-dom) are not among them; the suite is.
   Source: `census/ledger/complete-gate-logs/x15-parity.log` · `census/ledger/COMPLETE-GATE.md` (FINDING 2).
2. **It does not prove pixel parity.** 97.0 % (97.2 % on the rerun) is a sampled diff
   (1553 px, tolerance 40, 2 masked regions) against one golden at one width (827 px) in
   one locale (de-DE). It is not a proof that every render matches everywhere.
3. **The oosurface height finding is shown, not buried.** X11 measured a uniform +26 px
   ribbon inflation (WO 142 px vs OO 116 px), which made the gate 0/10 tabs. The X12
   box-model fix closed it and X15 re-measured [116, 116] on all 10 tabs. The finding
   stays on the page because the per-tab height rows are what killed it.
   Source: `census/ledger/COMPLETE-GATE.md` (CLOSURE oosurface.tenOfTen) ·
   `census/ledger/complete-gate-logs/x11-ribbon.log` · `x15-oosurface-verdicts/`.
4. **ODT persistence is lossy: 57/94.** 37 of 94 measured mutations are lost in the
   canonical ODT save→reboot. They survive only as NAMED structural L4 deferrals, counted
   from the committed ledger notes: math 11, embedded chart 8, tracked-changes 4,
   draw:frame (anchored objects, wrap/z-order) 2, run/paragraph auto-style props 7,
   block mapping 4, fields (hyperlink_rid → text:a) 1. Where the X33 discovery note said
   "4 draw:frame", the committed `ledger.json` measures 2; the page quotes the measurement,
   not the note. Source: `census/census/census-odt-acts.json` · `census/ledger/ledger.json`
   (L4 rows, evidence field) · `census/ledger/COMPLETE-GATE.md`.
5. **It does not prove the L4 deferrals are closed.** The ledger carries 222 L4 rows
   (L0 0 / L1 0 / L2 176 / L3 151 / L4 222), each a named, quoted deferral; the tour
   labels them per step (11 math · 8 chart · 4 tracked-changes · draw:frame).
   Source: `census/ledger/ledger.json` · `census/ledger/LEDGER-REPORT.md`.
6. **The comparison basis is a stale capture, and says so.** The OO golden is
   `capturedAt 2026-11-27` (32 days old at the 2026-12-29 bake, 33 by 2026-12-30, and
   counting). The page labels it as a capture and never presents it as live. The live OO
   containers run under two different image labels (digests above) and the embedded pane's
   build drifts (md5 above). No comparison against an unnamed OO version happens here.
7. **The prod editor deployment is older than everything measured here.** The deployed
   prod dist is `fa1d3a44` (builtAt 2026-12-26), which predates both flip carriers, so the
   three PROD-FLIP-STALE verdicts are the honest measurement, not a faked OK.
   Source: `census/ledger/COMPLETE-GATE.md` (FINDINGS 1, 6, PROD section).
8. **It proves nothing about persistence, auth, co-edit scale, or speed.** Typing is
   in-session only; a save would need a WOPI token/lock the demo docs never get, so
   nothing persists. There is no benchmark and no load test on this page.

Open deployment findings, recorded not silenced: `wo-worddom-deploy.timer` fails every
5 minutes since the `leptos-port` branch was deleted (re-point at `main` or retire; the
demo rig now stages its own builds, see `demo/ribbon-leptos/build-info.json`), and the
X33/X34 `demo/` edits went live at the origin by bind-mount before this README landed;
the `demo/` tree still carries uncommitted changes that belong to X33/X34's own commit.
