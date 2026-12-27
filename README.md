# Scoop bucket for open-java-format

The native binary of the latest [open-java-format](https://github.com/openjavaformat/open-java-format) release,
for Windows on x64. It needs no JDK.

```powershell
scoop bucket add openjavaformat https://github.com/openjavaformat/scoop-bucket
scoop install openjavaformat/open-java-format
open-java-format --version
```

The manifest downloads `open-java-format-windows_x86-64.exe` from the release page, checks it against the
release's `checksums_sha256.txt` and puts it on the `PATH` as `open-java-format`. Scoop needs Git to add a bucket;
`scoop install git` first if you have none. On Windows 11 on ARM, Scoop installs the same x64 binary, and Windows
runs it under emulation.

`scoop update` fetches the bucket, and `scoop update open-java-format` then takes the new release. A new minor
version can change the output (see [Versions](https://openjavaformat.dev/about/#versions));
`scoop hold open-java-format` holds the installed one.

`scoop uninstall open-java-format` removes the formatter, and `scoop bucket rm openjavaformat` removes the bucket.

## How it keeps up

[Follow open-java-format releases](.github/workflows/follow-releases.yml) runs once an hour. When a new release is
out, Scoop's `checkver` writes the new version, URL and checksum into the manifest from its `autoupdate` block and a
pull request is opened. It is merged by itself once [Tests](.github/workflows/tests.yml) has installed and tested the
manifest on Windows x64 and Windows 11 on ARM, and checked that it passes Scoop's schema and that `autoupdate` gives
it back unchanged.

A pull request is merged by itself once abashev has commented `approve` on it and `build` passes,
[as in the docs repository](https://github.com/openjavaformat/docs#merging-pull-requests).
