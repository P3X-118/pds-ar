<!--
SPDX-FileCopyrightText: 2024 P3X-118

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# PDS

The playbook can install and configure [PDS](https://github.com/bluesky-social/pds) (Personal Data Server) for Bluesky.

PDS is the Personal Data Server that stores user data and handles federation with the AT Protocol network.

## Dependencies

This service requires the following other services:

- [Traefik](traefik.md) reverse-proxy server
- (optional) Database - PDS defaults to SQLite

## Adjusting the playbook configuration

To enable this service, add the following configuration to your `vars.yml` file:

```yaml
########################################################################
#                                                                      #
# pds                                                                 #
#                                                                      #
########################################################################

pds_enabled: true

pds_hostname: pds.example.com

########################################################################
#                                                                      #
# /pds                                                                #
#                                                                      #
########################################################################
```

### Using a custom Docker image (optional)

To use a custom Docker image instead of the default, add:

```yaml
pds_container_image: "your-custom-registry/pds:latest"
pds_container_image_self_build: false
```

> [!NOTE]
> Adding `pds_container_image_self_build: false` configures the playbook to run the service as root user.

## Usage

After running the command for installation, the PDS instance becomes available at the URL specified with `pds_hostname`.

## Troubleshooting

Check the container logs:
```bash
docker logs {{ pds_identifier }}
```

Check the systemd service:
```bash
systemctl status {{ pds_identifier }}
```
