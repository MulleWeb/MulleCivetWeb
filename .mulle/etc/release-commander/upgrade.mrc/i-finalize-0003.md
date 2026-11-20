> **⚠️ MANDATORY: Before executing this task, reread `AGENTS.md` (aka `AI-EXECUTION.md`) in this bundle directory. It contains the authoritative execution protocol.**

## Step 3/3 — Finalize and verify

Checks that no conflict markers remain and that the tracked tree is clean, then:

- creates tag `NEW_TAG` if set,
- pushes the branch (and tag) only if `PUSH=1`.

It does **not** run the full build/test. That is the global release gate (Stage 3),
which is where the upgrade is actually validated.

After a clean merge, tag the fork with its next release tag, e.g.
`NEW_TAG=v1.18 PUSH=1 PUSH_REMOTE=origin PUSH_BRANCH=master`, then bump
`CIVETWEB_TAG` in the `MulleCivetWeb` sourcetree config.

