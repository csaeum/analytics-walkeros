<!-- STATUS.md - walkerOS - START -->
# Status

## Aktueller Stand — 2026-12-13

**Aktive Issues:** #2 (GA4, erst im Live-Betrieb), #1 (Matomo-Site je Website: umgesetzt, bleibt offen bis der Produktionsserver läuft und die Shop-Bundles bei mehreren Shops `source.url` senden).
**Issue-Nummern:** Seit dem Umzug auf das neue Forgejo am 2026-12-06 neu vergeben (alt #24 ist jetzt #1, alt #36 ist #2). Die alten Nummern geschlossener Issues stehen in `docs/changelog.md`.
**Erledigt 2026-12-06:** Mappings aller Events auf Matomo, Query-Allowlist für `url`/`urlref` (#28), `user data` → `uid` (#34), Bestell-`id` als Text ohne führende Nullen für Browser und Server (#26, Transformer `purchaseAuth`), Matomo-Site je Website über `MATOMO_SITES`/`MATOMO_IDSITE` (#24), doppeltes `session start` nicht reproduzierbar (#27).
**Erledigt 2026-12-13:** Update auf walkerOS 4.10.1 (`.env`, `flow.json`, `web/flow.web.json`, `.mcp.json`). Beide Images bauen, der Rauchtest der CI läuft lokal durch. Die Änderungen von 4.10.x betreffen Standard-Ereignisnamen in Beispielen, Contracts und den GA4-Transformer-Defaults, den Usercentrics-Quelltext und `v3EventName`. Dieser Stack nutzt davon nichts, die Mappings verwenden eigene Namen.
**Erledigt 2026-12-13 (Live-Test projektleder.de, Matomo Site 6):** `ec_dt` für den Rabatt (#5, Release `v2026-12-8`): Bestellung B-111859 mit Gutschein vollständig in Matomo. Besucher-ID über `cid` (#8, Release `v2026-12-9`): Matomo läuft mit „Tracking ohne Cookies erzwingen“ und liest `_id` deshalb nicht, `cid` (erzwungene Besucher-ID, braucht `token_auth`) wird ausgewertet. Vier Testbestellungen (Firefox und Chrome, normal und privat) liegen im selben Besuch wie die Browser-Events, die ID entspricht dem Cookie `elbDeviceId`.
**GitHub-Release (#7, 2026-12-13):** Der Workflow `release-checks.yml` legt bei jedem Release-Tag ein GitHub-Release mit ZIP an. Für `v2026-12-8` einmal von Hand in GitHub starten (Actions → Release-Checks → Run workflow, Tag `v2026-12-8`); ab `v2026-12-9` entsteht es automatisch.
**Nächster Schritt:** Produktion: In der `.env.local` `MATOMO_ORIGIN` und `MATOMO_IDSITE` (oder `MATOMO_SITES`) setzen, es gibt keinen Standardwert mehr. GA4-Ziel mit allen E-Commerce-Events im Live-Betrieb (#2). Meta und Pinterest gegen die Dublettenerkennung mit einer echten Bestellung prüfen (siehe Sylius-Bundle #19).

**Blocker / Offene Fragen:**
- Die Zahlenwerte der Bewährungskriterien in `Projekt.md` sind noch nicht bestätigt.
- **GA4 (entschieden 2026-11-13: über walkerOS im Browser):** Lokal läuft das gtag-Ziel im Echtlauf (Realtime der Test-Property zeigt `page_view`, `cta_click`, Scroll- und Engagement-Events). **Mess-ID je Website (Prototyp lokal geprüft):** Das Sulu-Bundle hängt die ID an die Adresse (`walker.js?ga4=G-…`), nginx setzt sie anstelle des Platzhalters `G-XXXXXXXXXX` ein (nur Werte der Form `G-[A-Z0-9]{4,20}`, sonst bleibt der Platzhalter). Das Ziel ist nur aktiv, wenn der Einwilligungsschlüssel `ga4` gesetzt ist; mehrere Schlüssel einer `consent`-Angabe gelten als „oder“, deshalb setzt der Lader `ga4 = analytics und ID vorhanden`. **Offen:** Der Lader im Sulu-Bundle muss `ga4` setzen und die ID anhängen. In der GA4-Web-Datenquelle „Erweiterte Messung“ die Option „Scrollen“ abschalten, sonst zählt GA4 zusätzlich sein eigenes `scroll` (90 %). Google Ads bleibt im GTM-Stack.
- Die Einwilligungs-Anbindung (`web/test-loader.html` ersetzen) liefert jetzt das Sulu-Bundle `wsc_sulubundle_walkeros` mit seinem Loader. Ersetzen lässt sich die Testseite, sobald die Website das Bundle einsetzt.

**Stolperfallen:**
- **Geräte-Kennung als Cookie (#11):** Die Session-Quelle speichert die Kennung mit `deviceStorage: "cookie"` (Name `elbDeviceId`, 30 Tage über `deviceAge`), damit der Server sie beim Wechsel in den Shop lesen kann. Das Cookie setzt `walker.js` mit `path=/; SameSite=Lax; secure`, ohne `domain` und ohne `HttpOnly` (es entsteht im Browser). Lokal geprüft: ohne Einwilligung kein Cookie, mit Einwilligung ein Cookie, dessen Wert die `_id` in Matomo ergibt, und beim Widerruf entfernt es der Consent-Banner (Cookie-Liste `elbDeviceId`, Kategorie `analytics`). Das Bundle `walker.js` liegt 1 Stunde im Browser-Cache, nach einem Neubau mit `fetch(url, {mode: 'no-cors', cache: 'reload'})` auffrischen.
- **Lokale walkerOS-Instanz für Browser-Tests (`dev/`, seit 2026-12-05):** Collector, `walker.js` und `POST /purchase` laufen ohne Traefik auf `127.0.0.1:18080`, per DDEV-Projekt unter `https://walkeros-local.ddev.site` auch mit HTTPS (nötig, weil das Sylius-Bundle nur `https` für `walker_url` annimmt). Events lassen sich mit `python3 dev/events.py "<ISO-Zeit>"` ansehen. Aufbau, Befehle und Fallen: `dev/README.md`. Damit wurden die Sulu-Events, der Übergang in den Shop und das serverseitige `order complete` (`user.ip` ist dort die Router-Adresse, bis `SYMFONY_TRUSTED_PROXIES` im Shop gesetzt ist) im Browser geprüft.
- Eine Matomo-Anfrage mit `search=` zählt Matomo selbst als Seitenaufruf. Deshalb ist die Suche im Mapping ein Ereignis (Begründung in `Projekt.md`).
- Lokal gibt es eine komplette Umgebung mit echtem Matomo (`docs/lokal.md`, `lokal/lokal.sh up`). Die Herkunft, deren Events an Matomo gehen, kommt aus `MATOMO_ORIGIN` (Standard im Compose: die Produktions-Website, lokal die DDEV-Testseite). Der `before`-Transformer `requestContext` verwirft jede andere Herkunft und gibt `false` zurück. **Ein `$env.…` im `match`-Wert eines Transformers wird nicht aufgelöst** (bleibt als Text im Bundle stehen, alles wird verworfen); deshalb steht die Prüfung in `push` über `process.env`.
- `docker compose up --build` meldet bei einem fehlgeschlagenen Bundle-Schritt den Fehler nur weit oben; ein Skript, das die Ausgabe kürzt, startet dann stillschweigend mit dem alten Image. Nach jedem Build prüfen, dass er durchlief (Fehler in `flow.json`, zum Beispiel unmaskierte Anführungszeichen in `$code:`).
- Im Mapping braucht ein Wert mit Rückfall die Form `{ "key": "data.type", "value": "file" }`, ein fester Wert `{ "value": 25 }`. Zahlen kommen bei Matomo als Text an (`"25"`), das genügt für `e_v`.
- Matomo lehnt eine Anfrage mit `cip` mit HTTP 400 ab („Tracker API 'cip' was used, requires valid token_auth“), wenn der Benutzer des Tokens auf der Site nur „Ansehen“ darf. Er braucht mindestens „Schreiben“.
- Matomo verlangt für `_id` genau 16 Hex-Zeichen. Die Funktion in `flow.json` kürzt bzw. füllt deshalb auf.
- Ohne `MATOMO_URL` meldet das Matomo-Ziel bei jedem Event „Config settings url missing“. Das ist harmlos, es wird dann nichts gesendet.
- Auf dem Produktionsserver ist der SSH-Benutzer `root`, das Repo gehört dem Stack-Benutzer: `git` dort mit `runuser -u <stack-benutzer> -- git …` ausführen.
- Nach `up -d` liefert `walker.js` etwa 30 Sekunden lang 404, bis der Healthcheck grün ist und Traefik weiterleitet.
- Das Demo-Ziel loggt nur `name`, `data.title` und `timestamp`. Ob Matomo eine Anfrage angenommen hat, steht nicht im Log, nur Fehler.
- Das Image baut nichts: Neben `flow.mjs` müssen auch `package.json` und `node_modules/` mitgeliefert werden. Das erledigt der `Dockerfile`.
- `@walkeros/collector` muss in `flow.json` gepinnt sein. Sonst holt der Bundler die neueste Version, und der Container stürzt beim Start ab, sobald sie nicht zu `@walkeros/core` passt (am 2026-11-04 mit 4.9.0 passiert). Die CI prüft den Pin.
- `$code:`-Mappings im API-Ziel und `context.ingest` in `push` sind für 4.9.0 getestet. Mit 4.10.1 sind nur Build und Rauchtest geprüft, die Zustellung an Matomo, Meta und Pinterest steht noch aus (großer Test).
- Seit 4.9.0 gewähren notwendige Cookies nicht mehr `functional`, und einige CMP-Kategorien wurden neu zugeordnet. Das beim Anbinden des Consent-Tools beachten.
- `walker.js` enthält einen Tag-Mode-Loader, in den Schemas der genutzten Pakete steht keine Einstellung zum Abschalten. `?elbMoin` allein lädt nichts (im Browser getestet). Erst eine Nachricht von `https://app.walkeros.io` lädt ein Skript von `cdn.walkeros.io`, geprüft per Hash aus derselben Nachricht. Dagegen hilft nur eine CSP auf der Website, die den Host nicht erlaubt.
- `$env.NAME` in einer Server-Flow-URL wird erst zur Laufzeit gelesen (getestet): Das Secret steht nicht im Bundle.
- Client-IP und User-Agent kommen über `config.ingest` der Source (`headers.x-real-ip`, `headers.user-agent`). Das Mapping und `settings.transform` des API-Ziels sehen `ingest` nicht, deshalb prüft und kopiert der `before`-Transformer `requestContext` die Werte auf `user.ip` und `user.userAgent`. Die Form ist `"code": { "push": "$code:..." }`, ein Schlüssel `config` in `code` bricht den Build ab.
- Eine eigene `push`-Funktion muss Fehler und Wiederholungen selbst behandeln. Das Verhalten bei Ausfällen des Ziels ist noch ungetestet.
- Traefik überschreibt gefälschte `X-Real-Ip`-Header (getestet). Das gilt nur, solange der Client nicht aus `forwardedHeaders.trustedIPs` kommt; dort steht aktuell nur `127.0.0.1/32`.
- Der Build-Hinweis `InvalidDefaultArgInFrom` ist harmlos: Er entsteht, weil `WALKEROS_VERSION` keinen Standardwert hat und aus `.env` kommt.
- `docker compose config` zeigt das Regex-Ende als `$$`. Das ist nur die Escape-Darstellung, die Regel greift korrekt.
- Die `ci.yml` der anderen Docker-Stacks nicht kopieren: Sie spiegelt noch nach Codeberg und enthält weder Historien-Scan noch Trivy und Semgrep. Maßgeblich ist die globale `git.md`.

## Streng beachten (prüft kein Test)

- Die laufende Matomo-Instanz und der Collector dürfen sich nie dieselben Hosts teilen (Collector: `collect.*`, Matomo: eigene Hosts).
- Das Repo ist öffentlich. Interne Angaben und Secrets gehören nur in die `.env.local` auf dem Server.
- Die Shops haben bereits GTM und Matomo eingebunden. walkerOS im Test deshalb nur an Site 12 senden und `walker.js` nur mit Test-Cookie laden.
- `flow_simulate` sendet bei eigenen `push`-Funktionen wirklich und meldet trotzdem `0/1 destinations received`. Ziel-URLs deshalb nur über `$env` mit leerem Standardwert und Abbruch ohne URL, siehe `ReadMe-MCP-nutzen.md`.
- `{"success":true}` von `/collect` heißt nur „angenommen". Fällt ein Ziel aus, steht das nur im Log.
- In der Dev-Instanz `--env-file .env --env-file .env.dev.local` bei jedem `docker compose`-Befehl angeben, sonst trifft der Befehl die Produktion.
- GTM und walkerOS im Parallelbetrieb nie an dieselbe GA4-Property oder dasselbe Conversion-Label senden, sonst wird doppelt gezählt.
- Der Origin-Schutz stoppt fremde Websites, aber keine Skripte: `Origin` lässt sich außerhalb des Browsers fälschen. Browser-Events sind nie sicher echt.
- `web/test-loader.html` ist nur zum Testen: Wer das Cookie setzt, erteilt seine eigene Einwilligung. Vor dem öffentlichen Einsatz muss cookieconsent angebunden sein.
- `walker.js` sendet die komplette Seitenadresse samt Query-Parametern an den Collector. Vor dem Anbinden der Ziele prüfen, ob dort personenbezogene Parameter vorkommen.
- Client-IP nie aus dem linken Teil von `X-Forwarded-For` übernehmen: Dieser Wert ist fälschbar.
- Die Client-IP nur an Ziele weitergeben, für die das datenschutzrechtlich geklärt ist. Das betrifft besonders Google und Meta. Bei GA4 ist `ip_override` optional.
- API-Secrets und Matomo-Token nur serverseitig per `$env` nutzen, nie in `flow.json` oder im Web-Flow.
- Serverseitiges Tracking ersetzt keine Einwilligung: Vor jedem Live-Gang die Consent-Zuordnung jedes Ziels prüfen (`analytics` bzw. `marketing`).
<!-- STATUS.md - walkerOS - ENDE -->
