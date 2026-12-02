# wp-int-KPA – Lokale WordPress-Entwicklungsumgebung

Lokale Entwicklungs- und Integrationsplattform für das WordPress-Intranet des Kunden.
Entwicklung und Konfiguration finden hier statt – **nicht** mehr am produktiven System.
Seit der Erweiterung laufen alle Dienste hinter einem **Reverse Proxy (Nginx Proxy Manager)**:
erreichbar über Subdomains, nur noch per **HTTPS**, phpMyAdmin zusätzlich mit **Passwortschutz**.

**Team KPA:** Eren Kesik, Christofer Pütz, Wissam Alsafori

## Kurzanleitung

1. **Docker Desktop** installieren und starten (unten links muss „Engine running“ stehen).
2. **Repository herunterladen:** Terminal öffnen und eingeben:
   ```bash
   git clone https://github.com/BKUerdingen/wp-int-KPA.git
   cd wp-int-KPA
   ```
3. **Zugangsdaten anlegen:** Die Datei `.env.example` kopieren und die Kopie `.env` nennen
   (`copy .env.example .env`). In der `.env` alle Passwörter (`..._PASSWORD`) durch eigene ersetzen.
4. **Starten:**
   ```bash
   docker compose up -d
   ```
   Beim ersten Mal dauert es etwa 1–2 Minuten, bis alles läuft.
5. **Proxy einrichten (einmalig):** http://localhost:81 öffnen, Admin-Konto anlegen und die vier Proxy-Hosts
   wie unter [Proxy-Hosts einrichten](#proxy-hosts-einrichten) beschrieben anlegen.
6. **Im Browser öffnen:**
   - WordPress: https://wp.localhost
   - phpMyAdmin: https://pma.localhost (erst Basic-Auth, dann DB-Anmeldung mit `DB_USER`/`DB_PASSWORD`)
   - Wiki: https://wiki.localhost
   - Grafana: https://grafana.localhost (Anmeldung mit `GRAFANA_ADMIN_USER`/`GRAFANA_ADMIN_PASSWORD`)
   - Proxy-Verwaltung: http://localhost:81
7. **Arbeiten:** Eigene Plugins und Themes in `wordpress/wp-content/plugins` bzw. `themes` ablegen – sie sind sofort in WordPress sichtbar.
8. **Beenden:**
   ```bash
   docker compose down
   ```
   Die Daten bleiben erhalten und sind beim nächsten `docker compose up -d` wieder da.

**Probleme?**
- *Port 80, 443 oder 81 belegt:* anderes Programm (z. B. IIS, Skype, XAMPP) beenden.
- *Browser meldet „Nicht sicher“:* normal beim selbstsignierten Zertifikat, siehe [HTTPS](#https--ssl).
- *„Virtualization support not detected“:* Als Administrator `wsl --install --no-distribution` ausführen und den PC neu starten.
- *Alles zurücksetzen (löscht alle Datenbanken!):* `docker compose down -v`

## Aufbau

| Service | Image | Aufgabe | Erreichbar unter |
|---|---|---|---|
| `npm` | `jc21/nginx-proxy-manager:2` | Reverse Proxy mit Weboberfläche, HTTPS, Zugriffsschutz | Ports **80**, **443**, **81** (UI) |
| `npm-db` | `mariadb:10.5` | Datenbank **nur** für den Proxy Manager | nur intern |
| `wordpress` | `wordpress:6-php8.3-apache` | WordPress 6 mit PHP 8.3 / Apache | https://wp.localhost → `wordpress:80` |
| `db` | `mariadb:11.4` | Datenbank für WordPress | nur intern (`db:3306`) |
| `phpmyadmin` | `phpmyadmin:5.2` | Datenbank-Verwaltung im Browser | https://pma.localhost → `phpmyadmin:80` |
| `wiki` | `requarks/wiki:2` | Internes Wiki (Wiki.js, SQLite) | https://wiki.localhost → `wiki:3000` |
| `grafana` | `grafana/grafana-oss:11.3.0` | Monitoring-Dashboards | https://grafana.localhost → `grafana:3000` |

- **Netzwerk:** Alle Dienste (inkl. NPM) laufen im gemeinsamen Docker-Netzwerk **`wp-net`**
  (`networks: default: name: wp-net`). Der Proxy erreicht die Dienste darüber per Containername.
- **Ports:** Nur der Proxy veröffentlicht Ports (80, 443, 81). Alle anderen Services haben **kein** `ports:` mehr.
- **Abhängigkeiten:** `db` und `npm-db` haben einen Healthcheck. WordPress/phpMyAdmin bzw. NPM starten erst,
  wenn ihre Datenbank „healthy“ ist (`depends_on` mit `condition: service_healthy`).
- **Persistenz:** Named Volumes `db_data`, `npm_db_data`, `wiki_data`, `grafana_data`; NPM-Konfiguration und
  Zertifikate liegen in `proxy/data` und `proxy/letsencrypt` (Bind-Mounts).
- **Sync Host ↔ Container:** `./wordpress/wp-content` ist per Bind-Mount nach `/var/www/html/wp-content` eingebunden.
- **Sicherheit:** Zugangsdaten stehen nur in der lokalen `.env`; sie und die Laufzeitdaten in `proxy/` kommen per
  `.gitignore` nicht ins Repository.

## Warum keine Ports mehr?

Früher hatte jeder Dienst einen eigenen Port (WordPress 8080, phpMyAdmin 8081 …). Das wird mit jedem neuen Tool
unübersichtlich. Jetzt nimmt **nur der Reverse Proxy** Anfragen an – auf den Standardports 80 (HTTP) und 443 (HTTPS).
Er schaut auf den **Hostnamen** der Anfrage (z. B. `wiki.localhost`) und leitet sie im Docker-Netzwerk an den passenden
Container weiter (`wiki:3000`). Vorteile:

- Man merkt sich Namen statt Portnummern, jeder Dienst hat seine eigene Subdomain.
- HTTPS, Weiterleitung von HTTP auf HTTPS und Passwortschutz werden **an einer Stelle** eingerichtet.
- Die Dienste sind von außen nicht mehr direkt erreichbar, nur über den Proxy – weniger Angriffsfläche.

`*.localhost` zeigt in allen aktuellen Browsern automatisch auf den eigenen Rechner, ein Eintrag in der
`hosts`-Datei ist nicht nötig.

## Projektstruktur

```
wp-int-KPA/
├─ docker-compose.yml
├─ .env.example
├─ README.md
├─ KI_PROMPTS.md
├─ proxy/
│  ├─ data/          (NPM-Konfiguration, wird vom Container erstellt)
│  └─ letsencrypt/   (Zertifikate, wird vom Container erstellt)
├─ wordpress/
│  └─ wp-content/
│     ├─ plugins/   (eigene Plugins)
│     ├─ themes/    (Child-Theme optional)
│     └─ uploads/   (Medien, nicht versioniert)
├─ docs/screenshots/
└─ .gitignore
```

## Proxy-Hosts einrichten

In der NPM-Oberfläche (http://localhost:81) unter **Hosts → Proxy Hosts → Add Proxy Host**:

| Domain | Scheme | Forward Hostname | Forward Port | Access List |
|---|---|---|---|---|
| `wp.localhost` | http | `wordpress` | 80 | Public |
| `pma.localhost` | http | `phpmyadmin` | 80 | **phpMyAdmin Basic-Auth** |
| `wiki.localhost` | http | `wiki` | 3000 | Public |
| `grafana.localhost` | http | `grafana` | 3000 | Public |

Bei allen: *Block Common Exploits* und *Websockets Support* an. Als Forward Hostname wird der **Servicename** aus
der `docker-compose.yml` eingetragen – im gemeinsamen Netzwerk `wp-net` löst Docker ihn automatisch auf.

### HTTPS / SSL

Let's Encrypt kann für `*.localhost` keine Zertifikate ausstellen (die Domain ist nicht öffentlich erreichbar).
Deshalb nutzen wir ein **selbstsigniertes Zertifikat** für alle vier Subdomains:

```bash
openssl req -x509 -nodes -newkey rsa:2048 -days 825 \
  -keyout localhost.key -out localhost.crt -subj "/CN=KPA lokale Entwicklung" \
  -addext "subjectAltName=DNS:wp.localhost,DNS:pma.localhost,DNS:wiki.localhost,DNS:grafana.localhost"
```

In NPM unter **SSL Certificates → Add SSL Certificate → Custom** hochladen (Name „KPA lokal (self-signed)“).
Dann in jedem Proxy-Host im Reiter **SSL** dieses Zertifikat wählen und **Force SSL** (Auto-Redirect HTTP → HTTPS)
sowie **HTTP/2 Support** einschalten. Der Browser zeigt bei einem selbstsignierten Zertifikat „Nicht sicher“, die
Verbindung ist trotzdem verschlüsselt. Schlüssel und Zertifikat gehören nicht ins Repository.

### Access Control (phpMyAdmin)

Unter **Access Lists → Add Access List** eine Liste „phpMyAdmin Basic-Auth“ mit einem Benutzer und Passwort
anlegen (Reiter *Authorization*) und sie im Proxy-Host `pma.localhost` als **Access List** auswählen.
Beim Aufruf von https://pma.localhost erscheint dann zuerst die Passwortabfrage des Browsers.

## Test

Getestet am 02.12.2026 mit Docker Engine 29.8.0 und Nginx Proxy Manager 2.17.1:

| Aufruf | Ergebnis |
|---|---|
| `docker compose up -d` | alle 7 Container laufen, `db` und `npm-db` *healthy*, nur `npm` hat Ports nach außen |
| http://wp.localhost | 301 → https://wp.localhost |
| https://wp.localhost | WordPress-Installer erscheint |
| https://pma.localhost | Passwortabfrage (401) erscheint |
| https://wiki.localhost | Wiki.js erreichbar (Einrichtungsseite) |
| https://grafana.localhost | Grafana-Dashboard nach Anmeldung |
| http://localhost:8080 | nicht mehr erreichbar (Port nicht mehr gemappt) |

### Proxy Manager: Proxy-Hosts

![Proxy-Hosts](docs/screenshots/npm-proxy-hosts.jpg)

### Proxy-Host-Konfiguration (pma.localhost: Details und SSL)

![Proxy-Host Details](docs/screenshots/npm-proxy-host-details.jpg)
![Proxy-Host SSL](docs/screenshots/npm-proxy-host-ssl.jpg)

### Dienste über HTTPS

WordPress – https://wp.localhost
![WordPress über HTTPS](docs/screenshots/https-wordpress.png)

phpMyAdmin – https://pma.localhost (Passwortabfrage)
![phpMyAdmin Passwortabfrage](docs/screenshots/https-phpmyadmin-passwortabfrage.png)

Wiki – https://wiki.localhost
![Wiki über HTTPS](docs/screenshots/https-wiki.png)

Grafana – https://grafana.localhost
![Grafana über HTTPS](docs/screenshots/https-grafana.png)

## Git-Workflow

1. Änderungen auf einem Feature-Branch (`feature/...`)
2. Pull Request gegen `main`
3. Review durch ein Teammitglied (`main` ist geschützt, mindestens 1 Review nötig)
4. Nach Freigabe Merge in `main`, optional Tag (z. B. `v0.2.0`)
