# Gargantua engine fork

This branch line is Godot Engine plus a small, deliberate set of changes that give AI agents better control of the engine and editor. The product, tests and planning live in the separate private Gargantua/GodotLab repository. Godot is MIT-licensed (see `LICENSE.txt`, `COPYRIGHT.txt`). "Godot" is a trademark of the Godot Foundation, and this fork is not an official Godot release.

## Branches

| Branch | Purpose |
| --- | --- |
| `gargantua/main` | Upstream stable tag (currently `4.7.2-stable`) plus accepted Gargantua patches, kept linear |
| `gargantua/patch/<gap-id>-<slug>` | One engine change per branch, from `gargantua/main`, merged by pull request (e.g. `gargantua/patch/G02-node-unique-id`) |
| `gargantua/exp/<slug>` | Throwaway experiments. Never merged as-is |
| `master`, `4.x` | Untouched mirrors of upstream |

Release tags: `gargantua-<godot version>-g<N>`, e.g. `gargantua-4.7.2-g1`.

## Rules for a patch

1. It starts from a gap in the product repo's `data/Gap-Register.md`, with a stock-Godot reproducer.
2. Search godot-proposals and open upstream PRs first. Prefer GDExtension or the GodotLab plugin when they're enough.
3. Include a doctest regression test where practical. Run `--test` and the product's contract lanes on stock and patched builds (roadmap X05–X07).
4. Keep the diff small and isolated so it rebases cleanly onto the next upstream tag.
5. Changes that are generally useful get offered upstream from the creator's personal fork, written and submitted by a human with AI assistance disclosed, per Godot's contribution rules.

## Moving to a new upstream release

```powershell
git fetch upstream --tags
git switch gargantua/main
git rebase --onto <new-stable-tag> <old-stable-tag>
```

`rerere` is enabled, so a conflict you've resolved once is resolved again automatically. Rebuild, run tests, tag, push with `--force-with-lease`, and record what changed in the product repo.

## Build (Windows)

From this folder, using the shared workspace Python environment:

```powershell
..\.venv\Scripts\python.exe -m SCons platform=windows target=editor tests=yes d3d12=no angle=no
.\bin\godot.windows.editor.x86_64.console.exe --test
```

AccessKit stays **enabled** here (unlike the upstream-contribution build), because editor accessibility is part of how agents drive the UI.
