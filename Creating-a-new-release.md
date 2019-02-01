Update CHANGELOG.md [Unreleased] section to new version number

Next make an annotated and signed tag

``` bash
git tag v{major}.{minor}.{bugfix} -sa -m '{major}.{minor}.{bugfix} release'
```

Then use goreleaser to deploy release
``` bash
export GOPATH=~/go
goreleaser release --rm-dist
``` 