# VERTAMA Releases

Public distribution point for built artifacts. Source code for each
VERTAMA product lives in its own (typically private) repository; this
repository collects only the **built binaries** so they can be downloaded
without a GitHub source-repo account.

Alongside those it publishes a small number of **third-party open-source
builds** — upstream projects that ship source but no ready-to-run
artifact, republished unmodified for convenience. VERTAMA claims no rights
in these; they keep their own licenses. See [NOTICE](NOTICE) for which
terms apply to which.

## Products

### V.connect Fremdaufruf

Local proxy that bridges GET-only KIS workplaces to V.ap
memento endpoints.

- Source repository: <https://github.com/mcp-health/V.connect>
  (private — built from the `fremdaufruf/` subfolder)
- Releases: [`fremdaufruf-*` tags](../../releases?q=fremdaufruf-)
- Operator manual: shipped with the Windows installer; also reachable
  at `http://127.0.0.1:8811/admin/manual/` after installation.

*(Further products will be added here as separate sections.)*

## Third-party builds

Not VERTAMA software. Republished unmodified because the upstream project
publishes source but no image, and building from a moving branch at deploy
time is not something we want in a cluster. Each is pinned to an upstream
commit, recorded in the image's own labels.

### HL7 MLLP test server

An ACK-only HL7 v2 server, used as a test receiver so an endpoint can be
exercised without sending into a live hospital system.

- Upstream: <https://github.com/Bugs5382/node-hl7-server> — **MIT**
- Image: `ghcr.io/vertama-gmbh/hl7-simulator`
- Published by: [`publish-hl7-simulator.yaml`](.github/workflows/publish-hl7-simulator.yaml)
  (manual dispatch; pick the upstream ref and the tag to publish)

```sh
docker pull ghcr.io/vertama-gmbh/hl7-simulator:v3.3.0
```

Which upstream commit any published tag was built from is in the image
itself:

```sh
docker inspect ghcr.io/vertama-gmbh/hl7-simulator:v3.3.0 \
  --format '{{index .Config.Labels "org.opencontainers.image.revision"}}'
```

## Tag scheme

Every release tag is prefixed with the product slug so a flat release
list stays browsable as more products land:

```
<product-slug>-vMAJOR.MINOR.PATCH[-prerelease]
```

Examples:

- `fremdaufruf-v0.2.0`
- `fremdaufruf-v0.2.0-rc1`

The source repository keeps its own un-prefixed semver tag for
internal bookkeeping (e.g. `v0.2.0`); the public artifact lives under
the prefixed tag here.

## Verifying downloads

Each artifact ships with a `.sha256` file alongside it. To verify on
Windows PowerShell:

```powershell
Get-FileHash FremdaufrufSetup-v0.2.0.zip -Algorithm SHA256
```

On macOS / Linux:

```sh
shasum -a 256 FremdaufrufSetup-v0.2.0.zip
```

Compare the output against the published `.sha256` value.

## License and signing

VERTAMA product artifacts are proprietary; third-party builds keep their
upstream license and VERTAMA claims no rights in them. [NOTICE](NOTICE)
states which is which and on what terms.

Windows installers are **not yet Authenticode-signed**, so a SmartScreen /
"Unbekannter Herausgeber" warning on first launch is expected. Code-
signing is planned for a future release.
