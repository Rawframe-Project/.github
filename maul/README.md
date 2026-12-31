# Maul family files

The files every Maul library shares, kept here once.

- `files/` is copied into each library as it is: formatting and analysis settings, the CMake modules, the test harness, the checks in `tools/`, and `docs/internals/maul-conventions.md`, the family's rules.
- `renamed/` holds shared sources a library carries under its own prefixes, and under `LICENSES/` the license texts those that follow outside code need; `@P@`, `@PP@`, `@OPT@` and `@LIB@` become the library's API, macro and option prefixes and its name.
- `libraries.txt` names the libraries, their prefixes and the renamed files each uses.
- `removed.txt` lists files the family no longer shares; a library must not carry them.
- `physics-laws.md` lists what Maul2D and Maul3D are asked against physics, against other engines and in random worlds. It is not copied.

A change to a shared file is made here first, then each library takes it in its own pull request, from the workspace root:

```sh
python3 .github/maul/family_sync.py --write maul-window
python3 .github/maul/family_sync.py --check
```

A library's own check compares it with the release it pins rather than with this checkout, which may have moved past it: `--ref v0.0.58` reads the family files as that tag holds them. Modes come from git's index on both sides, so a script committed without its executable bit shows on Windows too.

`.github/workflows/maul-family.yml` checks every library on the repository standard against these files when they change and every night.
