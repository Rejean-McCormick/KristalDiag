# C3 — Independent qualification handoff

The independent examiner remains 1.0.0-alpha.4, targeting Framework 10.0.0-draft.3.1 and its pinned v9/v10 contracts. Run `python kristaldiag.py list`; then `python kristaldiag.py conform PATH_TO_TARGET --profile V9-State-Reader --control-dir NEW_EVIDENCE_DIRECTORY --json` or choose the applicable documented v10 profile. Never use `--allow-exec` unless explicitly required and authorized. Keep reports and verify their scope.

For strict v11, run the Framework's `tools/v11/qualify_batch_local.py` or individual native reference checks. They are not independent KristalDiag tests; do not assign a v11 independent PASS. Distinguish technical, lexical, factual, use-specific and publication outcomes; unchecked dimensions remain unknown. Existing independent contracts and qualification gates are unchanged. Conversation C1/C2/C3 numbers do not rename historical trust gates.
