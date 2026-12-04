# Branch Policy (`test` / `dev` / `main`)

**Decision recorded:** [#47](https://github.com/saayam-for-all/spatial/issues/47) (2026-11-10)  
**Last updated:** 2026-12-04  
**Team Lead (merge to `dev` / `main`):** `@Tanmay-Godse`  
**Canonical repo file:** [`docs/BRANCHES.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/BRANCHES.md)

---

## Branch Roles

| Branch | Role | Who writes | Who merges |
| --- | --- | --- | --- |
| **`test`** | **Default working branch.** Day-to-day integration line for ongoing Spatial work. | Engineers (`fix/SP-…`, `feature/SP-…`, `docs/SP-…`, `ci/SP-…`) | Peer review; Team Lead approval for P0 |
| **`dev`** | Stabilized integration line promoted from `test` when a batch is ready. | Team Lead | Team Lead only |
| **`main`** | Release / protected line. | Team Lead | Team Lead only |

---

## Engineer Workflow

1. Sync `test`:
   ```bash
   git fetch origin && git switch test && git pull
   ```
2. Create a scoped branch: `fix/SP-…`, `feature/SP-…`, `docs/SP-…`, or `ci/SP-…`.
3. Run the hermetic unit test suite locally:
   ```bash
   python -m pytest -v -m "not integration"
   ```
4. Open a Pull Request targeting **`test`** (do not open routine PRs into `dev` or `main` unless requested by the Team Lead).
5. Ensure `Spatial CI` is green and obtain peer review (plus Team Lead approval for P0 changes).

---

## Team Lead Promotion Checklist (`test` → `dev` / `dev` → `main`)

- [ ] P0 fixes included (secrets, data integrity, and related)
- [ ] Verify no commits on `dev` are missing from `test` before promoting
- [ ] Full unit suite green locally and in `Spatial CI` (`python -m pytest -v -m "not integration"`)
- [ ] [`docs/DEPLOYMENT_FACTS.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/DEPLOYMENT_FACTS.md) accurate for live deploy targets
- [ ] Wiki updated if branch roles or active Lambdas changed
- [ ] Team notified which commits landed on `dev` / `main`
