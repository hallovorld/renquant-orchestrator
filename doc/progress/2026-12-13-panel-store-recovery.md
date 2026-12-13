# Panel refresh and training store recovery

On 2026-12-13 the scheduled refresh failed on DV and AES. Neither was
served. See the Form 25 and DV delisting links in the exclusion registry.
The Dec 11 snapshot had a separate fault: 146 of the remaining 290 names
were stale in the umbrella store, even though the base-data checkout had
newer bars. The refresh checked returned frames from the loader default,
but panel construction read <repo-dir>/data/ohlcv.

Pass that directory to the existing base-data LocalStore. Keep zero stale
tolerance, the served watchlist and the promotion rules unchanged.

## Verification

* Run pytest -q tests/test_retrain_ohlcv_coverage.py (80 passed).
* In a private clone of the data, seed newer bars from the base-data cache
  and run retrain_alpha158_fund with the pinned config, no sentiment drop,
  expected session 2026-12-11 and separate staged scorer/calibrator paths.
  The initial run used explicit exclusions; replaying the guard with the
  new registry alone produced identical tier lists, 0 stale/missing/future.
* The existing integrity filter retained 288 names. Panel and calibrator
  covered 734677 rows. All 43 historical recipes matched. When relocating
  the corpus, preserve original calibrator bytes: rewriting absolute paths
  changes their hashes. Verify against the existing manifest (43/43).

## Deployment

After review and integration tests, pin the merged orchestrator in the
umbrella and rerun staging against the actual store. Check the panel inputs
on disk, then require strict walk-forward, regime and signal-quality checks.
Do not reset inactivity state or promote a candidate as part of this fix.
Rollback by restoring the prior orchestrator pin; preserve the served pair.
