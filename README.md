# OpenDaylight (Vanadium) Docker image — feature installation guide

This directory contains a simple Dockerfile that downloads the Vanadium Karaf distribution and runs Karaf.

This README explains how to install the commonly used OpenDaylight features manually (at container runtime) and the trade-offs between build-time and runtime installation.

Prerequisites

- Docker or Podman installed to build/run the image
- Java 21 is required by Vanadium when running Karaf directly (the image uses Eclipse Temurin 21)

Build the image

```bash
docker build -t odl-vanadium:latest -f Dockerfile .
```

Run the container

```bash
# map Karaf SSH (8101), RESTCONF (8181), and OpenFlow (6653) ports to the host
docker run -d --name odl -p 8101:8101 -p 8181:8181 -p 6653:6653 odl-vanadium:latest
```

When the container starts it runs Karaf in server mode. Karaf's SSH console listens on port `8101`; RESTCONF web APIs are usually on `8181` once `odl-restconf` is installed.

Karaf credentials

- Karaf SSH client default: `karaf` / `karaf` (used by the Karaf `client` tool)
- RESTCONF APIs in many examples use `admin` / `admin` until AAA is configured; your deployment may differ.

Installing features (recommended approaches)

Approach A — Use the Karaf `client` inside the running container (recommended for reproducible installs):

```bash
# run the Karaf client inside the container and install features
docker exec -it odl /opt/opendaylight/bin/client -u karaf -p karaf "feature:install odl-restconf odl-restconf-openapi"

# Check installed features
docker exec -it odl /opt/opendaylight/bin/client -u karaf -p karaf "feature:list -i"
```

Approach B — Connect to Karaf's SSH port from the host (requires port 8101 published):

```bash
ssh -p 8101 karaf@localhost
# then in the Karaf shell run:
feature:install odl-restconf odl-restconf-openapi odl-openflowplugin-southbound odl-openflowplugin-flow-services odl-l2switch-switch
```

Approach C — Interactive shell in the container (useful for debugging):

```bash
docker exec -it odl /bin/bash
# then run
/opt/opendaylight/bin/karaf
# or use the client inside the container as above
```

Mininet / OpenFlow connectivity

If you want Mininet to connect to this controller, install the OpenFlow southbound feature and publish port `6653`:

```bash
docker exec -it odl /opt/opendaylight/bin/client -u karaf -p karaf "feature:install odl-openflowplugin-southbound"
```

Then point Mininet at the controller host on TCP port `6653`.

Common, useful feature names (examples)

- `odl-restconf` — RESTCONF and REST APIs (northbound)
- `odl-restconf-openapi` — OpenAPI docs for RESTCONF in Vanadium; `odl-restconf-all` installs RESTCONF plus OpenAPI in one step
- `odl-aaa` / `odl-aaa-shiro` — authentication/authorization services used by RESTCONF
- `odl-netconf` — NETCONF southbound/northbound support
- `odl-openflowplugin-flow-services` / `odl-openflowplugin` — OpenFlow southbound plugins and flow services
- `odl-openflowplugin-southbound` — OpenFlow switch connection support; this is the feature Mininet needs
- `odl-l2switch-switch` — L2 switching sample application
- `odl-ovsdb-all` — OVSDB southbound support
- `odl-mdsal-broker` / `odl-mdsal-broker-local` — MD-SAL broker and datastore components

Notes and best practices

- Feature installation may take time on first run because Karaf must resolve and start OSGi bundles; expect longer container startup when installing features at runtime.
- Vanadium does not ship `odl-mdsal-apidocs`; use `odl-restconf-openapi` instead, or `odl-restconf-all` if you want the bundled RESTCONF + OpenAPI set.
- Vanadium does not ship DLUX in this image, so `odl-dlux-core` is not part of the supported install examples.
- Vanadium's OpenFlow plugin listens on `6653` by default; the older `6633` port is only present as a legacy config file.
- Some features are incompatible with others. Install only the features you need and consult the ODL release notes or `feature:list` for compatibility guides.
- For reproducible images and faster container startup, consider baking required features into the image by editing `etc/org.apache.karaf.features.cfg` (the `featuresBoot` property) at build time or by creating a config overlay — but that requires care to avoid incompatible combinations.
- Uninstalling a feature is not supported via `feature:uninstall` in ODL; to remove a feature you typically must stop Karaf, delete the `data/` directory, and restart.

Troubleshooting

- If `feature:install` fails with unresolved bundles, check container logs (`docker logs odl`) and Karaf log files under `/opt/opendaylight/data/log/`.
- If Karaf SSH is not yet accepting connections, wait and retry; the Karaf process can take some seconds to initialize bundles. You can poll the SSH port:

```bash
# wait for SSH port
until nc -z localhost 8101; do sleep 1; done
```

References

- OpenDaylight documentation: https://docs.opendaylight.org (Vanadium getting-started and release notes)
- Karaf feature commands: `feature:list`, `feature:install`, `feature:list -i`

If you want, I can produce an example `docker-compose.yml` that publishes ports and demonstrates installing a curated feature set via a startup script on first-run (runtime install), or I can bake selected features into the image at build-time by creating a proper `etc/` overlay. Tell me which you prefer.

run documents/configure-wsl.ps1 after running the WSL
