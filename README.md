# VERTAMA Releases

Public distribution point for built artifacts of VERTAMA GmbH products.
Source code for each product lives in its own (typically private)
repository; this repository collects only the **built binaries** so they
can be downloaded without a GitHub source-repo account.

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

The artifacts in this repository are proprietary VERTAMA GmbH software.
See [NOTICE](NOTICE) for the statement that accompanies them. Windows
installers are **not yet Authenticode-signed**, so a SmartScreen /
"Unbekannter Herausgeber" warning on first launch is expected. Code-
signing is planned for a future release.
