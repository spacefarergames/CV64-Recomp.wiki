# Build Guide (Windows / Visual Studio)

This page is based on:
- `DEVELOPER.md`
- `restore_and_build.ps1`
- `build_and_test.bat`
- `CV64Recompiled.slnx`, `CV64_RMG.vcxproj`
- `vcpkg.json`

## Prerequisites
- Visual Studio (C++ toolchain)
- PowerShell (for `.ps1` scripts)
- Any additional dependencies described in `DEVELOPER.md`

## Typical build flow
1. Restore dependencies (see `restore_and_build.ps1`)
2. Build the solution (`CV64Recompiled.slnx`) / project (`CV64_RMG.vcxproj`)
3. Run tests (see `build_and_test.bat` + Testing page)

## Notes
- The repo contains `vcpkg.json` and a `vcpkg_installed/` folder; ensure your environment matches the expected vcpkg setup.
- Build logs may be present (`msbuild.log`, `build_log.txt`) to help diagnose failures.

## Related pages
- Static Mupen64Plus Build (optional)
- Troubleshooting