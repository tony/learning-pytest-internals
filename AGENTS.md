# AGENTS.md

Personal, closed-license notes for learning pytest's internals — fixtures,
hooks, and plugin architecture — through a written curriculum and one lesson
template. No chapter has been implemented yet.

Follow the conventions already in the tree, and keep a change scoped to what
was asked for.

## What is here

| Path | What it is |
| ---- | ---------- |
| `notes/progression.md` | The 6-chapter curriculum: what each chapter teaches, why, and its exercises. |
| `notes/lesson_template.py` | The lesson skeleton every future lesson copies. Its two doctests are the entire test suite today. |
| `src/chapter_N/` (not created yet) | Where lessons land once written, one directory per chapter; `testpaths` in `pyproject.toml` already points here. |
| `pyproject.toml` | Project metadata; pytest, Ruff, and ty configuration; dev dependencies. |
| `.github/workflows/tests.yml` | CI: the gates in [CONTRIBUTING.md](.github/CONTRIBUTING.md#the-gates). |

## Which policy applies

- Documentation, user-facing text, commit messages, docstrings, and source
  comments: [.github/WRITING.md](.github/WRITING.md)
- Environment, the gates, tests, and pull requests:
  [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md)

Each of those is the single home for its subject. Where a rule seems to be
stated twice, the file listed above is the one that governs.

## Change discipline

- Make the smallest coherent change that solves the verified problem; keep
  unrelated cleanup out of it.
- Reuse an existing file, helper, or test before adding a new one.
- Add a file only for a durable boundary, not a single-use helper.
- Every lesson demonstrates a pytest internal via `_pytest` introspection —
  `FixtureManager`, `FixtureRequest`, `hookimpl`, and similar — not only
  public-API usage. That is this repository's reason to exist.
- `src/` is reserved for future chapters. Run the root type check and the doctests as described in [CONTRIBUTING.md](.github/CONTRIBUTING.md#the-gates).

## Python typing

Give callers the most precise signature that covers supported behavior. Use
`object` for a parameter only when every value is valid or when the function
accepts unknown input for validation. Narrow unknown values before using them.
Reserve `Any` for an inherently dynamic interface where Python cannot express
the input contract. Explain the reason there and keep unchecked values out of
the rest of the API.

Before weakening a type, inspect real callers and try a precise alternative.
A union can describe known alternatives, a protocol can name the operations a
caller must provide, and a type parameter can preserve the relationship between
an input and its result. Try both a supported call and a plausible misuse with
ty. Check what downstream callers infer, whether the error is understandable,
and whether existing valid calls still work. Never widen a type, cast a value,
or suppress a diagnostic solely to make the checker pass.

## References

- Curriculum: [notes/progression.md](notes/progression.md)
- Lesson skeleton: [notes/lesson_template.py](notes/lesson_template.py)
- Upstream: [pytest documentation](https://docs.pytest.org/)
