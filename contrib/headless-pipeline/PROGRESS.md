# Progress log

Running log of work on the headless pipeline project and related upstream
fixes. Kept here rather than in the top-level `claude.md` because that file
is instructions/architecture reference, not a log — this is meant to be
something Isaac can read back later to pick up where he left off, or lift
from directly when reporting progress to the lab.

Each entry: what prompted it, what was actually done, current status, and
what's still open. Status is marked explicitly (done / not done / open
question) so nothing gets misread as finished when it isn't.

---

## 2026-08-01 — Performance investigation

**Prompted by:** running `working_data_pipeline/1-SVD_FIDanalysis_1-5.py`
from the laptop against data on the server was taking a very long time, and
the question of whether that's a concern for the future headless design
(files dropped on a network share).

**What we found:** Traced the file I/O in the script. The k-retry denoising
loop itself never touches disk — it's pure in-RAM CPU work. Network I/O is
limited to one read (`fid.csv`) and up to three writes per acquisition
folder, all outside that loop.

Real numbers from an actual run (8 parent folders):
- Root **and** output folders on the server, script run from the laptop: **~8 hours**
- Same run, input copied locally and output folder local: **~1–3 hours**

That gap doesn't come from bulk transfer speed — reading one small CSV isn't
slow. It comes from **per-folder round-trip latency**: each folder does
several separate open/stat/write/close operations, and on a network
share those round trips are individually expensive. Multiplied across every
acquisition folder in the run, they add up to hours, not a one-time hit at
the start.

**Implication for the headless daemon (not built yet):** it should stage
each day's folder to local disk, process entirely locally, then sync
`processed/` back to the network share as one bulk copy — turning many small
network operations into one or two big ones.

**Decision:** implement the already-scoped SVD k-retry hoisting fix (below)
before starting headless work, since it's likely a second, independent
source of the slowdown and was already next in line.

**Status:** investigation complete. Architecture note carried forward for
whenever the headless daemon's I/O strategy gets designed — no code written
for it yet.

---

## 2026-08-01/02 — SVD k-retry hoisting fix

**The problem:** In `working_data_pipeline/1-SVD_FIDanalysis_1-5.py`, both
`process_single_folder` and `process_multiple_folders` retry denoising at
decreasing `k` (e.g. 4, 3, 2, 1) until a quality check passes. Each retry
recomputed a full SVD from scratch, even though the input matrix doesn't
change between retries — only the truncation rank does.

**What changed** (one file, `working_data_pipeline/1-SVD_FIDanalysis_1-5.py`,
84 lines added / 46 removed):

1. `denoise_fid()` gained an optional `first_svd` argument. When provided,
   the first internal iteration reuses a cached, larger SVD (sliced down to
   the current `k`) instead of recomputing it. A `.copy()` was required on
   the slice — a numpy view would otherwise let the next iteration's in-place
   scaling silently corrupt the cached decomposition. That risk was caught
   before writing any code, not found afterward.
2. A new shared helper, `denoise_with_k_search()`, replaced the two
   hand-duplicated retry loops that used to live separately inside
   `process_single_folder` and `process_multiple_folders`. It builds the
   Hankel matrix and computes the SVD **once**, at the starting `k`, then
   retries by slicing that result.
3. Both call sites now call the shared helper. No other logic in either
   function changed — CSV writing, the adaptive k-learning warm-start, GUI
   callbacks, and plotting all still happen exactly where they did before.
4. One cosmetic-only change: two slightly different warning strings (printed
   when `k` drops below 1) were unified into one wording. Console log text
   only — doesn't touch any CSV, plot, or returned value.

**Why it should be numerically identical, not just faster:** SVD components
are ordered by size, and that ordering doesn't depend on how many components
you originally asked for — the top 2 of a rank-4 decomposition are the same
as a fresh rank-2 decomposition. Hoisting the computation out of the retry
loop is a reuse of exact results, not an approximation.

**Status: implemented, compiles, NOT YET VALIDATED against real data.**
The plan was to run the real test acquisition (see reference below) through
both the pre-fix and post-fix code and numerically diff the outputs, plus
compare the `[TIMING]` print statements already in the file. That
comparison has not been run yet — it's the next concrete step before this
touches anything beyond a sandbox test.

Change lives uncommitted on branch `add-headless-pipeline`. Per
`CONTRIBUTING.md`, `working_data_pipeline/` is a protected path — this will
need Dr. TomHon's review once opened as a PR, with the before/after
numeric comparison included as the verification note.

**Real data used for testing:** `~/sambashare/ALL Raw Data/2026-06-30_LeukemiaCells-U937/30/260630-093013 7degCarbon-Cells (PYR3_1)/1/fid.csv`

---

## Open — missed phase adjustment on last processed batch

**Status: unresolved, unrelated to the SVD fix above.**

Isaac flagged that the last processed batch (living on the server, in the
"processed data" section) was run without the intended phase adjustment.
Still need to establish:
- Whether this is the `phase_corr_angle` parameter into Stage 1 (defaults to
  `10` per `claude.md`'s "fixed value by design" note), or a separate manual
  step done outside the automated scripts.
- What specifically was skipped or set wrong.

Once that's known, next question is scope: does only Stage 1 need
re-running for that batch, or do downstream stages (peak extraction,
kinetic fit) need to be redone too, since they consume Stage 1's output.

---

## Where to pick up next

1. Run the before/after numeric validation of the SVD hoisting fix on the
   real test folder above; capture `[TIMING]` output for a speed comparison.
2. Resolve the missed-phase-adjustment question and figure out what actually
   needs reprocessing.
3. Resume headless pipeline design — in particular the local-staging I/O
   strategy noted above — once the SVD fix is validated.
