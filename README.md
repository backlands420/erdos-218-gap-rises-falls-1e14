# Erdős Problem #218: rises, ties and falls of consecutive prime gaps up to 10^14

With d_n = p_{n+1} − p_n, count the n with p_n ≤ x for which d_{n+1} > d_n (G), = d_n (E) and < d_n (L). Finite data only; it says nothing about the densities.

| x | π(x) | G (rises) | E (ties) | L (falls) | G − L |
|---|---|---|---|---|---|
| 10^10 | 455,052,511 | 222,124,702 | 10,801,518 | 222,126,291 | -1,589 |
| 10^11 | 4,118,054,813 | 2,014,206,205 | 89,648,445 | 2,014,200,163 | +6,042 |
| 10^12 | 37,607,912,018 | 18,425,853,409 | 756,279,950 | 18,425,778,659 | +74,750 |
| 10^13 | 346,065,536,839 | 169,797,802,340 | 6,470,105,925 | 169,797,628,574 | +173,766 |
| 10^14 | 3,204,941,750,802 | 1,574,468,898,382 | 56,004,962,289 | 1,574,467,890,131 | +1,008,251 |

Largest tie with p_n ≤ 10^14: d_n = d_{n+1} = 390, first at p_n = 26,923,643,849,563 (there are two ties of size 390 up to 10^14).
E(10^14) = 56,004,962,289 equals the number of 3-term windows of consecutive primes in arithmetic progression in our separate #141 census, made with a different program.

## Method and checks

- `code/pg3f.cpp` (primesieve 12.0 and AVX-512) makes one pass over the primes in 10,000 chunks of 10^10 (plus
  the next chunk, needed for triples at 10^14). `code/cmp.py` was used to check that on [0, 3·10^9] its output is
  identical to that of the programs behind our 10^13 tables. The 10^10 to 10^13 rows are reproduced exactly, and
  π(10^14) = 3,204,941,750,802.
- **Blind reviewer** (separate Claude instance, verdict CORRECT, programs in `check_reviewer/`): audited the chunk
  boundaries; recomputed 79 chunks with its own segmented sieve, no primesieve (all c and t files byte-identical);
  checked chunks 0 to 10000 for internal consistency; rebuilt the totals with its own combiner.
- **Second session** (before publishing): checked that G + E + L = π(x) at 10^13 and 10^14, that the 10^13 row equals our earlier table, and that E(10^14) equals the k=3 window count of our #141 census.
- Not checked: the other chunks (about 99 %) were not re-sieved.

Raw chunk files: `chunks_gap14.tar.xz` (76 MB, not in the repository), SHA-256 7d442a0f0a06d8bd5f0bf31d7c7f0af85f0b68e7035f5d190a23429925a57117.

Tools: Claude Sonnet (Anthropic, via Claude Code) wrote and ran the programs. No human check is claimed.
