---
title: Nginx - Reverse Proxy for Legacy PHP & WordPress Clients
aliases: [Nginx PHP-FPM, WordPress Nginx config, legacy PHP hosting, cPanel migration, WordPress behind Traefik, PHP-FPM pools, fastcgi_pass, WordPress Docker Coolify, Laravel Nginx, real IP Cloudflare Nginx]
type: deep-dive
domain: devops
tags: [domain/devops, type/deep-dive, topic/nginx, topic/php, topic/wordpress]
status: draft
created: 2026-11-29
updated: 2026-11-29
version_checked: "Nginx stable 1.30.x / mainline 1.31.x · PHP 8.4/8.5 (8.1 EOL 2025-12, 8.2 security-only) · WordPress 6.x · Traefik v3.7 · Coolify 4.x — 2026-11"
parent: "[[Nginx]]"
related: ["[[PHP - WordPress Hardening & Maintenance SOP]]", "[[Nginx - Caching & Performance Tuning]]", "[[Nginx - Security Hardening]]", "[[Coolify - One-Click Services & Compose Deployments]]", "[[Traefik - Middlewares, TLS & Routing]]", "[[Linux Essentials - Backups with restic & Off-Site Storage]]"]
---

# Nginx - Reverse Proxy for Legacy PHP & WordPress Clients

> [!info] Deep dive of [[Nginx]]

> [!abstract] TL;DR
> Many SME clients arrive with **WordPress/WooCommerce or legacy PHP apps** on cPanel shared hosting. The maintainable way to bring them onto your stack:
> - run **Nginx + PHP-FPM** (or the official `wordpress:php8.x-fpm` image + an Nginx sidecar) in **Docker on Coolify**;
> - put **Traefik** in front for TLS/routing, and **Cloudflare** for cache/WAF;
> - keep **per-site PHP-FPM pools and users** for isolation;
> - use FastCGI cache or Cloudflare APO for speed;
> - block PHP execution in uploads.
>
> **Key configs**:
> - `try_files $uri $uri/ /index.php?$args`;
> - `fastcgi_pass` to the FPM container;
> - **real client IP** from Traefik/Cloudflare (`set_real_ip_from` + `real_ip_header`);
> - deny `xmlrpc.php`/dotfiles.
>
> Legacy PHP versions (≤ 8.1) are **end-of-life**. Migration is the moment to upgrade, or to quote the risk clearly.

## Concept
| Component | Role | Notes |
|---|---|---|
| Traefik (Coolify proxy) | TLS, host routing | Nginx listens on plain HTTP inside the Docker network |
| Nginx | Static files, PHP routing, FastCGI cache, rules | One server block per site |
| PHP-FPM | Executes PHP | Pool per site (user, `pm.max_children`) |
| MariaDB/MySQL | WordPress DB | Separate container + backups ([[MySQL]]) |
| Redis (optional) | Object cache | `redis-cache` plugin |
| Cloudflare | CDN/WAF/APO | Cache HTML at edge for anonymous users |

**Hosting options**:

| Option | Pick it when… |
|---|---|
| Coolify WordPress one-click (Apache/Nginx image) | Simple brochure sites, quick wins |
| Custom compose (Nginx + FPM + MariaDB + Redis) | WooCommerce, performance tuning, custom plugins |
| Managed WP host (Kinsta/Cloudways/local MY hosts) | Client wants zero ops, budget allows |
| Keep cPanel | Low-value sites. Avoid inheriting maintenance liability |

## How It Works
```mermaid
flowchart LR
  U["Visitor"] --> CF["Cloudflare (cache, WAF)"]
  CF --> TR["Traefik (TLS, Host rule)"]
  TR --> NG["Nginx (site.conf)"]
  NG -->|"static files"| FS[("wp-content volume")]
  NG -->|"fastcgi_pass php:9000"| FPM["PHP-FPM pool (www-data/site user)"]
  FPM --> DB[("MariaDB")]
  FPM --> RD[("Redis object cache")]
```

## Practical Usage
**Compose** (Coolify "Docker Compose" resource):
```yaml
services:
  nginx:
    image: nginx:1.30-alpine
    volumes:
      - ./nginx/site.conf:/etc/nginx/conf.d/default.conf:ro
      - wp:/var/www/html:ro
    depends_on: [php]
    labels:
      - traefik.http.routers.client-wp.rule=Host(`client.my`) || Host(`www.client.my`)
      - traefik.http.services.client-wp.loadbalancer.server.port=80
  php:
    image: wordpress:php8.4-fpm-alpine
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_NAME: wp
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD}
    volumes: [wp:/var/www/html]
    deploy: { resources: { limits: { memory: 512m } } }
  db:
    image: mariadb:11.4
    environment: { MARIADB_DATABASE: wp, MARIADB_USER: wp, MARIADB_PASSWORD: ${DB_PASSWORD}, MARIADB_RANDOM_ROOT_PASSWORD: "1" }
    volumes: [db:/var/lib/mysql]
volumes: { wp: {}, db: {} }
```
**Nginx server block** (`nginx/site.conf`):
```nginx
server {
  listen 80;
  server_name client.my www.client.my;
  root /var/www/html;
  index index.php;
  client_max_body_size 64m;

  # real client IP (Traefik on Docker network; Cloudflare ranges if Traefik forwards CF headers)
  set_real_ip_from 172.16.0.0/12;
  real_ip_header X-Forwarded-For;
  real_ip_recursive on;

  location / { try_files $uri $uri/ /index.php?$args; }

  location ~ \.php$ {
    try_files $uri =404;
    fastcgi_split_path_info ^(.+\.php)(/.+)$;
    fastcgi_pass php:9000;
    fastcgi_index index.php;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_param HTTPS on;                       # TLS terminated upstream
    fastcgi_read_timeout 60s;
  }

  location ~* /wp-content/uploads/.*\.php$ { deny all; }   # no PHP execution in uploads
  location = /xmlrpc.php { deny all; }
  location ~ /\.(?!well-known) { deny all; }
  location ~* \.(css|js|jpg|jpeg|png|gif|webp|svg|woff2)$ { expires 30d; access_log off; }
}
```
**WordPress behind a TLS-terminating proxy** (`wp-config.php`):
```php
if (($_SERVER['HTTP_X_FORWARDED_PROTO'] ?? '') === 'https') { $_SERVER['HTTPS'] = 'on'; }
define('FORCE_SSL_ADMIN', true);
define('DISALLOW_FILE_EDIT', true);          // no theme/plugin editor in wp-admin
```
**Migration from cPanel** (outline):
```bash
# on old host: export DB + wp-content
mysqldump --single-transaction -u user -p dbname > wp.sql
tar czf wp-content.tgz public_html/wp-content
# on new stack: import, then search-replace URLs if domain/protocol changes
docker compose exec php wp search-replace 'http://client.my' 'https://client.my' --all-tables --allow-root
```
**Wrong way**:
```text
❌ Redirect loops: WordPress forces https while seeing http from Traefik → set HTTPS via X-Forwarded-Proto
❌ PHP 7.4/8.0 images "because the theme needs it"    → unpatched runtime; quote an upgrade instead
❌ Shared wp-content volume writable by Nginx and PHP across sites → one hacked site infects others
❌ No backups of uploads volume (only DB)             → lost media after server failure
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| One compose stack per site (own DB, volumes, limits) | Client WordPress sites | Many sites in one container/DB user |
| Nginx read-only mount + PHP writable only where needed | Security | Everything writable |
| FastCGI cache or Cloudflare APO for anonymous traffic | Performance | Uncached PHP for every page view ([[Nginx - Caching & Performance Tuning]]) |
| WP-CLI for updates/search-replace | Maintenance | Manual DB edits |
| Monthly maintenance SOP (updates, backups, scans) | Retainers | Install-and-forget ([[PHP - WordPress Hardening & Maintenance SOP]]) |
| Staging copy for plugin updates | WooCommerce | Updating plugins directly on live stores |

## Performance & Trade-offs
- **PHP-FPM sizing**: `pm.max_children ≈ (RAM for PHP) / (avg process size, ~60–120 MB for WP)`. Too high causes swapping, too low causes 502s under load ([[Linux Essentials - Performance Troubleshooting with top, vmstat & iostat]]).
- **Caching**: page cache (FastCGI/APO) handles anonymous traffic. WooCommerce carts/checkout must bypass cache.
- **Nginx vs Apache images**: the official `wordpress:apache` image is simplest (no sidecar). Nginx + FPM gives more control and lower memory per request.
- **Behind Traefik**: an extra hop, negligible. Avoid double compression and conflicting headers between layers.

## Tips & Reminders
> [!tip] In ZP's stack
> - **Business model**: WordPress maintenance retainers (updates, backups, uptime, security) are steady recurring revenue, but price the liability. Plugins are the main breach source. Document what's covered in the SLA ([[PHP - WordPress Hardening & Maintenance SOP]]).
> - **Coolify**: use one-click WordPress for brochure sites, and a custom compose for WooCommerce/performance-sensitive sites. Back up volumes + DB with restic off-site ([[Linux Essentials - Backups with restic & Off-Site Storage]]).
> - **Consider Astro**: for brochure sites that rarely change, a rebuild in Astro + a headless CMS removes most of the WordPress maintenance burden ([[Astro]]).

- Set Cloudflare to cache static assets and bypass `/wp-admin` and WooCommerce dynamic paths.
- Rate-limit `/wp-login.php` (Cloudflare or Nginx `limit_req`) ([[Nginx - Security Hardening]]).
- Keep PHP on a supported version (8.3+), and test plugins on staging before upgrading.
- Monitor uptime and TLS expiry per site.

## Version Notes
| Date / version | Change relevant here |
|---|---|
| PHP 8.1 | EOL 2025-12-31 |
| PHP 8.2 | Security fixes only until 2026-12-31 |
| PHP 8.4 (2024-11) / 8.5 (2025-11) | Current supported lines |
| WordPress 6.x | Recommends PHP 8.3+ |
| Nginx 1.30 stable / 1.31 mainline | Current ([[Nginx]]) |

> [!warning] Unverified — check before relying on this
> Exact PHP support dates, the WordPress-recommended PHP version, and current official `wordpress` image tags weren't verified this run. Check php.net/supported-versions and Docker Hub.

## Critical Issues & Gotchas
> [!danger] Inheriting compromised or end-of-life sites
> Migrating a cPanel WordPress site often means inheriting malware, nulled plugins, abandoned themes and PHP 7.x dependencies. Once it's on your server, you own the incident when it's exploited. Scan before migrating, document the site's condition, quote remediation/upgrades separately, and refuse to host sites you can't keep patched.

> [!danger] One hacked site compromises the server
> Shared volumes, shared DB users, writable code directories and PHP execution in uploads let an attacker pivot from one WordPress site to others on the same VPS. Isolate each site (own containers, DB, volumes, resource limits), mount code read-only where possible, and block PHP execution in uploads ([[Docker - Container Hardening, Rootless & Seccomp]]).

- **Mixed content** after HTTPS migration needs `wp search-replace`, not manual edits.
- **Cron**: disable WP-Cron's per-request trigger (`DISABLE_WP_CRON`) and run `wp cron event run` via a scheduled task.
- **Email from WordPress** (contact forms) needs SMTP via a transactional provider, not PHP `mail()` ([[Supabase - Transactional Email, Auth SMTP & Deliverability]]).
- **File permissions** on volumes: match the container user IDs (www-data 82 on Alpine, 33 on Debian).

## Related
- [[Nginx]]
- [[PHP - WordPress Hardening & Maintenance SOP]] — WordPress-specific hardening and SOP
- [[Nginx - Caching & Performance Tuning]] — FastCGI cache details
- [[Nginx - Security Hardening]] — rate limits and headers
- [[Coolify - One-Click Services & Compose Deployments]] — deploying stacks on Coolify
- [[Traefik - Middlewares, TLS & Routing]] — TLS termination and forwarded headers

## References
- https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html
- https://developer.wordpress.org/advanced-administration/server/web-server/nginx/
- https://hub.docker.com/_/wordpress
- https://www.php.net/supported-versions.php
- https://nginx.org/en/docs/http/ngx_http_realip_module.html
