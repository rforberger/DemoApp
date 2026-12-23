# Install cyclonedx

```go install github.com/CycloneDX/cyclonedx-gomod/cmd/cyclonedx-gomod@latest```

```cyclonedx-gomod mod -json -licenses -output sbom/bom.cdx.json```

# Test with grype

```brew install grype```

```grype sbom:sbom/bom.cdx.json --fail-on high```

# Test with trivy

```brew install trivy```

```trivy sbom sbom/bom.cdx.json```