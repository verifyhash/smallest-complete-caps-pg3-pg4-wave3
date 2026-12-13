# New Upper Bounds on the Smallest Complete Caps $t_2(4, 31)$ and $t_2(3, q)$ in Projective Spaces $\mathrm{PG}(4, 31)$ and $\mathrm{PG}(3, q)$ ($q \in \{73, 103, 107\}$)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25144839.svg)](https://doi.org/10.5281/zenodo.25144839)

Explicit, machine-verified complete $n$-caps in finite projective spaces $\mathrm{PG}(N, q)$ that tighten four published upper bounds on the minimum complete-cap size $t_2(N, q)$ for $(N, q) \in \{(4, 31), (3, 73), (3, 103), (3, 107)\}$.

## Main Results

A **$k$-cap** in $\mathrm{PG}(N, q)$ is a set $K$ of $k$ projective points, no three of which are collinear. A cap $K$ is **complete** if it is not properly contained in any $(k+1)$-cap, equivalently if every external point $x \in \mathrm{PG}(N, q) \setminus K$ lies on at least one secant line spanned by two distinct points of $K$. The minimum size of a complete cap in $\mathrm{PG}(N, q)$ is denoted $t_2(N, q)$.

Every explicit point set below establishes a strict improvement over the corresponding smallest-known published upper bounds in Tables 2 and 4 of Bartoli, Davydov, Kreshchuk, Marcugini, and Pambianco (`arXiv:1610.09656`, Section 1; companion journal article *Ars Combinatoria* **147** (2019), 87–96). Specifically, every $\mathrm{PG}(3, q)$ entry below tightens a bold-font record in Table 2 (improving earlier bounds from Davydov–Faina–Marcugini–Pambianco, *J. Geometry* **94**, 2009, and Platoni, *J. Algebra Appl.* **13**, 2014), while the $\mathrm{PG}(4, 31)$ entry tightens the smallest-known bound in Table 4 (part of the range $17 \le q \in L_4$ surpassing earlier constructions such as Faina–Pasticci–Schmidt, *Ars Combinatoria* **105**, 2012):

| Space | $|\mathrm{PG}(N, q)|$ | Prior Upper Bound | **New Upper Bound** | **Delta** | Prior Record Source | Explicit Witness |
|---|---:|---:|---:|---:|---|---|
| `PG(4, 31)` | 954,305 | 695 | **694** | **-1** | BDKMP 2016 Table 4 (arXiv:1610.09656) | [`caps/pg4_q31_k694.txt`](caps/pg4_q31_k694.txt) |
| `PG(3, 73)` | 394,420 | 282 | **281** | **-1** | BDKMP 2016 Table 2 (arXiv:1610.09656) | [`caps/pg3_q73_k281.txt`](caps/pg3_q73_k281.txt) |
| `PG(3, 103)` | 1,103,440 | 422 | **417** | **-5** | BDKMP 2016 Table 2 (arXiv:1610.09656) | [`caps/pg3_q103_k417.txt`](caps/pg3_q103_k417.txt) |
| `PG(3, 107)` | 1,236,600 | 437 | **435** | **-2** | BDKMP 2016 Table 2 (arXiv:1610.09656) | [`caps/pg3_q107_k435.txt`](caps/pg3_q107_k435.txt) |

### Theorem (New Constructive Upper Bounds on $t_2(4, 31)$ and $t_2(3, q)$)

Explicit coordinate sets in [`caps/`](caps/) establish:

$$t_2(4, 31) \le 694, \qquad t_2(3, 73) \le 281, \qquad t_2(3, 103) \le 417, \qquad t_2(3, 107) \le 435.$$

Each bound is constructive and verified exhaustively over the entire projective space $\mathrm{PG}(N, q)$. These four spaces are disjoint from the ten earlier improvements in VerifyHash Release `135` (`(4, 17), (4, 19), (4, 23), (3, 61), (3, 71)`, `10.5281/zenodo.25141804`) and VerifyHash Release `136` (`(4, 29), (3, 79), (3, 83), (3, 97), (3, 101)`, `10.5281/zenodo.25142426`).

## Coding-Theoretic Corollaries (Quasi-Perfect Linear Codes with $d = 4$, $r = 2$)

Viewing the $n$ normalized projective representatives of a complete $n$-cap $K \subset \mathrm{PG}(N, q)$ as the columns of an $(N+1) \times n$ parity-check matrix $H$ over $\mathbb{F}_q$:

1. **Full redundancy:** Completeness implies $\langle K \rangle = \mathrm{PG}(N, q)$, so $\operatorname{rank}_{\mathbb{F}_q}(H) = N + 1$ and $\mathcal{C} = \ker(H)$ is a $q$-ary linear $[n, n - N - 1, d]_q$ code (Almost MDS for $N = 3$).
2. **Minimum distance $d(\mathcal{C}) = 4$:** No three columns of $H$ are linearly dependent ($d \ge 4$), and every witness contains an explicit pair of intersecting secant lines yielding a weight-4 codeword in $\ker(H)$ ($d = 4$).
3. **Covering radius $r(\mathcal{C}) = 2$ (quasi-perfect):** Every nonzero syndrome in $\mathbb{F}_q^{N+1}$ is either a scalar multiple of a column of $H$ (weight 1) or a linear combination of two columns of $H$ (weight 2), attaining the sphere-packing lower bound $r(\mathcal{C}) = \lfloor (d-1)/2 \rfloor + 1 = 2$ (see Cohen–Karpovsky–Mattson–Schatz, *IEEE Trans. Inform. Theory* **31**, 1985).
4. **Covering density $\mu(\mathcal{C})$:** Following Cohen, Lobstein, and Sloane (*IEEE Trans. Inform. Theory* **32**, 1986), the covering density is

$$\mu(\mathcal{C}) = \frac{1}{q^{N+1}} \sum_{i=0}^{2} (q-1)^i \binom{n}{i} = \frac{1 + n(q-1) + \binom{n}{2}(q-1)^2}{q^{N+1}}.$$

All four complete caps reduce the covering density $\mu(\mathcal{C})$ relative to the corresponding prior record cap sizes:

| Space | Linear Code $[n, k, d]_q$ | Covering Radius $r$ | Prior $\mu(\mathcal{C})$* | **New $\mu(\mathcal{C})$** | Min Secant Mult. | Max Secant Mult. | Mean Secant Mult. |
|---|---|---:|---:|---:|---:|---:|---:|
| `PG(4, 31)` | `[694, 689, 4]_31` | `2` | `7.582109` | **`7.560291`** | `1` | `23` | `7.565` |
| `PG(3, 73)` | `[281, 277, 4]_73` | `2` | `7.233391` | **`7.182092`** | `1` | `20` | `7.186` |
| `PG(3, 103)` | `[417, 413, 4]_103` | `2` | `8.211760` | **`8.018097`** | `1` | `23` | `8.021` |
| `PG(3, 107)` | `[435, 431, 4]_107` | `2` | `8.166451` | **`8.091788`** | `1` | `23` | `8.094` |

*Note: `Prior μ(C)` is computed directly from the corresponding prior upper-bound cap size $n$ via the covering-density formula above.*

## Witness Format

Each file in [`caps/`](caps/) stores one canonical projective representative per line as $N+1$ space-separated integers in $\{0, 1, \dots, q-1\}$, normalized so that the first nonzero coordinate equals $1$, sorted in lexicographic order. Metadata, exact algebraic invariants, and SHA-256 digests are indexed in [`caps/index.json`](caps/index.json).

## Independent Verification

Run the standalone zero-dependency Python 3 verifier:

```bash
sha256sum -c SHA256SUMS
python3 verify_caps.py
```

For every witness in `caps/index.json`, `verify_caps.py` independently checks:
- File SHA-256 integrity, cardinality $n$, and canonical projective normalization over $\mathbb{F}_q$.
- Full projective span $\operatorname{rank}_{\mathbb{F}_q}(H) = N + 1$ by exact Gaussian elimination over $\mathbb{F}_q$.
- Exact cap property (no 3 collinear points) by enumerating all $\binom{n}{2}(q-1)$ non-endpoint points on all secant lines of $K$.
- Exact completeness over all $|\mathrm{PG}(N, q)| - n$ external points and exact secant-multiplicity / covering-density invariants.
- Exact minimum distance $d = 4$ via an explicit weight-4 codeword in $\ker(H)$.
- Two fail-closed mutation controls: deleting the last point must violate completeness, and substituting a collinear point on a secant must violate the cap property.

## References

1. D. Bartoli, A. A. Davydov, A. A. Kreshchuk, S. Marcugini, F. Pambianco, *"Tables, bounds and graphics of the smallest known sizes of complete caps in the spaces $\mathrm{PG}(3,q)$ and $\mathrm{PG}(4,q)$"*, `arXiv:1610.09656` [math.CO] (2016); companion journal article *"New upper bounds on the smallest size of a complete cap in the spaces $\mathrm{PG}(3,q)$ and $\mathrm{PG}(4,q)$"*, *Ars Combinatoria* **147** (2019), 87–96.
2. A. A. Davydov, G. Faina, S. Marcugini, F. Pambianco, *"On sizes of complete caps in projective spaces $\mathrm{PG}(n,q)$ and arcs in planes $\mathrm{PG}(2,q)$"*, *Journal of Geometry* **94** (2009), 31–58.
3. G. Faina, F. Pasticci, L. Schmidt, *"Small complete caps in Galois spaces"*, *Ars Combinatoria* **105** (2012), 299–303.
4. I. Platoni, *"Complete caps in $\mathrm{AG}(3,q)$ from elliptic curves"*, *Journal of Algebra and Its Applications* **13** (2014), 1450050.
5. G. D. Cohen, M. G. Karpovsky, H. F. Mattson Jr., J. R. Schatz, *"Covering radius — survey and recent results"*, *IEEE Transactions on Information Theory* **31** (1985), 328–343.
6. G. D. Cohen, A. C. Lobstein, N. J. A. Sloane, *"Further results on the covering radius of codes"*, *IEEE Transactions on Information Theory* **32** (1986), 680–694.
