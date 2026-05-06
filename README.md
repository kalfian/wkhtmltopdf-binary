# wkhtmltopdf Binary Mirror

Self-hosted mirror of [wkhtmltopdf](https://github.com/wkhtmltopdf/wkhtmltopdf) official release binaries.

The original project is archived and may be removed from GitHub at any time. This repository ensures we always have access to the binaries we depend on.

## Available Releases

| Release | Platforms | Source |
|---------|-----------|--------|
| [v0.12.6.1-3](https://github.com/kalfian/wkhtmltopdf-binary/releases/tag/v0.12.6.1-3) | Linux (Debian, Ubuntu, AlmaLinux, Fedora) | [wkhtmltopdf/packaging](https://github.com/wkhtmltopdf/packaging/releases/tag/0.12.6.1-3) |
| [v0.12.6-1](https://github.com/kalfian/wkhtmltopdf-binary/releases/tag/v0.12.6-1) | Linux, macOS, Windows | [wkhtmltopdf/packaging](https://github.com/wkhtmltopdf/packaging/releases/tag/0.12.6-1) |

## Usage

### Dockerfile (Debian/Ubuntu)

```dockerfile
ARG WKHTMLTOPDF_VERSION=0.12.6.1-3

RUN apt-get update && apt-get install -y --no-install-recommends wget && \
    wget -q "https://github.com/kalfian/wkhtmltopdf-binary/releases/download/v${WKHTMLTOPDF_VERSION}/wkhtmltox_${WKHTMLTOPDF_VERSION}.bookworm_amd64.deb" \
      -O /tmp/wkhtmltox.deb && \
    dpkg -i /tmp/wkhtmltox.deb || apt-get install -f -y --no-install-recommends && \
    rm /tmp/wkhtmltox.deb
```

### macOS

Download `wkhtmltox-0.12.6-1.macos-cocoa.pkg` from the [v0.12.6-1 release](https://github.com/kalfian/wkhtmltopdf-binary/releases/tag/v0.12.6-1) and install.

### Verify Integrity

All release notes include SHA256 checksums. Verify after download:

```bash
echo "<checksum>  filename.deb" | sha256sum -c -
```

## Why this mirror exists

wkhtmltopdf is archived and no longer maintained. We mirror the binaries to:
- Ensure availability if the original repo is removed
- Pin exact versions with verified checksums
- Control our own supply chain
