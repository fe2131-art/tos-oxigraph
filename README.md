# oxigraph for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for oxigraph 0.5.14,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/oxigraph/oxigraph
Help / documentation: https://github.com/oxigraph/oxigraph
Publisher: fe2131-art

## Package contents

The submitted package (`oxigraph-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `oxigraph-fe2131art.lang`, `oxigraph-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 or MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: there is no authentication at all, so anyone who can reach the port can read, insert and delete the whole dataset via /query, /update and /store, and SPARQL Federated Query (SERVICE) connects to the external SPARQL endpoint named in the query, chosen by whoever submits it, sending that sub-query and the NAS source IP to that endpoint, including LAN or internet endpoints; trusted LAN only. No other third-party API calls, analytics or telemetry. Root-start exemption: the official image is distroless (only the oxigraph binary, no shell or setup step), so nothing can chown the TOS data folder or drop privileges; a root-owned data folder would make the RocksDB store unwritable for an unprivileged user. Root only affects file ownership inside the mounted data folder

## Licence

Upstream licence: Apache-2.0 or MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: there is no authentication at all, so anyone who can reach the port can read, insert and delete the whole dataset via /query, /update and /store, and SPARQL Federated Query (SERVICE) connects to the external SPARQL endpoint named in the query, chosen by whoever submits it, sending that sub-query and the NAS source IP to that endpoint, including LAN or internet endpoints; trusted LAN only. No other third-party API calls, analytics or telemetry.
