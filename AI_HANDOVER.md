# AI Handover - Novoboard

Stand: 2026-09-14
Repo-Struktur: Infrastruktur-Repo im Root und separates App-Repo unter `projekt/`.
Basis fuer diese Uebergabe: aktueller Projektstand plus Git-Historie rund um die letzten Produktiv-/Build-Aenderungen.

> **Pflichtregeln fuer alle Agenten (menschlich + KI):** siehe `AGENTS.md` im Repo-Root.
> Architektur und Lagebeschreibung stehen hier. Konkrete Workflows, Pflicht-Sonden und
> Schema-Konventionen sind in AGENTS.md verankert und gehen bei Konflikt vor.

## Zweck des Projekts

Novoboard ist ein webbasiertes On- und Offboarding-Management-System fuer Organisationen mit Mandantenstruktur.
Die Anwendung deckt den kompletten Ablauf rund um Benutzer, Rollen, LDAP/AD-Anbindung, Prozesssteuerung, Checklisten, Dokumentenerzeugung und Benachrichtigungen ab.

Zielbild:
- ein zentrales System fuer mehrere Mandanten
- Superadmin-Ebene fuer globale Verwaltung
- Mandanten-Ebene fuer operative On-/Offboarding-Prozesse
- automatisierte Hintergrundjobs fuer Mailversand, LDAP-Scans und Benachrichtigungen

## Architektur

### Grobaufbau

- `projekt/` enthaelt die eigentliche PHP-Anwendung
- `docker/` enthaelt Produktions-Container, DB-Init und Nginx-Konfiguration
- `docker-compose.yml` orchestriert die produktionsnahe Laufzeit
- `storage/` haelt Laufzeit-/Versionsinformationen

### Laufzeitmodell

Produktiv laeuft das System als Docker-Stack mit vier Diensten:

- `db`: MariaDB-Container auf Basis des eigenen DB-Images
- `php`: PHP-FPM-Container
- `cron`: Container fuer periodische Jobs
- `nginx`: Reverse Proxy / Webserver

Wichtige Laufzeitpunkte:
- Nginx zeigt direkt auf `/var/www/html/public`
- PHP-FPM laeuft in einem eigenen Container
- die DB wird ueber den Compose-Service-Namen `db` angesprochen
- der PHP-Container fuehrt beim Start Migrations aus

### Code-Struktur in `projekt/`

- `public/`: Web-Controller, UI, Adminseiten, Login, Setup, API, Druck/PDF
- `src/`: gemeinsame Klassen fuer DB, Mail, LDAP, PDF/Utilities
- `bin/`: CLI-Skripte fuer Migrations und Cron-Jobs
- `config/`: SQL-Definitions- und Seed-Dateien

### Zentrale Fachbausteine

- `Db::conn()` kapselt den DB-Zugriff als Singleton und liest ENV/.env
- `LdapAuth` authentifiziert gegen LDAP/AD und mappt AD-Subcodes auf lesbare Fehler
- `Mailer` baut tenant-spezifische PHPMailer-Instanzen und queued/sendet ueber `email_queue`
- `migrate.php` ist die operative Schema-Migration fuer laufende Systeme
- `footer.php` ermittelt die sichtbare Version ueber Git, dann `storage/version.txt`, dann `APP_VERSION`

## Aktueller Entwicklungsstand

Der Stand ist funktional produktionsnah, aber noch klar im RC-/laufenden-Hardening-Modus.
Aktuell sind vor allem folgende Punkte aktiv oder wichtig:

- Produktionscontainer und Entry-Flow sind wiederhergestellt
- Nginx und PHP-FPM haben PDF-/FastCGI-Tuning fuer laengere Requests
- DB-Init-Schema fuer frische Instanzen ist vorhanden
- Schema-Migrationen loesen bekannte Datenprobleme idempotent
- Versionierung wird in der UI angezeigt und aus Git bevorzugt abgeleitet
- das Setup fuer den ersten Superadmin ist eingebaut

Die Anwendung ist kein leeres Geruest mehr. Sie enthaelt:
- Login und Setup
- Mandanten- und Benutzerverwaltung
- Rollen/Rechte
- LDAP/AD-Anbindung
- Checklisten/Templates/Bundles
- Prozess- und Dokumentenlogik
- Mail-Queue und Cron-Jobs

## Zuletzt geaenderte Dateien und warum

Diese Aenderungen sind aus der aktuellen Git-Historie die wichtigsten:

- `docker/php/entrypoint.sh`
  - wieder eingefuehrt, damit der PHP-Container vor `php-fpm` Composer-Bootstrap und DB-Migration ausfuehrt
  - stellt sicher, dass produktive Starts nicht an fehlendem Vendor-Setup scheitern

- `docker/php/Dockerfile.prod`
  - baut das PHP-Image mit den benoetigten Extensions und Werkzeugen
  - enthaelt `qpdf` fuer PDF-Verarbeitung
  - kopiert den Projektcode ins Image und fuehrt `composer install` im Build aus

- `docker/nginx/default.conf`
  - Nginx-Tuning mit laengeren `fastcgi_*_timeout`-Werten
  - wichtig fuer laengere PDF-/Report-Generierung

- `docker/db/init/10-schema.sql`
  - komplette DB-Erstinitialisierung fuer frische produktive Instanzen
  - enthaelt die aktuelle Tabellenstruktur inklusive dedupe-sicherem `offboarding_suggestions`-Key

- `projekt/bin/migrate.php`
  - laufende Schema-Migrationen, die bestehende Systeme schrittweise anheben
  - entfernt Dubletten und setzt den eindeutigen Key `uniq_tenant_sam` fuer Offboarding-Vorschlaege

- `docker-compose.yml`
  - produktiver Stack nutzt Docker-Hub-Images
  - DB-Persistenz ueber Volume, Ports und Healthchecks sind fest verdrahtet

- `.env.example`
  - dokumentiert die relevanten Laufzeit- und Passwortparameter
  - Version/Session/Auth-Defaults sind dort jetzt sichtbar

- `README.md`
  - Installations- und Updatepfad fuer Docker wurde nachgeschliffen
  - Projektrahmen, Start- und Update-Workflow sind dort beschrieben

## Wichtige technische Entscheidungen

- Docker-first statt bare-metal-first
  - Produktivfluss basiert auf Compose und Image-Builds/Tags

- PHP 8.3 + Composer + MariaDB als Kernstack
  - in `composer.json` sind u. a. `phpmailer/phpmailer`, `vlucas/phpdotenv` und `mpdf/mpdf` gesetzt

- Mehrmandantenfaehigkeit ist fachlich zentral
  - fast alle Admin- und Prozessdaten sind tenant-gebunden

- LDAP/AD ist erstklassiger Auth-Pfad
  - lokales Login und LDAP sind parallel vorgesehen
  - AD-Fehlercodes werden in menschenlesbare Meldungen uebersetzt

- Mailversand ist entkoppelt
  - Anwendung schreibt in `email_queue`
  - Cron-Worker verschickt spaeter

- Schema ist migrationsfaehig
  - frische Instanzen erhalten `docker/db/init/10-schema.sql`
  - laufende Systeme werden ueber `projekt/bin/migrate.php` angehoben

- Version wird automatisch priorisiert aus Git angezeigt
  - wenn Git verfuegbar ist, gewinnt `git describe`
  - Fallbacks: `storage/version.txt`, dann `APP_VERSION`

## Aktueller Workflow / relevante Ablaeufe

### Starten

- `cp .env.example .env`
- relevante DB-/App-/SMTP-Werte in `.env` setzen
- `docker compose up -d`
- Webzugriff standardmaessig ueber `http://localhost:8091`

### Update

- neue Images ziehen oder lokal neu bauen
- `docker compose pull`
- `docker compose up -d`
- bei Codeaenderungen im Image-Build: `docker compose build` und danach `up -d`

### Erstinstallation / Setup

- `public/index.php` prueft, ob ein globaler User existiert
- wenn kein Superadmin vorhanden ist, geht es nach `setup.php`
- `setup.php` legt den ersten globalen Superadmin an und verknuepft ihn mit Rolle `role_id = 1`

### Login

- Login unterscheidet lokale Benutzer und LDAP/AD
- `auth_throttle`/Passwortregeln werden tenant- und env-gestuetzt ausgewertet
- bei Erfolg wird Session- und ggf. Remember-Token-Logik gesetzt

### Hintergrundjobs

Wichtige CLI-Skripte:
- `projekt/bin/worker_send_mail.php`
- `projekt/bin/ldap_scan.php`
- `projekt/bin/process_due_notifications.php`
- `projekt/bin/task_reminder_notifications.php`
- `projekt/bin/cleanup_old_processes.php`

### UI / Navigation

- `public/includes/header.php` baut die Navigation dynamisch nach Rolle/Mandant
- `public/includes/footer.php` zeigt Versionsstand und Datenschutzkontakt an

## Wichtige Konfigurationen und Abhaengigkeiten

### Composer / PHP

Aus `projekt/composer.json`:
- PHP `^8.3`
- `phpmailer/phpmailer`
- `vlucas/phpdotenv`
- `mpdf/mpdf`
- Extensions: `pdo`, `mbstring`, `iconv`, `ldap`, `json`

### Relevante ENV-Parameter

Basis-Parameter:
- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASS`
- `DB_ROOT_PASS`

App-Parameter:
- `APP_VERSION`
- `SESSION_NAME`
- `APP_ENV`
- `AUTH_MAX_ATTEMPTS`
- `AUTH_LOCK_MINUTES`

Passwortpolicy:
- `PW_MIN_LENGTH_SUPERADMIN`
- `PW_REQUIRE_*_SUPERADMIN`
- `PW_MIN_LENGTH_ADMIN`
- `PW_REQUIRE_*_ADMIN`

SMTP / Mail:
- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_SECURE`
- `SMTP_USER`
- `SMTP_PASS`
- `SMTP_FROM_ADDR`
- `SMTP_FROM_NAME`
- `SMTP_REPLY_TO_ADDR`
- `SMTP_REPLY_TO_NAME`

### Wichtige Docker-Pfade

- Compose nutzt `docker/db/data` als persistentes DB-Volume
- PHP-Image erwartet Projektcode unter `/var/www/html`
- Nginx zeigt auf `/var/www/html/public`

## Dinge, die nicht zurueckgebaut oder leichtfertig geaendert werden sollen

- `docker/php/entrypoint.sh`
  - nicht entfernen; ohne ihn fehlen Composer-Bootstrap und Migrationsstart im Container-Start

- `docker/php/Dockerfile.prod`
  - die Extension-/Tool-Kombi nicht zerlegen; `qpdf`, LDAP, GD, intl, zip, mbstring sind fuer den aktuellen Funktionsumfang relevant

- `docker/nginx/default.conf`
  - die langen FastCGI-Timeouts nicht zurueckdrehen, solange PDF-Generierung und Report-Requests lang laufen koennen

- `projekt/bin/migrate.php`
  - nicht in eine nicht-idempotente Migration umbauen
  - die Bereinigung von `offboarding_suggestions`-Duplikaten und der Key `uniq_tenant_sam` sollen bleiben

- `public/index.php` / `public/setup.php`
  - Setup-Gating fuer den ersten globalen User beibehalten

- `public/includes/footer.php`
  - Versionsermittlung ueber Git / Fallbacks nicht vereinfachen, ohne den Deploy-Weg mitzudenken

- `docker-compose.yml`
  - Service-Namen, Healthchecks und Port-Mapping sind aktuell mit dem restlichen Stack verzahnt

- `storage/version.txt`
  - nur anfassen, wenn der Release-/Packaging-Workflow bewusst darauf umgestellt wird

- `.env`
  - lokale Secrets nicht committen und nicht zur Vorlage machen

## Bekannte Probleme und offene Punkte

- Keine sichtbare Testsuite oder CI-Pipeline im Repo
  - Validierung laeuft aktuell vor allem ueber Docker-Start, Migration und manuelle UI-/Cron-Checks

- Versionsquelle kann auseinanderlaufen
  - `footer.php` bevorzugt Git, aber `storage/version.txt` ist als Fallback vorhanden
  - der Dateistand kann vom aktuellen HEAD abweichen

- `projekt/config/10-schema.sql` und `docker/db/init/10-schema.sql` muessen inhaltlich zusammen bleiben
  - Schema-Init und laufende Migration koennen sich sonst auseinanderentwickeln
  - bei Aenderungen immer beide Pfade mitdenken

- Erst-Setup ist bewusst schlank
  - `setup.php` arbeitet fuer den Initial-User ohne CSRF-Hartung

- Es gibt leere Legacy-Pfade unter `projekt/src/HildebrandIT/NovoBoard/`
  - diese sind 0-Byte-Dateien und offenbar Altlasten/Platzhalter
  - nicht blind loeschen, solange nicht klar ist, ob sie fuer Packaging/Kompatibilitaet benoetigt werden

- Produktions-Compose nutzt `latest`
  - fuer Reproduzierbarkeit sind feste Tags langfristig besser, aktuell aber Teil des bestehenden Workflows

## Schema-Drift-Werkzeuge (Stand: 2026-09-14)

Kanonische Werkzeuge:

- `projekt/bin/schema_probe.php`: kritische Strukturmarker in beiden Init-Schemas
- `projekt/bin/schema_diff.php`: normalisierter Statement-Vergleich beider Init-Schemas
- `projekt/bin/validate_drift_fix.php`: Unique-Index-Pruefung gegen eine laufende DB
- `projekt/bin/migrate.php`: versionierte, idempotente Migrationen fuer laufende Systeme

Die Infrastruktur und die Anwendung sind getrennte Git-Repositories. Die
repo-uebergreifenden Sonden laufen deshalb lokal im gemeinsamen Arbeitsbaum.
`NOVOBOARD_DOCKER_SCHEMA` kann auf die Docker-Schemadatei zeigen, wenn die
Verzeichnisse anders angeordnet sind.

```bash
php projekt/bin/schema_probe.php
php projekt/bin/schema_diff.php
docker compose exec php php /var/www/html/bin/validate_drift_fix.php
```

Der Notification-Drift wird ohne nachgelagerte Direkt-SQL-Dateien geloest:

- Beide `10-schema.sql` enthalten dieselben Tabellen und Unique Keys.
- Migration `2026-09-notification-unique-indexes` zieht fehlende Keys nach.
- Gleichwertige Unique Keys werden anhand ihrer Spalten erkannt, nicht am Namen.
- Tabellen werden nicht mehr waehrend eines Web-Requests erzeugt.

## Konkrete naechste sinnvolle Arbeitsschritte

1. Reproduzierbare Image-Tags statt `latest` im Produktions-Compose verwenden.
2. Smoke-Checks fuer Login, Setup, Mail-Queue und LDAP-Scan ausbauen.
3. Leere Legacy-Pfade unter `projekt/src/HildebrandIT/NovoBoard/` erst nach
   Packaging- und Autoload-Pruefung entfernen.

## Kurzfazit

Der Kern des Systems laeuft als Docker-basiertes PHP/MariaDB-Mandantensystem.
Schema-Aenderungen werden ueber synchronisierte Init-Dateien und eine separate,
versionierte Migration ausgerollt. Direkt-SQL- und temporaere Drift-Artefakte
gehoeren nicht zum Releasepfad.
