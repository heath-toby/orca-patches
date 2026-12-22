# orca-patches

Local Portage patches I run on top of upstream [GNOME/orca](https://gitlab.gnome.org/GNOME/orca) while they're pending upstream or kept personal.

These patches are deployed at `/etc/portage/patches/app-accessibility/orca/` and auto-applied on every `emerge app-accessibility/orca` (including live-9999).

## Patches

Applied in alphabetical order (Portage default):

### `braille-emphasis-signs.patch`

Adds `Use braille signs for formatting when supported (contracted braille only)` under braille indicators. When enabled and the active liblouis contraction table has an emphasis class for the attribute, bold/italic/underline text goes to liblouis as a typeform instead of getting the single dots-7/8 indicator. Falls back to the indicator when the table has no sign for the attribute (`louis.getTypeformForEmphClass()` returns 0). Contracted braille only — uncontracted text doesn't go through liblouis.

Upstream discussion: <https://gitlab.gnome.org/GNOME/orca/-/issues/758>

### `say-all-writer.patch`

Fixes Say All dying with `RecursionError` in LibreOffice Writer when the document contains thousands of unlaid-out paragraphs. The recursive `next_context`/`previous_context` chain blows the stack; this patch makes them iterative with a seen-set circular-chain guard. Also adds a `SayAllPresenter._stop_on_error` wrapper so an iterator exception resets SayAll state (focus_manager stays in `SAY_ALL` mode otherwise, and the app goes silent until a window switch). And adds per-word caret following via speechd word marks → document offsets (`_WordAlignment`), plus a soffice hook that nudges the caret into empty paragraphs during Say All so Writer lays them out.

### `braille-word-wrap.patch`

Fixes braille word wrap doing nothing with contracted braille enabled. The separator between contracted braille words is U+2800 BRAILLE PATTERN BLANK (category `So`), not matched by `\s` and matched by `\S`. The old `_compute_ranges` pattern `(^\s+|\S+\s*)` saw the whole contracted line as one unbroken word, fell into the subdivide-long-words branch, and cut mid-dot. New pattern matches both spaces and U+2800. Measured on 40-cell Mantis: 104-cell line went from ranges `[[0,40],[40,80],[80,104]]` to `[[0,38],[38,71]]`, zero mid-word splits over 337 wrapped lines.

## Validation

[![Validate patches](https://github.com/heath-toby/orca-patches/actions/workflows/validate.yml/badge.svg)](https://github.com/heath-toby/orca-patches/actions/workflows/validate.yml)

CI re-applies each patch against current GNOME/orca `master` on every push and daily at 03:00 UTC. A red badge means upstream has moved under a patch and it needs rebasing.

## Rebase workflow

```bash
# Set up a throwaway worktree on current upstream
git worktree add --detach /tmp/orca-rebase upstream-fresh

# Apply with --3way to get conflict markers in failing hunks
cd /tmp/orca-rebase
git apply --3way /etc/portage/patches/app-accessibility/orca/<name>.patch

# Fix conflicts, run tests, regenerate
python3 -m pytest tests/unit_tests/test_braille.py tests/unit_tests/test_say_all_presenter.py
git diff upstream-fresh HEAD > /etc/portage/patches/app-accessibility/orca/<name>.patch
```

Patches stack in alphabetical order; `braille-emphasis-signs` must apply before `braille-word-wrap` (both touch `braille.py`).
