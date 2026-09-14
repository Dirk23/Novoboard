# AGENTS.md - Agent Operating Manual

Stand: 2026-08-28
Geltungsbereich: Alle Aenderungen am Novoboard-Repo, gleich ob durch
menschliche Entwickler:innen oder KI-Agenten.

Diese Datei ist die Single Source of Truth fuer **wie** am Repo
gearbeitet wird. Sie ergaenzt die Architektur-Beschreibung in
AI_HANDOVER.md um **konkrete Regeln und Workflows**.

---

## 1. Schema-Aenderungen (Database Schema)

Schema-Definitionen leben in **drei** Quellen, die konsistent
gehalten werden muessen:

| Quelle                                          | Wann sie laeuft                          |
|-------------------------------------------------|------------------------------------------|
| `docker/db/init/10-schema.sql`                  | Frischer Container-Start (DB-Init)       |
| `projekt/config/10-schema.sql`                  | Bare-Metal-Setup / Doku-Quelle           |
| `projekt/bin/migrate.php`                       | Laufende Systeme (idempotente Migration) |

Jede Schema-Aenderung muss in **allen drei** Quellen konsistent
umgesetzt werden. Es gibt keine Ausnahmen.

### Regel 1.1: Eindeutige Schluessel NIEMALS nur in CREATE TABLE

Wenn eine Migration einen Unique Key anlegt, MUSS sie ihn zusaetzlich
als **separaten `ensureUniqueIndex(...)`-Aufruf** hinzufuegen -
unabhaengig davon, ob die Tabelle bereits existieren koennte.

**Hintergrund:** `ensureTable()` ueberspringt `CREATE TABLE`, wenn
die Tabelle bereits existiert (Pruefung via
`information_schema.TABLES`). Folge ohne separate Absicherung: Auf
einer DB, die bereits die Tabelle aus dem Init hat, wird der Unique
Key **nie** angelegt -> silent integrity bug.

**Smell zum Aufspueren:**
```php
ensureTable($pdo, 'irgendwo', "CREATE TABLE `irgendwo` ( ... UNIQUE KEY `foo` ...)");
```
Jedes solche Vorkommen muss von einem folgenden
`ensureUniqueIndex($pdo, 'irgendwo', 'foo', [...])` begleitet werden.

### Regel 1.2: Jede Schema-Migration ist idempotend

Jeder Block in `projekt/bin/migrate.php` muss bei wiederholtem Lauf
sicher sein. Nutze die vorhandenen Helper:

- `ensureTable($pdo, $name, $createSql)`
- `ensureColumn($pdo, $table, $column, $definition)`
- `ensureIndex($pdo, $table, $name, $sql)`
- `ensureUniqueIndex($pdo, $table, $name, $columns)`
- `ensureEnumContains($pdo, $table, $column, $definition, $needle)`

Sie pruefen via `information_schema`, ob die Aenderung noetig ist.

### Regel 1.3: Jede Schema-Migration hat eine eindeutige Versions-ID

Format: `YYYY-MM-kurzbeschreibung` (z. B. `2026-09-add-ldap-groups`).

```php
$schemaVersion = '2026-09-mein-feature';
if (!schemaVersionApplied($pdo, $schemaVersion)) {
    // ... ensureTable / ensureColumn / ...
    markSchemaVersion($pdo, $schemaVersion);
}
```

Bereits angewendete Versionen stehen in der Tabelle `schema_migrations`
(selbst ueber `ensureSchemaMigrationsTable($pdo)` angelegt).

### Regel 1.4: Keine DROP TABLE / DROP COLUMN ohne Backup-Konzept

Destruktive Operationen brauchen:

- Backup-Strategie (Dump-Pfad dokumentiert)
- Rollback-Plan (oder explizit als "nicht rollbackfaehig" markiert)
- Communication an Mandanten, falls Mehr-Mandanten-System betroffen

---

## 2. Konkrete Anleitung: Schema-Erweiterung hinzufuegen

### Fall A: Neue Spalte

**Beispiel:** `employees.ldap_dn` (VARCHAR 500, NULL)

1. In `docker/db/init/10-schema.sql`: Spalte in den `CREATE TABLE
   employees`-Block einfuegen.
2. In `projekt/config/10-schema.sql`: gleichermassen.
3. In `projekt/bin/migrate.php` (am Ende der bestehenden
   Migrations, vor `markSchemaVersion`):

```php
$schemaVersion = '2026-09-employee-ldap-dn';
if (!schemaVersionApplied($pdo, $schemaVersion)) {
    ensureColumn($pdo, 'employees', 'ldap_dn', 'VARCHAR(500) NULL AFTER email');
    markSchemaVersion($pdo, $schemaVersion);
}
```

### Fall B: Neuer Unique Key

**Beispiel:** `tenant_notification_events (tenant_id, event_key)`

1. In `docker/db/init/10-schema.sql` und `projekt/config/10-schema.sql`:
   - Wenn die Tabelle im Init existiert: Unique Key direkt im
     `CREATE TABLE` ergaenzen.
   - Wenn die Tabelle nur via Migration kommt: nichts im Init
     noetig, aber in der Migration explizit.
2. In `projekt/bin/migrate.php`:

```php
$schemaVersion = '2026-09-notification-event-unique';
if (!schemaVersionApplied($pdo, $schemaVersion)) {
    ensureTable($pdo, 'tenant_notification_events', "CREATE TABLE ...");
    // WICHTIG (Regel 1.1): Unique Key separat absichern,
    // falls die Tabelle bereits existiert.
    ensureUniqueIndex($pdo, 'tenant_notification_events', 'uniq_tenant_event_key',
                       ['tenant_id', 'event_key']);
    markSchemaVersion($pdo, $schemaVersion);
}
```

### Fall C: Neue Tabelle

1. In `docker/db/init/10-schema.sql` und `projekt/config/10-schema.sql`:
   `CREATE TABLE` einfuegen (an thematisch sinnvoller Stelle,
   idealerweise zusammen mit verwandten Tabellen).
2. In `projekt/bin/migrate.php`:

```php
$schemaVersion = '2026-09-meine-neue-tabelle';
if (!schemaVersionApplied($pdo, $schemaVersion)) {
    ensureTable($pdo, 'meine_tabelle', <<<'SQL'
        CREATE TABLE `meine_tabelle` (
          `id` bigint(20) NOT NULL AUTO_INCREMENT,
          `tenant_id` bigint(20) NOT NULL,
          ...
          PRIMARY KEY (`id`),
          UNIQUE KEY `uniq_meine_tabelle_foo` (`tenant_id`,`foo`)
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
    SQL);
    // WICHTIG (Regel 1.1): Unique Key separat absichern.
    ensureUniqueIndex($pdo, 'meine_tabelle', 'uniq_meine_tabelle_foo',
                       ['tenant_id', 'foo']);
    markSchemaVersion($pdo, $schemaVersion);
}
```

---

## 3. Vor jedem Commit: Pflicht-Sonden

Wenn deine Aenderung eine der drei Schema-Quellen beruehrt, MUSS vor
`git commit` lokal laufen:

```bash
# Struktursonde (kritische Drift = Exit 1)
php projekt/bin/schema_probe.php

# Statement-Diff zwischen den beiden Inits (Drift = Exit 1)
php projekt/bin/schema_diff.php
```

Die Infrastruktur und die Anwendung sind getrennte Git-Repositories.
Darum laufen beide Sonden derzeit lokal im gemeinsamen Arbeitsbaum;
eine repo-uebergreifende CI braucht zuerst einen sicheren Checkout
beider Repositories.

### Manuelle Validierung gegen die laufende DB

```bash
docker compose down -v && docker compose up -d
docker compose exec php php /var/www/html/bin/validate_drift_fix.php
```

Erwartete Ausgabe: `OK: Alle erwarteten Unique Keys sind vorhanden
und korrekt definiert.`

---

## 4. Allgemeine Agent-Regeln

### 4.1 Idempotenz vor Kuerze
Lieber zwei Zeilen mehr Code schreiben, der beim zweiten Lauf sicher
ist, als eine Zeile weniger, die auf einer bestehenden Instanz
scheitert.

### 4.2 Defensive Programmierung
- Datenbank-Operationen immer mit `PDO::ERRMODE_EXCEPTION`
- ENV-Werte nie blind vertrauen (siehe Db::conn-Fallback-Diskussion
  in AI_HANDOVER.md)
- User-Input nie ungeprueft in SQL oder HTML

### 4.3 Keine harten Secrets im Repo
`.env` ist lokal, nicht commitfaehig. Vorlagen in `.env.example`.

### 4.4 Komponenten-Test vor Feature-Commit
Auch ohne formelle CI: Lokal mindestens den Entrypoint einmal
durchlaufen lassen (`docker compose up -d`), Migrations pruefen,
healthcheck im Log.

### 4.5 Keine ungetesteten Schema-Direktmigrationen
Bevor ein direktes `ALTER TABLE` ohne `ensureColumn`-Wrapper in
`migrate.php` landet, MUSS begruendet werden, warum es nicht in
die Schema-Quellen gehoert. Im Zweifel: dort einbauen + Migration
anlegen.

---

## 7. DB-ENV fail-fast

Kein Skript im Repo darf ein hart codiertes Passwort-Default
enthalten. Auch im Dev-Modus nicht.

### Pflichtregel

Jedes Skript, das eine DB-Verbindung aufbaut, MUSS:

1. `APP_ENV` lesen (leer = dev, `production` = prod)
2. **Produktion**: Wenn eine der Variablen `DB_HOST`, `DB_PORT`,
   `DB_NAME`, `DB_USER`, `DB_PASS` fehlt, sofort abbrechen mit
   klarer Fehlermeldung, welche Variable fehlt. Keine Defaults.
3. **Dev**: Host/Port/DB/User duerfen aus Docker-Defaults kommen
   (`db`, `3306`, `novoboard`, `novoboard`), aber `DB_PASS` MUSS
   gesetzt sein — sonst Abbruch mit Fehlermeldung.
4. Statt `die()` oder leerem `try/catch`: `RuntimeException` werfen
   (in `Db.php`) bzw. `fwrite(STDERR, ...); exit(1|2)` (in
   CLI-Skripten) verwenden.

### Code-Smell zum Aufspueren

```php
// SCHLECHT: hart codierter Passwort-Default
$pass = $pass ?: 'novoboardpw';
$pass = envOr('DB_PASS', '');

// SCHLECHT: stillschweigende Verbindung mit leerem Passwort
$pass = envOr('DB_PASS', '');
new PDO($dsn, $user, $pass);
```

### Vorhandene Referenz-Implementierungen

- `projekt/src/Db.php`         - zentrales Singleton mit fail-fast
- `projekt/bin/migrate.php`    - CLI-Connect mit fail-fast
- `projekt/bin/validate_drift_fix.php` - CLI-Connect mit fail-fast

Wenn du ein neues CLI-Skript schreibst, das DB-Zugriff braucht,
nimm `Db::conn()` und du bekommst die Logik geschenkt. Wenn das
Skript unbedingt eigene Connect-Logik braucht (z. B. weil es vor
dem Web-Bootstrap laufen muss wie `migrate.php`), kopiere das
Pattern aus `migrate.php`.

---

## 8. Wo finde ich was?

| Was                                     | Wo                                           |
|-----------------------------------------|----------------------------------------------|
| Architektur, aktueller Stand            | `AI_HANDOVER.md`                             |
| Schema-Sonden (CI-tauglich)             | `projekt/bin/schema_probe.php`, `schema_diff.php` |
| Live-Validierung                        | `projekt/bin/validate_drift_fix.php`         |
| Schema-Migrations-Code                  | `projekt/bin/migrate.php`                    |
| DB-Init-Dateien                         | `docker/db/init/10-schema.sql`, `projekt/config/10-schema.sql` |
| Diese Regel-Datei                       | `AGENTS.md` (Repo-Root)                      |

---

## 9. Bei Konflikt zwischen AI_HANDOVER.md und AGENTS.md

`AGENTS.md` ist die **regel-gebende** Quelle. Wenn dort eine Regel
steht, die von AI_HANDOVER.md widersprochen wird, gilt AGENTS.md.

`AI_HANDOVER.md` ist die **lage-beschreibende** Quelle. Sie wird
aktualisiert, wenn sich der Stand des Repos aendert.
