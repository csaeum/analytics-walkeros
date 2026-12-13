# Änderungsprotokoll: geschlossene Issues vor dem Umzug

Am 2026-12-06 ist das Repo auf das neue Forgejo umgezogen, die Historie wurde neu begonnen. Die geschlossenen
Issues des alten Repos wurden nicht einzeln übernommen. Diese Liste behält ihre alten Nummern, damit Verweise
in Doku und Commit-Nachrichten verständlich bleiben. Die zwei damals offenen Issues wurden neu angelegt
(alt #24 ist jetzt #1, alt #36 ist jetzt #2). Pull Requests und alte Releases wurden nicht übernommen.

| Alt | Titel | Geschlossen | Ergebnis |
|---|---|---|---|
| #1 | Käufe serverseitig vom Shop mit Token an den Collector senden | 2026-12-06 | `/purchase` weist Anfragen ohne gültiges Bearer-Token ab (401), das Token liegt nur serverseitig. `order complete` und `order refund` kommen aus Sylius und Shopware und sind mit echten Bestellungen in Matomo belegt. |
| #9 | Interne Host- und Servernamen aus Repo-Dateien entfernen | 2026-11-13 | Interne Namen sind aus den Repo-Dateien entfernt, im Repo stehen Platzhalter. |
| #10 | Mappings für neue Events des Sulu-WalkerOS-Bundles ergänzen | 2026-12-06 | Das Matomo-Ziel mappt die Events des Sulu-Bundles (Downloads, Kontakt, Suche, Formular, Video, Scroll, Teaser, Share und die Shop-Events). |
| #11 | Web-Flow: Geräte-Kennung als Cookie speichern und im Shop vorgeben können | 2026-11-13 | Die Kennung liegt im Cookie `elbDeviceId` (30 Tage). Die Session-Quelle liest sie aus dem Speicher und erzeugt nur bei leerem Speicher eine neue. Der Shop kann sie vor dem ersten Besuch setzen, siehe `docs/geraete-kennung.md`. |
| #26 | Entdopplung order complete: Browser-id als Zahl, Server-id als Text | 2026-12-06 | Der Quell-Transformer `purchaseAuth` setzt bei `order *` die `data.id` auf Text ohne führende Nullen, damit Browser- und Server-Event dieselbe Kennung tragen. |
| #27 | Doppeltes `session start` im Collector-Log | 2026-12-06 | Nach drei Messungen nicht reproduzierbar, geschlossen. |
| #28 | page view: Query-Parameter (search) vor der Weitergabe filtern | 2026-12-06 | Das Matomo-Ziel reicht für `url` und `urlref` nur erlaubte Parameter weiter (Kampagnen und Listenzustand), das Fragment entfällt. |
| #29 | Mappings für die Inhalts-Events des Shopware-Plugins | 2026-12-06 | Das Matomo-Ziel mappt alle Inhalts-Events des Shopware-Plugins (Download, Scroll, Engagement, Video, Formular, Newsletter u. a.). |
| #32 | Matomo: Mappings für alle Shop-/E-Commerce-Events ergänzen | 2026-12-06 | Umgesetzt und Ende zu Ende mit Sylius, Sulu mit Headless und Shopware geprüft. Der Punkt `checkout step` im Shopware-Ablauf bleibt im Shopware-Plugin offen. |
| #33 | MATOMO_ORIGIN als kommagetrennte Liste | 2026-12-06 | Umgesetzt (Liste im `requestContext`, Doku in `docs/lokal.md`). Die CORS-Einträge in `dev/nginx.local.conf` bleiben fest und sind ein Dev-Thema. |
| #34 | Matomo: `user data` auf Matomo-User-ID (uid) abbilden | 2026-12-06 | Abgenommen: In Matomo steht die `user_id` als SHA-256-Hash, nicht als Klartext. |
| #35 | Matomo: echte IP/Land statt Proxy-IP und Sprache bei Server-Kauf | 2026-12-06 | IP, Land und Sprache sind dokumentiert (`docs/lokal.md`) und in den Bundles umgesetzt. Lokal erscheint die Docker-Adresse, weil es keine öffentliche IP gibt. |

## Seit dem Umzug (neue Nummern)

| Nr. | Titel | Stand | Ergebnis |
|---|---|---|---|
| #5 | Matomo: Rabatt der Bestellung als `ec_dt` übergeben | 2026-12-13 geschlossen, live bestätigt (B-111859, Rabatt 15) | `flow.json`: `order complete` schreibt `data.discount` als `ec_dt` in die Matomo-Bestellung, Doku in `docs/capi.md`. Das Shopware-Plugin sendet `discount` ab dem Fix für „order complete sofort beim Bestellabschluss“ (Plugin #10). Das Issue bleibt offen, bis eine Bestellung mit Gutschein den Rabatt in Matomo zeigt. |
| #8 | Matomo: Besucher-ID über `cid` statt `_id` (Matomo läuft ohne Cookies) | 2026-12-13 | `flow.json`: das Matomo-Ziel sendet die aus `user.device` berechnete ID zusätzlich als `cid`. Ursache war „Tracking ohne Cookies erzwingen“ in Matomo, das `_id` nicht liest. Live geprüft mit vier Bestellungen (Firefox/Chrome, normal/privat): Browser und Kauf im selben Besuch. |
| #7 | GitHub-Mirror: bei Release-Tag wird kein GitHub-Release mit ZIP erstellt | 2026-12-13 | `.github/workflows/release-checks.yml`: Job `release` baut per `git archive` dasselbe ZIP wie Forgejo und legt das GitHub-Release mit Notizen an (idempotent), dazu `workflow_dispatch` mit Eingabe `tag` für vorhandene Tags. ZIP von `v2026-12-8` lokal mit dem Forgejo-ZIP verglichen: byteweise gleich. |
