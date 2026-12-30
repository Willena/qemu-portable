qemu-portable
=============
Portable [QEMU for Windows – Installers (64 bit)](https://qemu.weilnetz.de/w64/)

Download `qemu-w64-portable-YYYYMMDD.zip` from the [GitHub Releases](../../releases) page and extract it to use QEMU.

Every Monday at 06:23 UTC, **Check for QEMU Releases** looks for dated installers in the upstream top-level index. You can also start a check from **Actions → Check for QEMU Releases → Run workflow**. For each installer missing its ZIP in GitHub Releases, the workflow builds the portable package and publishes it under a tag matching the installer date.

To build a specific version, open **Actions → Build QEMU Portable → Run workflow** and enter its installer date as `YYYYMMDD`. The build also looks in the upstream year folder for archived versions. If the release already exists, the workflow replaces its ZIP. Pushing an eight-digit date tag also starts a build.
