# nanostack-releases

## Publishing workflow

- Build the final EXE in your private repo

- Compute its SHA-256 (this is the hash you’ll put into the NanoThingsNet.NanoStack.installer.yaml).

  `winget hash .\nanostack.exe`

- Update YAMLs in the winget folder

- Update EULA.txt in the repo (and optionally link LicenseUrl to the tagged raw file: …/raw/v0.0.2/EULA.txt)

  Optionally: winget `winget validate winget/0.0.1/` locally.

- Commit these files to the default branch.

- Tag that commit:

  ```bash
      git tag v0.0.1
      git push origin main
      git push origin v0.0.1
  ```

  Now the tag’s source tarball includes your YAMLs + EULA.

- Create the GitHub Release from tag v0.0.2

  Upload the exact nanostack.exe you hashed in step 1 as a release asset.

  (The InstallerUrl you put in the YAML now resolves.)

- Submit to WinGet

  Open the PR to microsoft/winget-pkgs with those three YAMLs.
