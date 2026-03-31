# Windows Authenticode Sign Action

A composite Forgejo/GitHub action to sign Windows executables and installers
with Authenticode using `osslsigncode`. Works on Linux CI runners (cross-signing).

## Usage

```yaml
- name: Sign Windows binaries
  uses: pacyworld/codesign-action@master
  with:
    pfx_base64: ${{ secrets.CODESIGN_PFX_BASE64 }}
    pfx_password: ${{ secrets.CODESIGN_PFX_PASSWORD }}
    files: "build/bin/*.exe zetacoin-*-win64-setup.exe"
    name: "Zetacoin Core"
    url: "https://www.getzetacoin.com"
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `pfx_base64` | Yes | — | Base64-encoded PFX (PKCS12) certificate bundle |
| `pfx_password` | Yes | — | Password for the PFX file |
| `files` | Yes | — | Space-separated glob patterns of files to sign |
| `name` | No | `''` | Program name embedded in the signature |
| `url` | No | `''` | URL embedded in the signature |
| `timestamp_url` | No | `http://timestamp.digicert.com` | RFC 3161 timestamp server |

## Setup

### 1. Generate a code signing certificate

Use a CA with `codeSigning` EKU to issue a certificate, then export as PFX:

```sh
openssl pkcs12 -export -out codesign.pfx \
  -inkey key.pem -in cert.pem -certfile ca-chain.pem
```

### 2. Add secrets to your repository

```sh
# Encode PFX as base64
base64 codesign.pfx > pfx_base64.txt
```

Add two secrets in your repo settings (Settings → Actions → Secrets):
- **`CODESIGN_PFX_BASE64`** — contents of `pfx_base64.txt`
- **`CODESIGN_PFX_PASSWORD`** — the export password

### 3. Add to your workflow

Place the signing step **after** building but **before** packaging/uploading:

```yaml
- name: Build
  run: cmake --build build

- name: Sign Windows binaries
  uses: pacyworld/codesign-action@master
  with:
    pfx_base64: ${{ secrets.CODESIGN_PFX_BASE64 }}
    pfx_password: ${{ secrets.CODESIGN_PFX_PASSWORD }}
    files: "build/bin/*.exe"
    name: "My Application"
    url: "https://example.com"

- name: Package
  run: zip -r release.zip build/bin/
```

## How It Works

- Installs `osslsigncode` if not present (apt-get or brew)
- Decodes the PFX from base64 to a temporary file
- Signs each matching file with Authenticode + SHA-256 + RFC 3161 timestamp
- Replaces original files with signed versions
- Cleans up the temporary PFX file

## Prerequisites

- **Linux runner** (Ubuntu): `osslsigncode` is installed automatically via apt
- **macOS runner**: `osslsigncode` is installed automatically via Homebrew
- **PFX certificate**: must contain the signing key, leaf cert, and CA chain

## License

BSD-2-Clause