<!-- Projekt.md - walkerOS - START -->
# Docker Stack: walkerOS – Event-Collector & Tag-Management

Selbst gehosteter walkerOS-Stack für **Matomo, Meta, Pinterest und GA4**. Die Daten laufen über den eigenen
Collector, im Browser läuft dafür nur `walker.js`. **GA4 läuft im Browser über walkerOS** (`@walkeros/web-destination-gtag`,
Entscheidung 2026-11-13). Der GTM-Stack [`analytics-gtm-sstm-projekt`](https://git.web-seo-consulting.eu/Docker-Stacks/analytics-gtm-sstm-projekt)
bleibt für Google Ads, bis das ebenfalls umgezogen ist; dieselbe GA4-Property darf nie von beiden beliefert werden.

## Aufbau

```
Browser                                       Server (dieser Stack)
walker.js ── Events an collect.<domain>/collect ──► Traefik ──► walkeros/flow (Port 8080)
                                    (Host, Origin-Liste,      ├─► Matomo Tracking API
                                     Rate-Limit)              ├─► Meta Conversions API
Shop-Backend ── Käufe mit Token (Issue #1) ──►                └─► Pinterest API

GTM-Loader ── nur noch Google Ads ──► GTM-Stack (getrennt)
```

- **Server-Flow:** `flow.json` wird mit `@walkeros/cli` gebaut (Node.js ≥ 22.12). Das Image
  `walkeros/flow` führt nur fertige Bundles aus und lehnt eine `flow.json` ab.
- **Web-Flow:** Der Dienst `walker` liefert `https://collect.<domain>/walker.js` aus `web/flow.web.json` aus.
  Es gibt ein Bundle für alle Domains, nginx setzt beim Ausliefern den aufgerufenen Host als Collector ein.
  Websites binden nur das Skript ein und kopieren keine Datei. `web/test-loader.html` lädt es zum Testen
  nur mit Test-Cookie.
- **Betrieb:** Routing und TLS über Traefik, Self-Healing über Autoheal, Health über `/ready`
  (nur intern). Nur eine Instanz betreiben: Der Standard-Store liegt im Speicher des Prozesses.

## Domains

| Collector | Website | Stand |
|---|---|---|
| `collect.shop-a.example` | `https://shop-a.example` | zuerst testen |
| `collect.shop-b.example` | `https://shop-b.example` | zuerst testen |
| `collect.shop-c.example` | `https://shop-c.example` | Shop im Wartungsmodus |
| `collect.web-seo-consulting.eu` | `https://web-seo-consulting.eu` | bereit |
| `collect.site-e.example` | `https://site-e.example` | bereit |
| `collect.shop-d.example` | `https://shop-d.example` | bereit |

Die Collector-Hosts stehen in `HOSTRULE`, die Websites in `ALLOWED_ORIGIN_REGEX`.

## Tracking-Ziele

| Ziel | Weg | Stand |
|---|---|---|
| Matomo | `@walkeros/server-destination-api` mit `before`-Transformer `requestContext` (Herkunftsprüfung, IP, User-Agent) | `page view` live mit `idSite=12` geprüft (`web-seo-consulting.eu`); alle Events des Sulu-Bundles gemappt (siehe unten), lokal gegen eine Matomo-Attrappe geprüft, live offen |
| GA4 | `@walkeros/web-destination-gtag` im Browser, Mess-ID je Website über die Adresse `walker.js?ga4=G-…` (nginx setzt sie ein, Platzhalter im Repo), Einwilligungsschlüssel `ga4`, Consent Mode v2 | lokal im Echtlauf geprüft (Realtime), live offen |
| Meta (Facebook, Instagram) | Browser: `@walkeros/web-destination-meta` (Pixel-ID je Website über `walker.js?meta=`, Schlüssel `meta`); Server: `@walkeros/server-destination-meta` (Conversions API, Konto per `Origin`, Token per `$env`, Details `docs/capi.md`) | Browser und Server lokal geprüft (Attrappe), echte Konten offen |
| Pinterest | Browser: `@walkeros/web-destination-pinterest` (Tag-ID über `walker.js?pinterest=`, Schlüssel `pinterest`); Server: `@walkeros/server-destination-pinterest` (Konto per `Origin`, Token per `$env`, `docs/capi.md`) | Browser und Server lokal geprüft (Attrappe), echte Konten offen |

### Event-Mapping für Matomo

Die Events kommen aus dem Sulu-Bundle `wsc_sulubundle_walkeros` (verbindlich ist dessen `docs/events.md`).
Das Matomo-Ziel bekommt sie nur mit `consent.analytics`. Alles, was nicht in der Tabelle steht (`session start`,
Browser-`order complete`), wird für Matomo verworfen. Die Shop-Events sind seit v2026-12-1 gemappt (Test 2026-12-05/06 mit Sylius,
Sulu mit Sylius-Headless und Shopware). Das Browser-`order complete` bleibt verworfen, weil der Kauf serverseitig über `POST /purchase` kommt.

| Event | Matomo-Anfrage |
|---|---|
| `page view` | Seitenaufruf mit `action_name` (Titel) |
| `search view` | Ereignis `Search` / `query` / Suchbegriff |
| `file download` | Ereignis `Download` / Dateityp (ohne Typ `file`) / Dateiname |
| `link outbound` | Outlink `link=https://<host>` (nur der Host, Pfad und Query fehlen schon im Event) |
| `contact click` | Ereignis `Contact` / `mail` bzw. `tel` |
| `cta click` | Ereignis `CTA` / `click` / Name |
| `teaser click`, `teaser visible` | Ereignis `Teaser` / `click` bzw. `visible` / Name |
| `accordion toggle` | Ereignis `Accordion` / `toggle` / Name |
| `share click` | Ereignis `Share` / `click` |
| `form submit` | Ereignis `Form` / `submit` (ohne Feldinhalte) |
| `newsletter signup` | Ereignis `Newsletter` / `signup` |
| `video start`, `progress`, `complete` | Ereignis `Video` / `start`, `progress`, `complete` / `<Anbieter>:<ID>`, bei `progress` mit dem Prozentwert als Wert |
| `list view` | Ereignis `Ecommerce` / `list view` / Listenname |
| `product impression`, `click`, `view`, `add`, `remove` | Ereignis `Ecommerce` / `product impression`, `product click`, `product view`, `add to cart`, `remove from cart` / Name / Preis als Wert |
| `cart view` | Matomo-Warenkorb (`idgoal=0`, `revenue`, `ec_items` aus den Produkten) |
| `cart checkout`, `order start` | Ereignis `Checkout` / `begin` bzw. `order start` / Wert |
| `checkout step` | Ereignis `Checkout` / Schritt (`shipping`, `payment`) / Methode |
| `user data` | Matomo-Benutzer-ID `uid` (gehashte E-Mail) und Ereignis `User` / `identify` |
<!-- Entscheidung #34 (2026-12-06): Der SHA-256-Hash der E-Mail als `uid` ist ausreichend, Klartext geht nie nach Matomo. Der Hash ist pseudonymisiert, nicht anonym, und kommt nur mit Marketing-Einwilligung. -->
| `user login` | Ereignis `User` / `login`, Name = Methode |
| `user signup` | Ereignis `User` / `signup`, Name = Methode |
| `order refund` (nur Server, `/purchase`) | Ereignis `Ecommerce` / `refund`, Name = Bestell-ID, Wert |
| `page scroll_25` bis `scroll_100` | Ereignis `Scroll` / `depth` / Wert 25 bis 100 |
| `page engaged_15`, `engaged_30`, `engaged_60` | Ereignis `Engagement` / `seconds` / Wert 15, 30, 60 |

- **Die Suche ist ein Ereignis und kein Matomo-Site-Search.** Eine Anfrage mit `search=` zählt Matomo selbst als
  Seitenaufruf. Zusammen mit dem `page view` der Ergebnisseite würde jede Suche zwei Aufrufe ergeben und die
  Zahlen um mehr als die erlaubten 5 % verfälschen. Der Bericht „Site Search“ in Matomo bleibt dadurch leer,
  die Suchbegriffe stehen unter „Ereignisse“.
- **Downloads sind Ereignisse und kein Matomo-Download.** Der Download-Bericht braucht die vollständige Adresse der
  Datei, das Event trägt nur Name, Typ und ID.

## Entscheidungen

- **GA4 läuft über walkerOS im Browser (gtag-Ziel), nicht über das Measurement Protocol.** Das ersetzt die frühere Entscheidung „bleibt im GTM-Stack“. Gründe: gtag ist der von Google vorgesehene Weg, Consent Mode v2 übernimmt das Ziel selbst, und ein Stack statt zwei. Google schreibt zum Measurement Protocol: „The intent
  of the Measurement Protocol is to augment automatic collection through gtag, Tag Manager, and Google
  Analytics for Firebase, not to replace it." Der walkerOS-Maintainer bestätigt das und nennt auch GA4
  über den Data Manager nur eine Ergänzung zum Tag
  ([Diskussion 757](https://github.com/elbwalker/walkerOS/discussions/757)).
- **Jedes Ziel läuft nur über einen Stack.** Sonst wird doppelt gezählt.
- **Matomo über das API-Paket statt über eine eigene `push`-Funktion.** Ein `before`-Transformer prüft die Herkunft (`MATOMO_ORIGIN`) und gibt
  IP und User-Agent nur an dieses Ziel weiter (mit 4.9.0 live getestet). Adresse und Token kommen per
  `$env` aus der `.env.local` auf dem Server, weil das Repo öffentlich ist. Eine weitere Matomo-Instanz
  bekommt ein eigenes Ziel mit eigenen Variablen.
- **Ein Stack für alle Domains.** Alle Domains gehören demselben Betreiber. Der Collector wählt IDs und
  Ziele anhand von `Origin` aus und verwirft unbekannte Herkunft (mit 4.9.0 getestet). Dafür fällt bei
  einem Fehler das Tracking aller Domains gemeinsam aus.
- **Eigene Collector-Subdomain je Website.** Die Daten laufen über eine Subdomain der jeweiligen Website.
- **`walker.js` kommt aus dem Stack.** So kann niemand vergessen, eine neue Version auf die Websites zu
  kopieren. Der Preis: Ein Fehler im Stack trifft sofort alle Domains, und ein fester Integritäts-Hash auf
  der Website ist nicht möglich. Die CI prüft deshalb die ausgelieferte Datei.
- **Kein `cors`-Block im Collector.** `walker.js` sendet per Beacon als `text/plain` ohne CORS-Prüfung, der
  Browser schickt dabei `Origin` mit (getestet). Zugriffskontrolle ist allein die `Origin`-Prüfung in Traefik.
- **`/collect` nimmt nur Browser-Anfragen von erlaubten Domains an.** Traefik prüft Host, `Origin` und
  Methode und begrenzt die Anfragen pro IP. `docker-compose.yml` klammert `HOSTRULE`, weil die
  Prüfungen sonst nur für den letzten Host gelten (getestet). Skripte können `Origin` fälschen, deshalb
  kommen Käufe über den eigenen Pfad `/purchase` nur vom Shop-Backend, mit Bearer-Token (Issue #1, `docs/capi.md`).
- **Matomo bekommt Adresse und Referrer nur mit erlaubten Query-Parametern (#28).** `walker.js` übernimmt die
  ganze Query der Seite. Das Matomo-Ziel reicht nur Kampagnen (`utm_*`, `mtm_*`, `pk_*`, `gclid`, `fbclid`,
  `msclkid`) und Listenzustand (`search`, `q`, `sort`, `order`, `p`, `page`, `limit`, `taxon`) weiter, alles
  andere (`orderId`, `hash`, `em`, `deepLinkCode`, …) und das Fragment entfällt. Eine Allowlist, damit ein neuer
  Parameter nie ungeprüft nach Matomo gelangt. Meta und Pinterest lesen ihre Klick-Kennungen weiter aus der Adresse.
- **Die Bestell-`id` ist vor dem Mapping immer Text ohne führende Nullen (#26).** `walker.js` macht aus reinen Ziffern eine Zahl (`10000`), der Serverweg `/purchase` verlangt Text (`"10000"`). Der Quell-Transformer `purchaseAuth` läuft für beide Wege und setzt bei Events `order *` die `id` auf Text, bei reinen Ziffern ohne führende Nullen (`"010001"` und `10001` werden zu `"10001"`). So tragen Browser- und Server-Event dieselbe `id` für Dublettenerkennung bei Meta (`event_id`), Pinterest (`order_id`) und Matomo. Nummern mit Buchstaben (z. B. `SO-000000034`) bleiben unverändert. Preis: Bei reinen Ziffern steht in den Zielen die Nummer ohne führende Nullen.
- **Matomo-Site je Website (#24).** Der Transformer `requestContext` ordnet den `Origin` der Anfrage einer Site-ID zu: `MATOMO_SITES`
  (`origin=idsite`, kommagetrennt), sonst `MATOMO_IDSITE`; `MATOMO_ORIGIN` bleibt die Liste weiterer erlaubter Websites mit der
  Standard-Site. Der Mapping-Wert `idsite` kommt aus `custom.matomoSite`, in `flow.json` steht keine feste Zahl mehr. Ohne auflösbare
  Site geht nichts an Matomo, es gibt keinen Standardwert und keine echte Domain als Standard in `docker-compose.yml`. Ein Matomo, ein
  Token (mit Schreibrecht auf alle Sites). Käufe über `/purchase` haben keinen `Origin`: Der Stack nimmt den Origin von `source.url` des
  Events, sonst `MATOMO_IDSITE`. Die Shop-Bundles senden `source.url` bisher nicht, solange es nur einen Shop gibt, genügt `MATOMO_IDSITE`.

## Bewährung für Matomo

Das bisherige Matomo-Tracking der Shops wird erst entfernt, wenn alle Punkte erfüllt sind. Die
Zahlenwerte sind Vorschläge und noch nicht bestätigt.

- [ ] Mindestens 4 Wochen Parallelbetrieb ohne Ausfall des Collectors
- [ ] Matomo: Seitenaufrufe und Bestellungen weichen höchstens 5 % von der bisherigen Site ab
- [ ] Consent: Ohne Einwilligung geht nachweislich kein Event an das jeweilige Ziel

**Im Parallelbetrieb nie dieselbe Site nutzen:** Senden das bisherige Tracking und walkerOS an dieselbe
Matomo-Site, werden die Daten doppelt gezählt. walkerOS sendet im Test deshalb nur an `idSite=12`.

## Doku

- walkerOS: <https://www.walkeros.io/docs/>
- Image: <https://hub.docker.com/r/walkeros/flow>
- Releases: <https://github.com/elbwalker/walkerOS/releases>
- Matomo Tracking API: <https://developer.matomo.org/api-reference/tracking-api>
<!-- Projekt.md - walkerOS - ENDE -->
