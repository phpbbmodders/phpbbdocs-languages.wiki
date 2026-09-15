# Labels

This page describes the labels used on [Issues](../../issues) in this repository. It doesn't cover Discussions — those aren't labeled the same way, and general questions/feature requests/ideas belong there instead of Issues.

## Type labels

What kind of issue this is.

| Label | Purpose |
|-------|---------|
| ![bug](https://img.shields.io/badge/bug-D73A4A) | Something isn't working |
| ![enhancement](https://img.shields.io/badge/enhancement-A2EEEF) | New feature or improvement |
| ![documentation](https://img.shields.io/badge/documentation-0075CA) | Documentation changes |
| ![dependencies](https://img.shields.io/badge/dependencies-0366D6) | Dependency updates |
| ![security](https://img.shields.io/badge/security-B60205) | Security-related issue/change |
| ![performance](https://img.shields.io/badge/performance-5319E7) | Performance improvement/problem |
| ![refactor](https://img.shields.io/badge/refactor-7057FF) | Internal code restructuring |
| ![testing](https://img.shields.io/badge/testing-1D76DB) | Tests or test infrastructure |
| ![maintenance](https://img.shields.io/badge/maintenance-C5DEF5) | General project maintenance |
| ![breaking-change](https://img.shields.io/badge/breaking--change-B60205) | Backward-incompatible change |
| ![accessibility](https://img.shields.io/badge/accessibility-F143AB) | Accessibility-related issue or improvement |
| ![Infrastructure](https://img.shields.io/badge/Infrastructure-9FF0B0) | Larger structural or tooling work (the label's own description is just "Major Stuff" — use it for anything bigger than a routine fix that affects the project as a whole, e.g. the translation pipeline itself rather than one language's content) |

## Translation-specific labels

These cover the actual content of the PO catalogs — what's wrong or missing in a given language's translation.

| Label | Purpose |
|-------|---------|
| ![translation](https://img.shields.io/badge/translation-1E90FF) | A translation content issue — wording, mistranslation, or anything about how something was translated |
| ![incomplete-translation](https://img.shields.io/badge/incomplete--translation-FBCA04) | A genuine gap: content untranslated or missing compared to the English source |
| ![terminology](https://img.shields.io/badge/terminology-5B21B6) | Wording that has drifted from the real phpBB language pack for that language (phpBB's own UI/software translations are the source of truth for terms like "Private Message" or "Moderator", not the docs translator's own word choice) |

Use `translation` for a wording/quality problem in existing translated text, and `incomplete-translation` for text that simply isn't translated yet. An issue can carry both if it's unclear which applies, or if fixing it means both filling a gap and getting the wording right.

## `lang:*` labels

One label per language this repository has (or is building) a translation for, all sharing the same light-green color:

![lang:da](https://img.shields.io/badge/lang:da-C2E0C6) ![lang:de](https://img.shields.io/badge/lang:de-C2E0C6) ![lang:fr](https://img.shields.io/badge/lang:fr-C2E0C6) ![lang:it](https://img.shields.io/badge/lang:it-C2E0C6) ![lang:pt-br](https://img.shields.io/badge/lang:pt--br-C2E0C6) ![lang:de-x-sie](https://img.shields.io/badge/lang:de--x--sie-C2E0C6) …and one for every other phpBB language pack code this repo tracks.

These use phpBB's own language pack codes, not arbitrary abbreviations — check phpBB's own language pack list if you're unsure of a code.

Labels always use hyphens (`lang:de-x-sie`), even for the one language whose on-disk directory in this repo uses an underscore instead (`de_x_sie/`) — that's a naming quirk of this repo's directory layout, not something the label follows. When in doubt, match the label list, not the directory name.

Every issue about a specific language's translation should carry the matching `lang:*` label, in addition to whatever type/translation label describes the problem itself. An issue that's about the pipeline or tooling in general, not any one language, doesn't need a `lang:*` label at all.

## Triage / workflow labels

| Label | Purpose |
|-------|---------|
| ![needs-discussion](https://img.shields.io/badge/needs--discussion-D4C5F9) | Decision/design needs discussion before implementation |
| ![good first issue](https://img.shields.io/badge/good_first_issue-7057FF) | Good for a new contributor |
| ![help wanted](https://img.shields.io/badge/help_wanted-008672) | Outside contribution would help |
| ![duplicate](https://img.shields.io/badge/duplicate-CFD3D7) | Already reported |
| ![invalid](https://img.shields.io/badge/invalid-E4E669) | Not actionable/valid |
| ![wontfix](https://img.shields.io/badge/wontfix-FFFFFF) | Intentionally won't be addressed |

## Notes

- Questions, general feature ideas, and open-ended discussion belong in [Discussions](../../discussions), not Issues — so there's no `question` label here.
- Priority/status labels (`priority: high`, `status: in progress`, etc.) are intentionally not used; keep status conversation in the issue's comments instead.
- Label swatches on this page are generated via [shields.io](https://shields.io) and match each label's actual GitHub color — if a label's color changes, regenerate its badge URL to match rather than letting this page drift out of sync.
