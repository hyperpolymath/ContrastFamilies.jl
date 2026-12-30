<!-- SPDX-License-Identifier: MPL-2.0 -->
# API summary

Every name exported by `src/ContrastFamilies.jl`, grouped as in the module.

## Errors

| Name | Meaning |
|---|---|
| `FormulaError` | The formula does not parse under the grammar and whitelist. |
| `UnsupportedInV1` | A construct deliberately out of scope in v1 (see [grammar and refusals](grammar-and-refusals.md)); refused, never silently dropped. |
| `FamilyMismatch` | A p-value vector whose length is not the family size `m`. |

## Parsing and canonical form

| Function | Purpose |
|---|---|
| `parse_formula(s; columns)` | Parse `~ + - * : ( ) 0 1 I(...)`. Every identifier must be in `columns`. Returns a `Formula`. |
| `to_string(f)` | Normalised spelling. Parsing it again gives an equal tree. |
| `expand_terms`, `canonical` | Term expansion as in R's `terms()`: `+`/`-` apply left to right, and the last intercept marker wins. The canonical form (`CanonicalFormula`) sorts terms by degree, then by name. |
| `ModelTerm`, `label`, `degree` | A single model term, its label and its degree. |
| `provenance_hash(f)` | SHA-256 of the formula **as written**, with whitespace ignored. `y ~ a + b` and `y ~ b + a` differ. |
| `equivalence_key(f)` | SHA-256 of the canonical form. It is equal for every presentation of the same model. |

## Contrasts and family size

| Function | Purpose |
|---|---|
| `contrasts(f, factor; levels, scheme, reference)` | `:treatment` gives k − 1 contrasts against an **explicit** reference. `:pairwise` gives k(k − 1)/2. Returns a `ContrastSet` of `Contrast`s. |
| `bh_family(f, sets...; n_features)` | A `BHFamily` with m = n_features × Σ\|contrasts\|, computed and overflow-checked internally. |
| `assert_family_size(fam, p)` | Refuses a p-value vector of any other length. |
| `derivation_report(f, sets...; n_features, format)` | A Markdown or JSON record of the whole derivation. |

The package proves nothing about the BH *procedure* itself. Its
non-negativity and step-down envelope belong to the statistics layer that
consumes a `BHFamily`.
