<!-- SPDX-License-Identifier: MPL-2.0 -->
# ContrastFamilies.jl documentation

ContrastFamilies parses an R-style model formula against a column
whitelist, derives the contrasts that are actually tested, and sizes the
Benjamini-Hochberg family those tests form, so that a correction cannot be
run over the wrong *m*.

The package does no statistics. It says *which* tests form the family and
*how many* there are. Fitting the models and computing the p-values stays
with the caller.

```julia
using ContrastFamilies

f  = parse_formula("abundance ~ group + batch"; columns = names(df))
g  = contrasts(f, :group; levels = ["A", "B", "C", "D"], scheme = :pairwise)  # 6 contrasts
fam = bh_family(f, g; n_features = 1500)        # BHFamily(m = 9000 = 1500 × 6)
assert_family_size(fam, pvalues)                # throws FamilyMismatch unless length == 9000
print(derivation_report(f, g; n_features = 1500))
```

## Pages

- [API summary](api.md) — every exported name and what it does.
- [Grammar, injection boundary and refusals](grammar-and-refusals.md) —
  what the parser accepts, what it rejects, and what is deliberately out of
  scope in v1.

## Verification

- `julia --project -e 'using Pkg; Pkg.test()'` runs the unit tests.
- `CONTRASTFAMILIES_R_ORACLE=1` also compares 26 formulas against R's
  `terms()`, and the contrast counts against `contr.treatment` and `combn`
  for k = 2..8. CI runs both, on Julia 1.10 and 1.12.
- Machine-checked proofs (Agda) of the counting and canonical-form lemmas
  are planned. They are not yet in this repository, and nothing here
  claims otherwise.

## Licence

MPL-2.0. See `LICENSE` at the repository root.
