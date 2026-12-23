# MLabs Scoop bucket

Scoop manifests for the [MLabs command-line tools](https://opensource.mlabs.ng/go) on Windows.

```powershell
scoop bucket add mayr-labs https://github.com/MayR-Labs/scoop-bucket
scoop install <tool>
```

Tools: `cloak`, `dbman`, `deployer`, `envdoc`, `flagwise`, `mockpit`, `secureflow`, `tinkpad`.

GoReleaser writes the files in `bucket/` when a tool is released, so don't edit them by hand. A tool appears here after its first release that publishes to Scoop. Report problems in the tool's own repository.
