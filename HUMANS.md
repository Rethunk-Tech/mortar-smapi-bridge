# Mortar SMAPI Bridge runbook

How to build, test and install the mod. What it does: [README.md](README.md); rules for agents: [AGENTS.md](AGENTS.md).

## Build and test

Requires the .NET SDK 10 or later (output targets net6.0).

```sh
dotnet build -c Release   # fetches and sha256-verifies SMAPI 4.5.2's StardewModdingAPI.dll, SMAPI.Toolkit.CoreInterfaces.dll and 0Harmony.dll into lib/
dotnet test -c Release
```

The SMAPI version and its file hashes are pinned in `scripts/fetch-smapi.sh`, which the build runs when `lib/` is empty; a SMAPI bump changes them there.

`gate` from the repo root is the offline gate. `lefthook install` sets up the git hooks (needs `lefthook` and `gitleaks` on PATH): pre-commit scans staged changes for secrets, pre-push runs `gate`.

`MORTAR_BRIDGE_WRITE_FIXTURES=1` on `dotnet test` rewrites the GMCM JSON fixtures in `tests/MortarSmapiBridge.Tests/fixtures/` from the current serializers.

To use an existing install instead: `dotnet build -c Release -p:SmapiDll="/path/to/StardewModdingAPI.dll" -p:SmapiCoreInterfacesDll="/path/to/smapi-internal/SMAPI.Toolkit.CoreInterfaces.dll" -p:HarmonyDll="/path/to/smapi-internal/0Harmony.dll"`. The fetch is skipped iff all three HintPaths exist, so all three must be passed.

Install by copying `MortarSmapiBridge.dll` and `manifest.json` from `src/MortarSmapiBridge/bin/Release/net6.0/` into `Mods/MortarSmapiBridge/`. Releases ship that folder as `MortarSmapiBridge-<version>.zip` with a `.sha256`.

## Versioning and release

`<Version>` in `src/MortarSmapiBridge/MortarSmapiBridge.csproj` is the only place the version is written. It sets the assembly version and generates the shipped `manifest.json` from `manifest.template.json`. To release: write the notes under `## [Unreleased]` in `CHANGELOG.md`, then `rgit release vX.Y.Z`: it dates the changelog, bumps `<Version>`, gates, pushes and tags with the changelog section as the annotation. CI fails the release if the tag differs from `<Version>`, names the zip from it, and publishes the annotation as the release notes.

`MinimumApiVersion` is the lowest SMAPI whose internals the reflection lookup matches. SMAPI has no maximum-version field, so `ApiRange` in the mod accepts any SMAPI 4.x from 4.5.2 and turns the command channel off on other majors at startup; raise it only after re-verifying `SCore.RawCommandQueue` on the new major.

## Mod sites

A `v*` tag's release also goes to Nexus Mods (Stardew Valley mod 53964; upload-action mod_id 5596342440652, file_id 8165118, through `Nexus-Mods/upload-action` with the `NEXUSMODS_API_KEY` secret) and CurseForge (project 1747618, with the `CURSEFORGE_TOKEN` author token, tagged with every Stardew 1.6 version from 1.6.14). ModDrop has no upload API, so its listing is updated by hand. Every site gets the release zip: one `MortarSmapiBridge/` folder with `manifest.json` and the dll. The manifest's `UpdateKeys` list GitHub and `Nexus:53964`. Page permissions: open source under AGPL-3.0, others may modify and redistribute with the licence retained; credit SMAPI (Pathoschild, LGPL-3.0) as the API the mod builds against.
