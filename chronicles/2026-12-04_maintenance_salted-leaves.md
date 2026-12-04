# Maintenance · 2026-12-04 · Salted leaves in the minter and verifier

Maintenance, not research: no seat, no round, no verdict. From the finding that a κ binds but hides only what cannot be guessed: a reader that publishes a bundle's object and edge addresses lets anyone reopen an edge (two published ends, one of seventeen relations, the asserter) or a small fact by search.

**1. A keyed salt in `tools/kappa_evidence.mjs`**, byte-identical to its Python twin in `kappa_evidence_mage/bundle.py` and `verify_bundle.py` (SCHEMA.md, "Salted leaves"). Every object but the root carries key 42 → 16 bytes; every edge's metadata begins with 16 bytes; the root's field 8 carries `salted: 1` and `salt: "hmac-sha256/lane/1"`. The salt is HMAC-SHA256(lane key, the leaf without its salt)[:16], the lane key HMAC-SHA256(master key, `"kappa-salt/1/lane" 0x00 lane`), the master key 32 random bytes kept outside every repository (`~/.kappa/salt.key`, or `KAPPA_SALT_KEY_FILE`), made on the first salted mint. So the same content under the same key mints the same root, and without the key a salt cannot be told from random bytes. On by default for `Bundle` and `mint()`; `KAPPA_SALT=0` mints the old unsalted shape.

**2. Verify fails closed.** A root that declares salt fails on any object without a 16-byte salt, any edge without one, or a salt used twice; an object carrying key 42 under a root that does not declare salt fails. A verifier holding the key also reports, never as a failure, whether every salt re-derives. A root without the flag verifies exactly as before, so every bundle already sealed is untouched.

**3. Not the harness's other salt.** `saltSecret` salts the witness draw (the Gap, harness-gap/1 field 5); it never salted the leaves. The two now share a word and nothing else.

**Checked.** `node tools/check.mjs`: all 64 gates pass with the salt on. A Python-minted salted bundle verifies here with every salt re-derived, and a bundle minted here verifies under the Python verifier the same way; a mint here repeated under the same key gives the same root; `KAPPA_SALT=0` gives the unsalted shape. `dist/default-harness` regenerated with `tools/make_default.mjs`.

**Not done.** The bundles already in `examples/` and `evocations/` stay unsalted; their bytes are in this repository, so there is nothing to hide.
