First make an annotated and signed tag

``` bash
git tag v{major}.{minor}.{bugfix} -sa -m '{major}.{minor}.{bugfix} release'
```

Then use goreleaser to deploy release
``` bash
goreleaser release --rm-dist
``` 