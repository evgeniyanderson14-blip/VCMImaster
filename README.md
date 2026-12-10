# VCMI 1.7.5 — Master Skill Windows build

This is a small **patch-only** repository. It does not contain the VCMI source tree.

## What happens after you push

GitHub Actions will:
1. Clone the upstream `vcmi/vcmi` repository at tag `1.7.5`.
2. Check that `vcmi-master-skill.patch` applies cleanly, then apply it.
3. Install the Windows x64 build dependencies using the same Conan profile and CMake preset used by VCMI's upstream Windows CI.
4. Compile and package VCMI for Windows x64.
5. Upload the resulting ZIP as a workflow artifact.

## Install

Upload the **contents** of this folder to the root of your new GitHub repository. The repository root must contain:

- `.github/workflows/build-windows.yml`
- `vcmi-master-skill.patch`
- `README.md`

Then commit and push to `main` or `master`. You can also start it manually from **Actions → VCMI 1.7.5 - Master Skill (Windows x64) → Run workflow**.

## Download the build

Open the completed workflow run in **Actions** and download the artifact named `VCMI-1.7.5-Master-Skill-Windows-x64`.

## Important

The patch is based on the VCMI 1.7.5 source snapshot and is checked with `git apply --check` against that snapshot. The first GitHub Actions run is the authoritative test of the remote dependency installation, compilation, and packaging. No prebuilt EXE is included in this repository.
