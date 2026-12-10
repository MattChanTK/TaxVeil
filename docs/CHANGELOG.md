# Changelog

Newest first. Each entry: date, what was built, decisions, lessons, commit hashes. Older entries: `docs/changelog/`.

## 2026-12-10 Rename internal taxveil names to blindquote
- Binaries `taxveil_<program>` -> `blindquote_<program>` (CMake targets, usage strings, driver.py). C++ namespace `taxveil` -> `blindquote`.
- AGENTS.md title and one-liner now BlindQuote; kit.env KIT_PROJECT="blindquote".
- Kept KIT_PROTECTED_CHECKOUT on the old folder: check.sh refuses to run in the protected checkout, so pointing it at this clone would block checks here.

## 2026-12-10 BlindQuote keyless kernel
- Pivot from TaxVeil to BlindQuote: blind term life quote. Shopper encrypts 8 scaled health inputs packed [x|x|x|0x8]; insurer multiplies by secret weights [w10|w20|w30|0x8] and adds a fresh zero-sum mask; shopper decrypts and sums each block of 8 to get eta per term, then premium = coverage/1000 * exp(eta)/12.
- Keyless server: no rotation, relin or public key shipped; server refuses to start with sk.bin in its home.
- Params: CKKS ring 2^16, depth 1, 50/60 bits, batch 32 (no fallback needed).
- Gate: --cpu and --sim (FHETCH trace, 41 instructions, fhetch_sim replay) both within $0.0001 of the twin at $2M coverage on 8 synthetic applicants + all-min/all-max.
- Lesson: OpenFHE `EvalAdd(ct, Plaintext&)` needs a non-const Plaintext; mask encoded at scale degree 2 to match the product.
- Weights are synthetic, hand-set, not any insurer's rates. Tests are unittest (pytest-compatible): pytest is not installed locally.

## 2026-11-27 Repo started from dev-kit
- Kit tools and doc layout added.
