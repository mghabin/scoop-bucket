# mghabin/scoop-bucket

[Scoop](https://scoop.sh) manifests for [Greenroom](https://github.com/mghabin/greenroom), a mock LMS for testing LTI® 1.3 tools.

```powershell
scoop bucket add mghabin https://github.com/mghabin/scoop-bucket
scoop install mghabin/greenroom
greenroom up
```

`scoop update greenroom` moves to the latest release. Scoop checks each download against the release's checksum. To check a release yourself, follow "Verify a download" in its [release notes](https://github.com/mghabin/greenroom/releases).

Greenroom's release workflow writes the manifests in `bucket/` with [GoReleaser](https://goreleaser.com) for each release that is not a pre-release. Please don't edit them by hand: report problems in [Greenroom's issues](https://github.com/mghabin/greenroom/issues).

LTI® is a trademark of the 1EdTech® Consortium, Inc. (1edtech.org). Greenroom is an independent project. It is not affiliated with 1EdTech, and a passing run is not 1EdTech certification.
