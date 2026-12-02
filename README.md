# TI-Mirror

**A lightweight, air-gapped Threat Intelligence mirror for Splunk ES.**

TI-Mirror is a self-hosted service that downloads free Threat Intelligence (TI) feeds from the internet, normalizes them at the edge, applies suppression rules to remove false positives, and serves them as static files to an air-gapped Splunk ES Search Head and edge firewalls via HTTP/HTTPS.

It eliminates the need for direct internet access on the Search Head, removes the dependency on heavy platforms like MISP or OpenCTI, and gives you full control over feed normalization, false positive suppression, and lifecycle.

---

## Why TI-Mirror?

Many SOC teams face a common dilemma: they need fresh Threat Intelligence in Splunk ES, but they cannot (or should not) expose their Search Head to the internet. Existing solutions often require deploying a full TI platform, which introduces significant operational overhead.

TI-Mirror solves this with a minimal, transparent architecture:

- **No direct internet on ES.** The Search Head only talks to an internal Nginx endpoint, restricted by IP ACL.
- **Normalization at the edge.** Feeds are cleaned (comments stripped, CSV columns extracted, iblocklist ranges parsed) before they ever reach ES.
- **False Positive Suppression.** Built-in allowlist/denylist removes CDN IPs, known-good domains, and other noise before data reaches ES or your firewall.
- **Config-driven.** Adding a new feed is as simple as editing a YAML file — no code changes required.
- **Secrets out of version control.** Credentials (I-BlockList PIN, abuse.ch tokens, Auth-Key) live in `.env`, not in `feeds.yaml`.
- **Observable.** Every run produces structured metadata and logs, making it easy to monitor feed health.

---

## Architecture

<p align="center">
  <img src="docs/diagram.svg" alt="TI-Mirror Architecture" width="80%">
</p>

**Key design decisions:**

- **Atomic writes** prevent ES from reading partial files during refresh.
- **Per-feed transforms** (strip comments, extract CSV columns, parse ranges) are declared in `feeds.yaml`.
- **Suppression layer** (`suppression.yaml`) removes false positives (CDN IPs, Microsoft domains, etc.) using wildcard matching for IPs, domains, hashes, and URLs.
- **Secrets externalized** via `.env` + `python-dotenv`. `${VAR}` placeholders in YAML are resolved at runtime.
- **Deterministic parsing in ES.** Because feeds are normalized upstream, ES only needs simple parsing rules like `ip:$1` or `url:$1`.

---

## Features

- Supports **20+ free TI feeds** (Feodo, Spamhaus DROP, CINS, DShield, URLhaus, SSLBL, I-BlockList, and more).
- **Automatic CDN Allowlisting:** Downloads IP ranges from Cloudflare, AWS, Google, and Azure to suppress false positives.
- **Generic Suppression Engine:** Supports IP, Domain, Hash, and URL indicators with wildcard matching (`*.microsoft.com`).
- **Structure-Aware Filtering:** Handles TXT, CSV, and JSON files (e.g., CISA KEV) for suppression.
- **HTTP + HTTPS:** Serves feeds simultaneously over HTTP (for Splunk ES) and HTTPS (for edge firewalls).
- **.env-based secrets:** `python-dotenv` loads credentials; `${VAR}` placeholders in YAML are expanded at runtime.
- Handles gzip and zip transports automatically.
- Structured metadata (`_metadata.json`) for every run.
- Log rotation with `copytruncate`.
- Includes a `healthcheck.sh` script for quick diagnostics.
- IP-based ACL restricts access to authorized hosts (Splunk ES + Firewall).

---

## Prerequisites

| Component | Requirement |
|---|---|
| OS | Ubuntu 24.04 LTS |
| Python | 3.11+ |
| Python packages | `httpx`, `PyYAML`, `python-dotenv` |
| Web Server | Nginx |
| Splunk | ES 8.6.1 (or compatible) |
| Network | Air-gapped Search Head with HTTP access to TI-Mirror |
| SSL Certificate | Optional (required for HTTPS/Firewall integration) |

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/shahpasandi/ti-mirror.git
cd ti-mirror
```

### 2. Install dependencies

```bash
sudo apt update
sudo apt install -y python3-pip python3-yaml nginx
pip3 install --break-system-packages -r requirements.txt
```

### 3. Create project directories

```bash
sudo mkdir -p /opt/ti-mirror /var/www/html/feeds
sudo chown $USER:$USER /opt/ti-mirror
sudo chown $USER:www-data /var/www/html/feeds
```

### 4. Configure secrets (.env)

Copy the example and fill in your real credentials:

```bash
cp .env.example /opt/ti-mirror/.env
sudo nano /opt/ti-mirror/.env
sudo chmod 600 /opt/ti-mirror/.env
```

Required values:

| Variable | Purpose |
|---|---|
| `IBLOCKLIST_USERNAME` | Your I-BlockList username (for `iblocklist_*` feeds) |
| `IBLOCKLIST_PIN` | Your I-BlockList PIN |
| `ABUSECH_AUTH_KEY` | abuse.ch Auth-Key (if you enable abuse.ch feeds) |
| `URLHAUS_EXPORT_TOKEN` | URLhaus personal export token |
| `MALWAREBAZAAR_EXPORT_TOKEN` | MalwareBazaar personal export token |
| `THREATFOX_EXPORT_TOKEN` | ThreatFox personal export token |

> **Important**
>
> - Register at [iblocklist.com](https://www.iblocklist.com) to get your username and PIN.
> - Register at [auth.abuse.ch](https://auth.abuse.ch) to get an Auth-Key and personal export tokens.
> - **Never commit `.env` to version control.** It is already in `.gitignore`.
> - Set strict permissions: `chmod 600 .env`.

### 5. Configure feeds

Copy the example configuration:

```bash
cp config/feeds.example.yaml /opt/ti-mirror/feeds.yaml
cp config/suppression.example.yaml /opt/ti-mirror/suppression.yaml
sudo nano /opt/ti-mirror/feeds.yaml
sudo nano /opt/ti-mirror/suppression.yaml
```

> **Note on `${VAR}` placeholders**
>
> `feeds.example.yaml` uses `${VAR}` placeholders that are expanded at runtime from `.env`. For example:
>
> ```yaml
> url: "http://list.iblocklist.com/?list=...&username=${IBLOCKLIST_USERNAME}&pin=${IBLOCKLIST_PIN}"
> ```
>
> Do **not** hardcode credentials directly in `feeds.yaml`. Keep them in `.env`.
>
> If a variable is missing, the placeholder is replaced with an empty string and a warning is logged.

### 6. Run the downloader

```bash
sudo python3 /opt/ti-mirror/update_feeds.py
```

Verify output:

```bash
ls -la /var/www/html/feeds/
cat /var/www/html/feeds/_metadata.json | python3 -m json.tool
```

Check that no placeholder remained unresolved:

```bash
sudo grep -i "unresolved" /var/log/ti-mirror.log
```

### 7. Configure Nginx

Create `/etc/nginx/sites-available/ti-mirror` with the following configuration. Replace placeholders with your real values:

```nginx
server {
    listen 80;
    listen 443 ssl;
    server_name 192.0.2.10 ti.example.local;   # Replace with real IP / FQDN

    # SSL Certificate Configuration (Optional, for Firewall integration)
    ssl_certificate     /etc/ssl/certs/www.pem;
    ssl_certificate_key /etc/ssl/private/www.key;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    location /feeds/ {
        allow 192.0.2.20;                       # Replace with Splunk SH IP
        allow 192.0.2.30;                       # Replace with Firewall IP
        allow 127.0.0.1;                        # For local testing
        deny all;

        alias /var/www/html/feeds/;
        autoindex on;
        autoindex_exact_size off;
        add_header Cache-Control "no-cache, must-revalidate";
    }

    location / {
        deny all;
    }
}
```

Enable and reload:

```bash
sudo ln -sf /etc/nginx/sites-available/ti-mirror /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

> **Production Note**
>
> In production, replace:
>
> - `192.0.2.10` with your TI-Mirror server IP.
> - `ti.example.local` with your internal DNS name.
> - `192.0.2.20` with the Splunk ES Search Head IP.
> - `192.0.2.30` with the Edge Firewall IP (if applicable).
>
> The ACL (`allow ...; deny all;`) is critical: it ensures only authorized hosts can fetch feeds.

### 8. Schedule automatic refresh

Add a cron job to refresh feeds every 6 hours:

```bash
sudo crontab -e
```

Then add:

```cron
0 */6 * * * /usr/bin/python3 /opt/ti-mirror/update_feeds.py >> /var/log/ti-mirror-cron.log 2>&1
```

---

## Configuration

### Environment variables (.env)

Secrets are stored in `/opt/ti-mirror/.env` and loaded by `python-dotenv`. The file is referenced from `update_feeds.py` via:

```python
ENV_FILE = BASE_DIR / ".env"
load_dotenv(dotenv_path=ENV_FILE, override=False)
```

Any `${VAR}` or `${VAR:-default}` in `feeds.yaml` / `suppression.yaml` is replaced at runtime.

### Feed Configuration (feeds.yaml)

All feed configuration lives in `feeds.yaml`. Each feed supports the following options:

| Option | Description |
|---|---|
| `url` | Source URL (may contain `${VAR}` placeholders) |
| `filename` | Output filename in `/var/www/html/feeds/` |
| `enabled` | `true` / `false` |
| `transform` | List of transforms to apply (`strip_comments`, `extract_iblocklist`, `feodo_extract_ip`, etc.) |
| `decompress` | `none` / `gzip` / `zip` |
| `accept_encoding` | `identity` / `gzip` |
| `keep_raw` | Keep the original download as `.raw` |
| `file_type` | `text` / `json` (for structure-aware suppression) |
| `notes` | Human-readable description |

**Available transforms:**

| Transform | Purpose |
|---|---|
| `strip_comments` | Remove lines starting with `#` |
| `strip_semicolon` | Remove lines starting with `;` |
| `strip_inline_semicolon` | Remove everything after `;` on a line |
| `extract_iblocklist` | Extract start IP from `name:start-end` |
| `feodo_extract_ip` | Extract `dst_ip` from Feodo CSV |
| `urlhaus_extract_url` | Extract URL from URLhaus CSV |
| `extract_cdn_ips` | Extract IP prefixes from CDN JSON (Google Cloud) |

### Suppression Configuration (suppression.yaml)

The suppression layer allows you to filter out known false positives before data reaches ES or the firewall. It supports:

- **Allowlist:** Items that should **never** enter the pipeline (e.g., internal IPs).
- **Denylist:** Items that are known false positives (e.g., Microsoft domains, CDN IPs).
- **CDN Feeds:** Automatically treated as denylist sources (e.g., Cloudflare, AWS).

**Supported indicator types:**

- IP (supports CIDR and single IPs)
- Domain (supports wildcards, e.g., `*.microsoft.com`)
- Hash (MD5, SHA1, SHA256)
- URL

**Example `suppression.yaml`:**

```yaml
allowlist:
  ip:
    - "10.0.0.0/8"
  domain:
    - "*.internal.company.local"

denylist:
  ip:
    - "9.9.9.9"
    - "1.1.1.1"
  domain:
    - "*.microsoft.com"
    - "*.windowsupdate.com"

cdn_feeds:
  - "cloudflare_ips"
  - "aws_ips"
  - "google_ips"
  - "azure_ips"
```

---

## Integrating with Splunk ES

For each feed, create a Data Source in Splunk ES:

```
Configure > Data Enrichment > Threat Intelligence Management
```

Use the following pattern. Replace the URL with your own TI-Mirror address.

**Example (IP feeds):**

| Field | Value |
|---|---|
| Name | `spamhaus_drop` |
| URL | `http://ti.example.local/feeds/spamhaus_drop.txt` |
| Type | `IP_Intel` |
| Parsing | `ip:$1` |
| Weight | `85` |
| Interval | `21600` (6 hours) |
| Max Age | `-30d` |
| Threat Intelligence | Yes |

**Example (Domain feeds):**

| Field | Value |
|---|---|
| Name | `cisco_top_1m` |
| URL | `http://ti.example.local/feeds/cisco_top_1m.csv.zip` |
| Type | `Domain_Intel` |
| Parsing | `domain:$2` |
| Weight | `20` |
| Interval | `21600` |
| Max Age | `-30d` |
| Threat Intelligence | No |

> **Production Note**
>
> In production, replace `ti.example.local` with your TI-Mirror FQDN or IP. Make sure the Search Head can resolve and reach this address (via `/etc/hosts` or internal DNS).

---

## Integrating with Edge Firewall

Feeds that contain only IP addresses (e.g., `spamhaus_drop.txt`) can be used in firewalls that support URL-based blocklists. Point the firewall to:

```
https://ti.example.local/feeds/spamhaus_drop.txt
```

> **Note:** Ensure the firewall IP is in the Nginx ACL (`allow` directive).

---

## Health Check

A `healthcheck.sh` script is included for quick diagnostics:

```bash
sudo bash /opt/ti-mirror/healthcheck.sh
```

It displays:

- Service status (Nginx, Cron, Logrotate)
- Feed metadata (`_metadata.json`)
- Recent errors
- Logrotate state
- Disk usage

---

## Security Notes

- **Never commit real credentials.** Secrets live in `.env` (not in `feeds.yaml`). The `.gitignore` already excludes `.env`, `feeds.yaml`, and `suppression.yaml`.
- **Use `.env.example` and `*.example.yaml` as templates.** They contain placeholders only (`YOUR_USERNAME`, `${IBLOCKLIST_USERNAME}`, etc.).
- **Restrict access with ACL.** The Nginx configuration should only allow the Splunk Search Head IP and Firewall IP.
- **Run as a dedicated user.** The downloader should run as a non-privileged user or via cron with appropriate permissions.
- **Audit your feeds.** Regularly review `_metadata.json` and logs for failed downloads.
- **Rotate credentials.** If you suspect a key leak, revoke it immediately at the provider (abuse.ch, iblocklist.com, etc.) and update `.env`.
- **`.env` permissions.** Set `chmod 600 .env` and ensure only the service user (or root, for cron) can read it.

---

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

---

## License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- [abuse.ch](https://abuse.ch) for Feodo, URLhaus, SSLBL, and MalwareBazaar.
- [Spamhaus](https://www.spamhaus.org) for the DROP list.
- [CINS](https://cinsscore.com) for the CINS Army list.
- [SANS ISC](https://isc.sans.edu) for DShield.
- [I-BlockList](https://www.iblocklist.com) for curated IP lists.
- [MITRE](https://attack.mitre.org) for ATT&CK.
- [CISA](https://www.cisa.gov) for KEV.

---

## Third-Party Data Sources & Terms

The **code** in this repository is licensed under the **Apache License 2.0**. However, the **data** downloaded by this tool comes from third-party sources, each with its own terms of use. Users are responsible for reviewing and complying with these terms, especially for commercial use.

### abuse.ch (Feodo, URLhaus, SSLBL, MalwareBazaar, ThreatFox)

- **Terms:** Access is provided free of charge for **non-commercial / non-profit** purposes, subject to fair use (query limits) and authentication (Auth-Key required).
- **Commercial Use:** Organizations with commercial needs may require a paid subscription managed by Spamhaus. The community API is not licensed for use in commercial products/services.
- **Action Required:** You must obtain your own Auth-Key from [auth.abuse.ch](https://auth.abuse.ch).

### Spamhaus DROP

- **Terms:** The DROP list is provided **free of charge** for filtering malicious traffic.
- **Restrictions:** The content is protected by copyright and database right. You may **not** use the "Spamhaus" name in any marketing, promotional, or commercial materials without permission.
- **Action Required:** No API key is needed for the DROP list itself.

### SANS ISC (DShield)

- **Terms:** Data is shared under a **Creative Commons Non-Commercial Share-Alike** license. You may use and share the data as long as you **do not resell it** and you **give credit** to SANS ISC.
- **Action Required:** No API key is needed.

### CINS Army

- **Terms:** CINS provides its blocklist for use in firewalls and security devices. It is intended for free use by the security community.
- **Action Required:** No API key is needed.

### Other Feeds (I-BlockList, etc.)

- **Terms:** These sources have their own policies. Please refer to their respective websites for terms of use and licensing before deploying in a commercial environment.
- **I-BlockList:** A free account is required to obtain personalized download URLs.

---

**Built for SOC teams who value control, transparency, and air-gapped security.**