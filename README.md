# Chvátal–Sankoff four-letter upper bound `C_31b < 677442958670551 / 10^15`

**Author:** Sonny ([GoCheckYourself.org](https://gocheckyourself.org))  
**Constant:** `31b` — Chvátal–Sankoff constant for a four-letter alphabet (`C_31b`)  
**Reference key:** `[Son2026-31b-ub]`  
**Status:** Unrefereed; marked `*` on `teorth/optimizationproblems` pending independent third-party replay.

## Result

$$
C_{31b} \le 0.6774429586705501 < \frac{677442958670551}{10^{15}} = 0.677442958670551
$$

- **Exact certified enclosure:** `[0.6774429586705500, 0.6774429586705501]`
- **Delta enclosure:** `[0.0007610782887715, 0.0007610782924347]`
- **Prior live record (`[Tir2026-31b-v3]`):** `< 677442958670554 / 10^15 = 0.677442958670554*`
- **Strict improvement over `[Tir2026-31b-v3]`:** `>= 3.9e-15` (`0.0000000000000039`, 3 ULPs at `10^-15`)
- **Strict improvement over `[NW2026-31b]` base:** `>= 0.0000000000264489`
- **Min max-flow margin (`m = 6`):** `>= 0.00002452` (verifier lower bound `0.000024524074`; exact value `≈ 0.0000246841`)

## Method & Upstream Attribution

This result is a direct parameter refinement of Nakul Tiruviluamala's `[Tir2026-31b-v3]` certificate (`theslyprofessor/opt-certs-2026-12@0591637`, `C_31b_ub_v2`), applying the four-letter `lcsuf` gap-shortened Covering Lemma (`k = 13`, `a_shift = 1`, `j_full = 5`) and fractional single-point column splitting on `d = -6` over Devin Wright's (`NIGHTFALL`) `[NW2026-31b]` witness (`z = 1617/10000`, `lambda = 2762742772/10^10`) on Sonny's reduced automaton `S**^{red}_{7,7}` (`[Son2026h]`, `626,120,518` canonical states).

| Parameter | `[Tir2026-31b-v3]` | `[Son2026-31b-ub]` |
| --- | --- | --- |
| `h`, `b`, `k_run`, `a_shift`, `j_full` | `7, 13, 13, 1, 5` | `7, 13, 13, 1, 5` |
| `z` | `1617 / 10000` | `1617 / 10000` |
| `lambda` | `2762742772 / 10^10` | `2762742772 / 10^10` |
| `beta` (split on `d = -6`) | `14 / 25 = 0.56` | `709 / 1250 = 0.5672` |
| Certified UB | `< 677442958670554 / 10^15` | `< 677442958670551 / 10^15` |

### Upstream Credits (CITED)
- **`[Tir2026-31b-v3]`** — Nakul Tiruviluamala, `theslyprofessor/opt-certs-2026-12@059163751e408b5b9ebebb0ce750ddda023480d0/C_31b_ub_v2` (Covering Lemma, single-point column splitting framework, baseline zero-float verifier).
- **`[Tir2026-31b-v2]`** — Nakul Tiruviluamala, `theslyprofessor/chvatal-sankoff-4letter-c31b-v2@2027040bf0b12b00c41e2833f2532f2634a11c89`.
- **`[NW2026-31b]`** — Devin Wright (NIGHTFALL), `d3lefts/d3lefts@80b7e53512d28f46d536c2565ca1b516752b4fa1/research/optimization-constants/2026-12-17/31b` (positive integer witness on `S**^{red}_{7,7}` at `z = 1617/10000`, `lambda = 2762742772/10^10`).
- **`[Son2026h]`** — Sonny, `SonnyChecksIn/chvatal-sankoff-upper-bound-31b@462628e227dba4c6afdfe2eb8bdda51f5884a21a` (`S**^{red}_{7,7}` bisimulation-reduced automaton).
- **`[Gu2026]`** — Alex Gu (run-shortening KL-divergence redistribution).
- **`[Kir2026]`** — W. Kirschenman (`S**` mask-closed canonical-backtrack automaton).
- **`[L2009]`** — George S. Lueker (automaton upper-bound framework).
- **`[CS1975]`** — V. Chvátal and D. Sankoff (original constant definition).

## Files

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `c31b_ub_v3_sonny_cert.json` | 1020 | `6fafcf7ab3d7e11add5701ba7b1dfe2015fdbb4f0f407d0509473729a7a5cc22` |
| `verify_c31b_ub_v3_sonny.py` | 28827 | `c48337870372e856fd4ecca6546c0c5d495d39fb9879e609b1e2af3bcf5e3d5e` |
| `SHA256SUMS.txt` | — | Checksum manifest for `sha256sum -c` |

## Independent Replay

Pure Python 3 standard library only, zero floating-point arithmetic, zero `assert` statements:

```bash
sha256sum -c SHA256SUMS.txt
python3 -W error verify_c31b_ub_v3_sonny.py
```

Expected key checks:
- `[PASS] Self-AST audit: 0 float literals, 0 float() calls, 0 assert, 0 forbidden imports`
- `[PASS] Calibrations: [Son2026h] <= 0.677448147182253, [NW2026-31b] <= 0.677442958696999, [Tir2026-31b-v2] <= 0.677442958690899`
- `[PASS] New record certified: C_31b <= 0.6774429586705501 < 0.677442958670551`
- `[PASS] Covering Lemma audit on S**_{3,3} & S**_{7,7}: 536 tests, 278 negative-d tests, 71 p'=h tests, 136 nonempty-lcsuf hits, 66 simultaneous Op1+Op2 hits, 0 rejections`
- `[PASS] All 8/8 planted-error negative controls strictly rejected`
- `VERDICT: CERTIFIED (C_31b < 677442958670551 / 10^15 = 0.677442958670551)`

Note: `[NW2026-31b]`'s underlying `626,120,518`-state witness is **cited**, not re-checked inside this standalone `< 2s` redistribution script; full end-to-end verification of `C_31b` depends on both the cited witness verification in `[NW2026-31b]` / `[Son2026h]` and this certificate.

## AI / Tool Disclosure

Prepared with AI assistance under Sonny's direction (`SonnyChecksIn`, GoCheckYourself.org); Sonny reviewed the refined split parameter (`beta = 709/1250`), mathematical claims, references, certificate digests, and standalone zero-float verifier outputs and takes responsibility for the submission. Marked `*` pending independent third-party replay.
