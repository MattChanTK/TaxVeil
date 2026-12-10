# Code overview

How it is built and where to change things. File-by-file detail in `docs/code/`. Keep updated when files change.

## BlindQuote (blind term life quote)
Shopper encrypts 8 scaled health inputs; the insurer applies secret weights on the ciphertext and adds a zero-sum mask; the shopper decrypts and sums blocks. Keyless server: no rotation, relinearization or public key shipped.
- `fhe/common.hpp`: CKKS params (ring 2^16, depth 1, 50/60 bits, batch 32), mask generator, the kernel `run_circuit`.
- `fhe/keygen.cpp`, `encrypt.cpp`, `decrypt.cpp`: shopper side. `fhe/server.cpp`: insurer side (`--cpu` or Niobium trace + `fhetch_sim`). Binaries are named `blindquote_<program>`.
- `insurer/weights.txt`: synthetic weights, 3 terms x 8. Read only by `fhe/server.cpp`.
- `blindquote/schema.py` (inputs, scaling), `shopper.py` (pack, block sums, premiums), `insurer.py` (weights file, mask mirror), `reference.py` (plain formula), `twin.py` (exact slot program), `synthetic.py` (invented applicants), `driver.py` (end-to-end run, sizes, timings, gate).
- `run.sh [--cpu|--sim]`, `run_test.sh [--cpu|--sim]`; need `NIOBIUM_CLIENT_DIR`. Fast tests: `tests/test_blindquote.py` (unittest, pytest-compatible).
