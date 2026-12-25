<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/matrix-banner-dark.png">
    <img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/matrix-banner.png" alt="Matrix" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/junkerderprovinz/matrix/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/junkerderprovinz/matrix/build.yml?branch=main&label=Build&style=for-the-badge&logo=githubactions&logoColor=white" alt="Build" height="36"></a>&nbsp;
  <a href="https://github.com/junkerderprovinz/matrix/actions/workflows/lint.yml"><img src="https://img.shields.io/github/actions/workflow/status/junkerderprovinz/matrix/lint.yml?branch=main&label=Lint&style=for-the-badge&logo=githubactions&logoColor=white" alt="Lint" height="36"></a>&nbsp;
  <a href="https://hub.docker.com/r/junkerderprovinz/matrix"><img src="https://img.shields.io/docker/pulls/junkerderprovinz/matrix?style=for-the-badge&logo=docker&logoColor=white&label=Pulls&color=1d99f3" alt="Docker Pulls" height="36"></a>&nbsp;
  <a href="https://github.com/junkerderprovinz/matrix/pkgs/container/matrix"><img src="https://img.shields.io/badge/Arch-amd64%20%7C%20arm64-success?style=for-the-badge&logo=linux&logoColor=white" alt="Arch" height="36"></a>&nbsp;
  <a href="https://github.com/element-hq/synapse"><img src="https://img.shields.io/badge/Synapse-homeserver-0dbd8b?style=for-the-badge&logo=matrix&logoColor=white" alt="Synapse" height="36"></a>&nbsp;
  <a href="https://element.io"><img src="https://img.shields.io/badge/Element-web%20client-0dbd8b?style=for-the-badge&logo=element&logoColor=white" alt="Element" height="36"></a>&nbsp;
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-blue?style=for-the-badge&logo=gnu&logoColor=white" alt="License: AGPL-3.0" height="36"></a>
</p>

<p align="center">

<p align="center">
A Docker image for running your own <b>Matrix homeserver</b> on Unraid.
No manual config file editing and no SSH access to the container required.
Enter your domain and database credentials and the container handles the rest.
</p>

<br>

> [!IMPORTANT]
> **Set up the database and the proxy before the first start.** Synapse depends on two things outside the container. The PostgreSQL database has to use UTF8 with `C` collation, or Synapse refuses to start, and a database created with the defaults has to be created again. The reverse proxy needs a few extra Nginx settings, or media uploads fail and syncing times out.
>
> **[Setting up PostgreSQL →](docs/setup.md#setting-up-postgresql)** &nbsp;&nbsp; **[Reverse proxy settings →](docs/setup.md#npm-configuration-nginx-proxy-manager)**

<br>

<p><a id="table-of-contents" href="#table-of-contents"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/table-of-contents-dark.svg"><img src=".github/assets/sections/table-of-contents.svg" alt="Table of Contents" width="100%"></picture></a></p>

1. [Download](#1-download)
2. [Support](#2-support)
3. [What it looks like](#3-what-it-looks-like)
4. [What it does](#4-what-it-does)
5. [Getting started](#5-getting-started)
6. [How AI is used here](#6-how-ai-is-used-here)

<br>

<p><a id="1-download" href="#1-download"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/1-download-dark.svg"><img src=".github/assets/sections/1-download.svg" alt="1. Download" width="100%"></picture></a></p>

<!-- download-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/group-server-dark.svg"><img src=".github/assets/sections/group-server.svg" alt="Server" width="100%"></picture>
</p>
<p align="center">
  <a href="https://ca.unraid.net/apps/matrix-0m1y9gx19lbqgt"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(-23.082,-20.153,888.064,285.606))" alt="Install from Unraid&#x27;s Community Applications" width="168.773" height="54.278"></a>
  <a href="https://mos-official.net/apps.html?search=Matrix"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(890.918,-20.153,888.064,285.606))" alt="Install from the MOS Hub" width="168.773" height="54.278"></a>
  <a href="#proxmox-ve"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(1804.918,-20.153,888.064,285.606))" alt="Run it on Proxmox VE" width="168.773" height="54.278"></a>
  <a href="#synology"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(2718.918,-20.153,888.064,285.606))" alt="Run it on a Synology NAS" width="168.773" height="54.278"></a>
  <br>
  <a href="#qnap"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(3632.918,-20.153,888.064,285.606))" alt="Run it on a QNAP NAS" width="168.773" height="54.278"></a>
  <a href="#ugreen"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(4546.918,-20.153,888.064,285.606))" alt="Run it on a UGREEN NAS" width="168.773" height="54.278"></a>
  <a href="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/compose.yaml"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(5460.918,-20.153,888.064,285.606))" alt="Download the docker-compose file" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/matrix/releases/latest"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(6374.918,-20.153,888.064,285.606))" alt="Download the source archive" width="168.773" height="54.278"></a>
</p>
<!-- /download-buttons -->

<br>

<p><a id="2-support" href="#2-support"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/2-support-dark.svg"><img src=".github/assets/sections/2-support.svg" alt="2. Support" width="100%"></picture></a></p>

<p align="center">
A one-knight job: I build it, keep it running, work through the issues and add what people ask for, until nothing is missing. It is free, with no accounts, no telemetry, no ads and no paid tier. No asterisk anywhere. Nothing readable ever leaves your own walls. Forged on evenings and weekends, with heart and stubbornness.
</p>

<p align="center">
If it has earned a place on your server or computer, toss a coin to your knight: it helps cover the costs and keeps the project alive. It also makes this knight's heart beat a little faster. Three ways below, whichever suits you.
</p>

<!-- give-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <a href="https://buymeacoffee.com/junkerderprovinz"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(7288.918,-20.153,888.064,285.606))" alt="Buy me a coffee" width="168.773" height="54.278"></a>
  <a href="https://www.paypal.com/donate/?hosted_button_id=76FVV52TKXTUS"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(8202.918,-20.153,888.064,285.606))" alt="PayPal" width="168.773" height="54.278"></a>
  <a href="https://junkerderprovinz.github.io/junkerderprovinz/"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(9116.918,-20.153,888.064,285.606))" alt="Donate with crypto" width="168.773" height="54.278"></a>
</p>
<!-- /give-buttons -->

<br>

<p><a id="3-what-it-looks-like" href="#3-what-it-looks-like"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/3-what-it-looks-like-dark.svg"><img src=".github/assets/sections/3-what-it-looks-like.svg" alt="3. What it looks like" width="100%"></picture></a></p>

The people, rooms and messages in these pictures are made up.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/screenshots/matrix-1.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/screenshots/matrix-1-light.png" alt="Element Web in dark mode with six rooms on the left and the Homelab room open, where four people chat about a drawing of a garden shed" width="100%"></picture></p>

### Your own chat server, your own rules

Synapse and Element Web come from one container on your server. Family, friends and the book club each get a room of their own.

<br>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/screenshots/matrix-2.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/matrix/main/.github/assets/screenshots/matrix-2-light.png" alt="The Ketesa admin page in dark mode with a list of ten users, their display names, who is an administrator and when each account was created" width="100%"></picture></p>

### Run it from the browser

Ketesa, the admin page that ships with it, looks after users, rooms and invite tokens. No command line needed.

<br>

<p><a id="4-what-it-does" href="#4-what-it-does"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/4-what-it-does-dark.svg"><img src=".github/assets/sections/4-what-it-does.svg" alt="4. What it does" width="100%"></picture></a></p>

- **Everything a homeserver needs, in one image.** It builds on Element's official Synapse image and adds Element Web, the Ketesa admin page, coturn for voice and video calls, and Prometheus metrics. Only PostgreSQL stays outside, so your backups and database stay yours.
- **Configured from the template.** The container writes Synapse's config on every start from the fields you fill in, so a change is an edit in Unraid followed by a restart.
- **Federation without hand-written JSON.** Synapse serves the `.well-known` delegation itself, and a reverse proxy in front of it is all federation needs. Switch it off and the server stays a private island.
- **A first admin without a console.** Set `ADMIN_USER` and `ADMIN_PASSWORD` once and the account is created, or an existing one is promoted to server admin.
- **Optional extras, off by default.** QR code login through the Matrix Authentication Service, media on S3 storage, and bridges loaded from `/data/appservices/` are each one setting away.
- **Nothing ships blind.** Every build boots against a throwaway PostgreSQL and fails if Synapse is not really running on it, and every image is scanned for CVEs.

<br>

<p><a id="5-getting-started" href="#5-getting-started"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/5-getting-started-dark.svg"><img src=".github/assets/sections/5-getting-started.svg" alt="5. Getting started" width="100%"></picture></a></p>

You need a PostgreSQL server and a reverse proxy with HTTPS (Nginx Proxy Manager, SWAG, Traefik or a Cloudflare Tunnel).

**1. Create the database.** Synapse refuses to start unless the database is UTF8 with `C` collation. In your Postgres console (`psql -U postgres`):

```sql
CREATE USER matrix WITH PASSWORD 'yoursecretpassword';
CREATE DATABASE matrix
    ENCODING 'UTF8' LC_COLLATE='C' LC_CTYPE='C'
    TEMPLATE template0 OWNER matrix;
```

**2. Install the container.** On Unraid, install **Matrix** from [Community Applications](https://ca.unraid.net/apps/matrix-0m1y9gx19lbqgt) and fill in `SERVER_NAME` (for example `matrix.yourdomain.tld`) and the `POSTGRES_*` fields. Use your server's IP for `POSTGRES_HOST`, since container names only resolve on a custom Docker network. `SERVER_NAME` becomes part of every user ID (`@name:matrix.yourdomain.tld`) and cannot be changed later without starting over. Anywhere else:

```sh
docker run -d --name matrix -p 8008:8008 -p 8080:8080 \
  -e SERVER_NAME=matrix.yourdomain.tld \
  -e POSTGRES_HOST=192.168.1.10 -e POSTGRES_USER=matrix \
  -e POSTGRES_PASSWORD=yoursecretpassword -e POSTGRES_DB=matrix \
  -e ADMIN_USER=admin -e ADMIN_PASSWORD=change-me \
  -v /path/to/data:/data \
  junkerderprovinz/matrix:latest
```

After 30 to 60 seconds the log shows `MATRIX IS READY`. Clear `ADMIN_USER` and `ADMIN_PASSWORD` once the admin exists.

**3. Put the proxy in front.** Point `matrix.yourdomain.tld` at port `8008` with WebSockets on, and add this to the proxy host's custom Nginx configuration (in Nginx Proxy Manager: Edit, Advanced), or media uploads fail and syncing times out:

```nginx
client_max_body_size 100M;
proxy_read_timeout 600s;
proxy_send_timeout 600s;
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header Host $host;
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

A path-based proxy has to forward all of `/_matrix` and `/_synapse`, or the admin page reports a server communication error. Then check federation with the [federation tester](https://federationtester.matrix.org/).

**4. Sign in.** Element Web is on port `8080` under `/element/` and Ketesa under `/admin/`. For voice and video calls, forward the TURN ports (`3478` and the relay range `49160-49200/udp`) to your server, since a reverse proxy cannot carry them, and set `TURN_EXTERNAL_IP` to your public IP when the server is behind NAT.

The database, the proxy, federation, monitoring, bridges, admin users, registration tokens, delegated auth, S3 media, Element Call for Element X, updates and troubleshooting are explained step by step in the [setup guide](docs/setup.md).

### Other Docker hosts

[compose.yaml](compose.yaml) runs Matrix on any Linux server with Docker. Put it in a folder of its own, fill in every value marked `required` and start it with `docker compose up -d`. The folders are created next to the file.

- **Synology:** see [Synology](#synology) below.
- **QNAP:** see [QNAP](#qnap) below.
- **UGREEN:** see [UGREEN](#ugreen) below.
- **Proxmox:** see [Proxmox VE](#proxmox-ve) below.
- **MOS:** install Matrix from the [MOS Hub](https://mos-official.net/apps.html?search=Matrix).

### Proxmox VE

Matrix needs a PostgreSQL server with the C locale, as described above. Matrix runs on Proxmox VE 9.2 from its image, tested there. Proxmox 9.1 and newer turn the container image into a container of its own. Without the Docker layer, Matrix needs less memory and disk, and Proxmox backs it up together with its container. Its data stays in folders under `/srv/matrix` on the host. Proxmox still calls this a technology preview.

```bash
SERVER_NAME='matrix.example.com' POSTGRES_HOST='192.168.1.60' POSTGRES_PASSWORD='the-database-password' bash <(curl -fsSL https://raw.githubusercontent.com/junkerderprovinz/proxmox-apps/main/image.sh) install matrix
```

To update, run the same line with `update` in place of `install`. It replaces the container and keeps the folders and the address. The values in front of the command are only needed the first time.

Docker works just as well, nothing is wrong with it. Create a container with Docker using the Community Scripts and start the compose file in it, as under [Other Docker hosts](#other-docker-hosts):

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/docker.sh)"
```

For a virtual machine instead, take `vm/docker-vm.sh` from the same place.

### Synology

In Container Manager (DSM 7.2 or newer), open **Project** and click **Create**. Pick a folder for Matrix and upload [compose.yaml](compose.yaml). Container Manager does not create missing folders, so create the ones the file names under `volumes` in File Station first.

### QNAP

In Container Station, open **Applications** and click **Create**. Paste [compose.yaml](compose.yaml) and point the folders under `volumes` at a share, for example `/share/Container/matrix`.

### UGREEN

In the Docker app of UGOS Pro, open **Project** and click **Create**. Pick a folder for Matrix and paste [compose.yaml](compose.yaml).

On its first start the container takes over the folders under `volumes`. Set `PUID` and `PGID` to your own user's IDs so the files stay yours and you can still open them over the network. `id` over SSH shows them, and the first user on a Synology is usually 1026 in group 100.

<sub>The Synology logo is a trademark of Synology Inc. and the QNAP logo a trademark of QNAP Systems, Inc., both registered in Taiwan and other regions.</sub>

<br>

<p><a id="6-how-ai-is-used-here" href="#6-how-ai-is-used-here"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/6-how-ai-is-used-here-dark.svg"><img src=".github/assets/sections/6-how-ai-is-used-here.svg" alt="6. How AI is used here" width="100%"></picture></a></p>

One knight builds this, and AI is one of the tools I work with, the same way I work with an editor or a compiler. It helps me write code and documentation and it checks my work, and that saves me a good many evenings. It does not make the decisions, though. I read and understand everything before it ships, and if something here breaks, that is on me and not on the tool.

You do not have to take my word for it. The code is open and every release note is written by hand. The issue tracker shows how problems actually get handled, including the ones I got wrong the first time. If you find something that is not right, open an issue and I will look at it.

<br>

Questions, bugs, ideas or feature requests? Please [open a GitHub issue](https://github.com/junkerderprovinz/matrix/issues).

<br>

<sub>Not affiliated with Element, the Matrix.org Foundation or the coturn project. Synapse, Element Web, Ketesa and coturn are used unmodified under their own licences; the packaging here is AGPL-3.0, see [LICENSE](LICENSE).</sub>
