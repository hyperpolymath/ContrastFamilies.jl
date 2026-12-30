<!-- SPDX-License-Identifier: MPL-2.0 -->
# Grammar, injection boundary and refusals

## The injection boundary

The parser is the boundary. Nothing that leaves this package as R code is a
user string. It is `to_string` of a tree whose identifiers all come from
the caller's `columns` whitelist.

- The lexer accepts a closed character set. Quotes, backticks, `;`, `$`,
  `=`, `,`, `%`, brackets and every non-ASCII character are rejected, and
  that includes homoglyphs and zero-width characters.
- The only function call the grammar has is `I(...)`, and inside it only
  arithmetic is allowed. `system(...)`, `eval(...)`, `parse(...)` and
  `log(...)` cannot be written.
- R reserved words and `..N` are refused even if they appear in `columns`.

This is enforced by construction and checked by the test suite's injection
corpus. It is **not** a formal proof about the Julia code. The planned
whitelist-closure theorem holds for the Agda model of the grammar only,
and those proofs are not yet in this repository.

## Deliberately out of scope in v1

These constructs are refused with `UnsupportedInV1`, never silently
dropped:

- random effects `(1 | batch)`;
- `.` for "all remaining columns";
- `^` and `/` outside `I()`;
- `%in%`.
