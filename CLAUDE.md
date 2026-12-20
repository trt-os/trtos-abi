# trtos-abi
Syscall numbers, errno and constants; generates `trtos_abi.h`, `trtos_abi.js` and `docs/abi.md`. Part of trtos (a Unix-like OS inside Chromium), see https://github.com/trt-os/trtos-pages for the overview and the list of repos.
The project is entirely AI-written and AI-maintained. Code need only be clear to an AI session; don't overcomplicate it.

## Docs must never go stale
- A change is not finished until every doc it affects is updated, in the same commit. Docs of this repo: `docs/` (abi).
- If a doc disagrees with the code, work out which is wrong and fix it before building on either.
- Delete docs for things that no longer exist.
- `tools/check_docs.py` runs as a pre-commit hook. It can't judge prose, so verify that yourself. It is the same file in every repo.

## Rules
- Branches: `main` is finished work, `dev` is unfinished work; open a PR dev to main only when the checks pass.
- `docs/abi.md` is generated: edit `abi/syscalls.json`, then run `python3 tools/gen_abi.py`. Once released, never renumber.

## Commands
    git config core.hooksPath tools/hooks   # once per clone
    python3 tools/gen_abi.py            # regenerate docs/abi.md
    python3 tools/gen_abi.py --out DIR  # write trtos_abi.js and trtos_abi.h
