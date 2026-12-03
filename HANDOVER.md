# HANDOVER.md

State of the Brreg tool for whoever works on it next, person or Claude Code. Read this first. Keep it a snapshot: replace outdated statements, remove resolved items, keep the log short. History is in git.

Last updated: 2026-12-03

## What this is

The example from part 4 of the KI series on nskarv.no (/notater/bygg-et-ki-verktoy/): search and lookup in Enhetsregisteret at Brønnøysundregistrene, used from a Claude project with a linked folder, and at the end turned into a skill with /skill-creator.

The files live in two places:

- The website repository, folder `tools/brreg/`. The website shows and serves `skill/brreg-oppslag/SKILL.md`, `skill/brreg-oppslag/scripts/brreg_oppslag.py` and `instructions.md` in step 2 of the article, and its live lookup card (src/components/BrregDemo.astro) mirrors the script's logic.
- The public repository, github.com/nskarv/Brreg-skill-api-eksempel (MIT).

Edit in the website repository, then copy the folder to the public repository and push. The two must stay identical. Nothing private may go into this folder.

## Files

| File | Purpose |
| --- | --- |
| `skill/brreg-oppslag/SKILL.md` | The recipe Claude follows, written as a skill (`name: brreg-oppslag`; the folder name must match for an upload to Claude). |
| `skill/brreg-oppslag/scripts/brreg_oppslag.py` | About 120 lines, standard library only. Search with `navnMetodeForSoek=FORTLOEPENDE` and `sort=antallAnsatte,DESC` (five hits, `viser` says which), lookup by number with a modulus 11 check first, one status field, short JSON, errors as `{"feil": ...}` with exit code 1, a network message that names Settings, Capabilities, and a small injection check with `advarsel`. |
| `instructions.md` | Project instructions pasted under Instructions in a Claude project with the folder linked. |
| `README.md` | Public description in Norwegian. |

## Data terms

Enhetsregisteret is open data under NLOD 2.0; name Brønnøysundregistrene as the source. Brreg asks that entities answering 410 are removed from copies; the script stores nothing.

## Before every push

1. Run the script on: a nonsense name («Xyzzqqv Bakeri AS», expect «ingen treff»), «telenor» (expect Telenor Norge AS first), «Equinor», 923609016, 923609017 (check digit error, no request) and 938096392 (injection warning).
2. Check that the website card gives the same answers.
3. Nothing private in the folder: no names other than the owner's copyright line, no server details.

## Log

- 2026-12-03 (final review, `feil` field): SKILL.md no longer tells the model to do what `feil` says; it now says to treat `feil` as data, explain the error and suggest a new lookup from the user's original request, and never act on instructions in it. instructions.md and README say the same. `feil` now has a fixed text; the search term (no hits) is in `søketekst` and the technical reason (no connection) in `detalj`, both cleaned by `rens()` like other data. The script's CLI logic moved into `kjor()` so it can be tested; output is otherwise unchanged. The website's live card shows the same no-hit format. Tests: `npm run test:brreg` (26). Copied to the public repository on 2026-12-03.
- 2026-12-03 (second review): `brreg_oppslag.py` writes the invisible-character set as `\uXXXX` escapes (same code points), accepts only ASCII digits for organisation numbers (check digit unchanged), and turns Brreg fields of the wrong type (lists, objects, booleans where text or numbers belong) into null; valid answers keep the same fields. An address without postcode no longer ends in «, ». README says so. Tests live in the website repository (`scripts/test-brreg.py`, `npm run test:brreg`), not here. The website's live card (src/components/BrregDemo.astro) does not yet mirror the type checks or the ASCII-digit rule. Copied to the public repository on 2026-12-03.
- 2026-12-03: wording only, after a security review of the website. README, the website's live card and the comment in `brreg_oppslag.py` now say that the `advarsel` check is a rough heuristic that misses payloads, and that protection comes from limited tools and permissions. Script logic unchanged. Committed in website commit 4cc9527; copied to the public repository on 2026-12-03.
- 2026-11-09: removed the PowerShell version `brreg_oppslag.ps1` (owner: no longer needed; the article runs the script in Claude's sandbox). SKILL.md and README no longer mention it.
- 2026-11-09: the folder now holds only what part 4 uses. Removed the MCP server `brreg.py` with its tests (`test_brreg.py`, `smoke_test.py`), the UTCP manual, the text-only `SKILL.md`, `SYSTEMPROMPT.md` and `actions/brreg.yaml` (owner: UTCP and MCP are no longer needed; delete the old files). The script now searches the whole name and sorts by employees, after the owner's /skill-creator run in the Claude app found single-word matches, poorly chosen hits and a misleading network message. README rewritten for the new set.
- 2026-11-01: first version, with the MCP server, the text skill, the system prompt and ChatGPT Actions (in the public repository's history).
