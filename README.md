<div align="center">

<img src="snap/gui/libredesk.png" alt="Libredesk logo" width="128" />

# Libredesk

**A self-hosted customer support desk with a shared inbox.**

[![libredesk](https://snapcraft.io/libredesk/badge.svg)](https://snapcraft.io/libredesk)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Libredesk](https://libredesk.io/), a self-hosted help desk for email, live chat and WhatsApp.

</div>

---

## Getting Started

<a href="https://snapcraft.io/libredesk"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install libredesk
sudoedit /var/snap/libredesk/common/config.toml
```

Set your PostgreSQL and Redis connection details. PostgreSQL 13 or later is required, with `pg_trgm` available in the application database. Use a dedicated database for first-time setup.

```bash
sudo libredesk --install --idempotent-install
sudo libredesk --upgrade --yes
sudo libredesk --set-system-user-password
sudo snap start --enable libredesk.daemon
```

Open [http://127.0.0.1:9000](http://127.0.0.1:9000) and sign in as `System`.

## Configure

Edit `/var/snap/libredesk/common/config.toml` and restart the service with `sudo snap restart libredesk.daemon`.

| Setting | Default |
| --- | --- |
| HTTP listen address (`app.server.address`) | `127.0.0.1:9000` |
| PostgreSQL host and port (`db.host`, `db.port`) | `127.0.0.1:5432` |
| Redis address (`redis.address`) | `127.0.0.1:6379` |
| Local uploads (`upload.fs.upload_path`) | `/var/snap/libredesk/common/uploads` |

Keep the generated encryption key with your configuration backup. Back up PostgreSQL before updating and run `sudo libredesk --upgrade` when the [upstream upgrade guide](https://support.libredesk.io/en/articles/upgrade) calls for a migration.

## Limitations

- PostgreSQL 13 or later and Redis are not included. Point the configuration at existing servers.
- The service stays disabled until you enable it after setup.

## Build

```bash
git clone https://github.com/sidalit/libredesk-snap.git
cd libredesk-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/libredesk-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/abhinavxd/libredesk/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/libredesk-snap/blob/main/LICENSE).
