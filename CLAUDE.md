# Schwelmer Kegeltreff – App · Projektbeschreibung für Claude

> Stand: Version **1.12.2** (08.12.2026). Diese Datei ist das Gedächtnis des Projekts.
> Bei jeder größeren Änderung hier mitpflegen. Sie enthält **keine** persönlichen Daten oder Zugangsdaten
> und darf deshalb im öffentlichen Repo `App` liegen.

## 1. Worum es geht
Vereins-Web-App des **Schwelmer Kegeltreff** (gegründet 2016, ca. 16 Mitglieder, Kegeln im Restaurant Samos,
Wuppertal-Langerfeld, etwa alle 5 Wochen samstags 18 Uhr). Ersetzt das Excel-Kassenbuch „Kegeln 20xx.xlsm“.

- **Auftraggeber/Entwickler-Ansprechpartner:** Maximilian Wittgenstein („Max“) – kein Programmierer.
  Er möchte Anleitungen **Schritt für Schritt, Klick für Klick, auf Deutsch**, Ergebnisse statt Technik-Details.
- **Kassenwart / Haupt-Admin:** Dominik Ortelt („Ortelt“).
- Kommunikation in der App und mit dem Nutzer: **Deutsch**, Du-Form, locker-vereinsmäßig.

## 2. Hosting & Repos (GitHub-Organisation `Schwelmer-Kegeltreff-2016`)
| Repo | Sichtbarkeit | Inhalt |
|---|---|---|
| `App` | öffentlich | Programmcode, läuft über GitHub Pages: https://schwelmer-kegeltreff-2016.github.io/App/ |
| `App-Daten` | **privat** | Alle Vereinsdaten im Ordner `data/` (JSON). Nie Inhalte daraus ins öffentliche Repo kopieren! |

- Die App liest/schreibt `App-Daten` über die **GitHub Contents API** mit einem **Fine-grained Token**
  (nur Contents read/write auf `App-Daten`). Repo-Name und Owner sind fest im Code, nur der Token kommt per
  **Einladungslink** `…/App/#k=<token>` (alt: `#s=`), gespeichert in `localStorage.kt_cfg`.
- **Der Token hat ein Ablaufdatum** (auf GitHub nachsehen). Läuft er ab, kann niemand mehr speichern →
  neuen Token erstellen, im Admin-Bereich „Zugang“ neuen Einladungslink erzeugen und verteilen.
- Ohne Token: Demo-Modus (Daten nur im Browser, `localStorage kt_demo:<pfad>`).

### Dateien im Repo `App`
| Datei | Zweck |
|---|---|
| `index.html` | **die komplette App** (HTML + CSS + JS in einer Datei, ~330 KB, ~3000 sehr lange Zeilen) |
| `sw.js` | Service Worker (Offline-Start, Updates, iPhone-Kalender, Mitteilungen). Cache-Name `kegeltreff-app-vN`, Zähler fürs App-Symbol in Cache `kegeltreff-badge` |
| `manifest.webmanifest`, `logo.png`, `icon-192.png`, `icon-512.png` | App-Icon / „Zum Home-Bildschirm“ |
| `README.md` | Kurzbeschreibung für GitHub |
| `CLAUDE.md`, `CHANGELOG.md` | diese Beschreibung, Versionsliste |

### Daten in `App-Daten/data/`
| Datei | Inhalt |
|---|---|
| `verein.json` | Name, Ort, `zugangBis` (Ablaufdatum des Tokens, Admin trägt es ein, §20), `rhythmusWochen` 5, `wochenbeitrag` 5, `pauschaleAusfall` 15, `teuerSchwelle` 20 (Admin einstellbar), `startSaldoStichtag`, `strafen[]`, `mitglieder[]` (id, spitzname, vorname, nachname, nr, eintritt, aktiv, rollen, startSaldo, figurVergessenGesamt, schnapsrundenBezahlt), `admin` {salt, iter, hash} |
| `termine.json` | `termine[]`: id (=Datum bei Kegelterminen), datum, uhrzeit, status (geplant/ausgefallen/abgeschlossen), art/emoji für Sondertermine, `zusagen{id:{status ja/vl/nein, anreise, plaetze, mitBei, abholen, holtAb, …}}`, nach Abschluss `abrechnung`, `stats`, `strafen`, `figur`, `gaeste`, `abwesend`, `spieleErg`; `inStartSaldo` = alter Abend aus Excel; `planDatum` = ursprüngliches Datum eines verschobenen Kegelabends (die `id` bleibt das alte Datum!) |
| `abende/<datum>.json` | laufende Strichliste eines Abends |
| `spiele/<id>.json` | Sitzordnung (`sitz` Tafelseite/Türseite) + Spiele-Ergebnisse des Abends. Spiel-`typ`: `einzel` (`rang`, bei eigenen Beträgen zusätzlich `platz{id:n}`), `team` (Tafel/Tür, `teams`, `sieger`), `gruppen` (eigene Teams: `gruppen[[ids]]`, `gPlatz[]`, immer `manuell.modus='je'`) |
| `bestellungen/<datum>.json` | Essensbestellungen des Abends |
| `kasse.json` | `buchungen[]`, `verrechnungen[]` (interne Verrechnung, siehe §17), `konten`, `toepfe`, `ausgaben`, `gaesteStart`, `kontenStand`, `excelUebernommen` |
| `excel-stand.json` | Kassenstand aus Excel (Konten, Töpfe, Gäste-Start) zum Übernehmen |
| `historie.json` | alle Excel-Jahre 2017–2026: `abende`, `terminBetraege`, `jahreswerte`, `rekorde`, `saisons` (2020+2021 zusammen), `namen`, `mitglieder` |
| `speisekarte.json` | Samos-Karte (Stand 25.11.2026): `gerichte[]` {nr, name, preis, kategorie, beschreibung, getraenk?} – 140 Gerichte, 61 Getränke, Kategorien in Kartenreihenfolge |
| `bestellhistorie.json` | `personen{id:[…]}` Bestellhistorie (Top 3 inkl. Sonderwunsch), `sterne{id:[nr \| 'n:'+name]}` eigene Favoriten |
| `kontakte.json` | Telefon, E-Mail, Adresse, Geburtstag je Mitglied |
| `excel-kontakte.json` | Kontaktdaten aus Excel, einmalig per Admin-Knopf übernehmen (füllt nur leere Felder) |
| `spielekatalog.json` | eigene Spiele |
| `nutzung.json` | wer die App wann/mit welchem Gerät/welcher Version geöffnet hat (Admin-Übersicht) |
| `bemerkungen.json` | Pinnwand-Einträge (kat app/allg/hinweis/umfrage, `bis` max. 30 Tage, `votes{id:±1}`, `fotos[]` = Dateinamen auf Zweig `fotos`, `umfrage{optionen[],mehrfach,stimmen{id:[i]}}`) |
| `duelle.json` | Duelle (§19): `duelle[]` (`spiel:'zapf'` = Zapf-König, fehlt = Kegelbahn) + `bilanz{id:{s,u,n,holz,w}}` (Kegel) + `bilanzZapf{…}` |
| `spielecke.json` | Statistik der Spaß-Spiele: `{pissoir|gyros|ausrede|fang:{personen:{id:{runden,summe,best,monat{'JJJJ-MM'},x{zähler}}}}}` (Op `eckeRunde`) |
| `ausreden.json` | Eigene Ausreden für die Kellnerin-Ausrede: `eigene[{id,text,lage,w top|mittel|mies,von,ts}]` (Ops `ausredeAdd`/`ausredeDel`) |
| `zapf.json` | Zapf-König-Statistik: `personen{id:{g,pkt,perfekt,ueber,runden,best,monat{'JJJJ-MM':beste Runde}}}` (Monate 12 Monate aufbewahrt) |
| `inventar.json` | Vereinsgegenstände (Beamer, Soundbox, Starlink …) mit `lager`, `ort`, `leihe{wer,seit,bis,tage,notiz}`, `verlauf[]` |
| `kegelspiel.json` | Minispiel-Statistik je Person und Stufe: `personen{id:{locker:{w,holz,neun,kranz,pudel,zuletzt},samos:{…},best:{'gross_locker':975,…}}}` (alte `minispiel.json` stillgelegt, darf gelöscht werden) |
| `push.json` | Mitteilungen: `geraete{k:{who,sub,ua,ts}}` (Push-Abo je Gerät), `prefs{who:{thema:bool}}`, `tests[]` |
| `profilbilder.json` | `personen{id:{mini,v,bytes}}`: `mini` = 96-px-Vorschau als data-URL (~4 KB), `v` = Zeitstempel (Cache-Schlüssel `pb:<id>:<v>`) |
| `profilbilder/<id>.jpg` | großes Profilbild, quadratisch 600 px, JPEG ≤ ~60 KB, auf dem Hauptzweig (nicht im Zweig `fotos`!) |
| `push-log.json` | nur vom GitHub-Ablauf geschrieben: bereits verschickte Erinnerungen (`gesendet{schlüssel:datum}`, 60 Tage) |

Fehlende Dateien entstehen beim ersten Speichern von selbst (Standardinhalt in `defFor()`).

## 3. Architektur von `index.html`
Abschnitte sind mit Kommentar-Bannern markiert (`/* ---------------- KASSE ---------------- */` usw.), u. a.:
Speicher, Update-Hinweis, Offline-Warteschlange, Zustand, Admin-Bereich, Berechnungen, Rahmen, Wischgesten,
TERMINE, ABEND/STRICHLISTE, Abschluss-Animation, ESSEN, KASSE, TERMIN-FORMULAR, STARTSEITE, MINISPIEL,
Vereinsgegenstände, Pinnwand, KALENDER (ICS) & WHATSAPP-BERICHT, SPIELE, KASSENSTAND, STATISTIKEN,
ANLEITUNG & RUNDGANG, MEHR, Einrichtung, DARSTELLUNG.

- **Zustand** im globalen Objekt `S` (verein, termine, abend, me, tab, sub, …). Aktionen in `act.*` (onclick-Handler).
- **Rendern:** `shell()` (Kopf + Leiste), `render()` / `rerender()` (Hauptbereich), Ansichten `vStart`, `vTermine`,
  `vAbend`, `vEssen`, `vSpiele`, `vMehr` und Unterseiten (`subs`: anleitung, inventar, kasse, statistik, kassenstand,
  strafen, admin, profil). `afterHooks` laufen nach dem Rendern (Nachladen, Tafel).
- **Reiter (`TABS`):** start, termine, abend, essen, spiele, spielecke (🕹️, ab 1.12), mehr.
- **Store:** `Store.get(path)` (Netz → Cache `kt_cache:` → Overlay der Warteschlange), `Store.put`, `Store.mutate(path, fn)`
  mit sha-Konfliktbehandlung (Retry bei 409/422). `save()` braucht Netz.
- **Offline-Warteschlange:** `enqueue(path, op, msg, delay)` → `OUT.list` (persistiert in `kt_outbox`; der früheste Sendetermin gewinnt) →
  `flushOutbox()` gruppiert je Datei und wendet die Operationen aus `OPS` per `mutate` an.
  `OPS`: zusage, zusageDel, bestAdd, bestDel, bhAdd, bhDel, spielAdd, spielDel, sitz, nachz, nutz, bemAdd, bemDel,
  bemVote, umfStimme, invAdd, invEdit, invDel, invLeihe, invZurueck, miniWurf, miniRunde, zapfGlas, zapfRunde, eckeRunde, ausredeAdd, ausredeDel, duellNeu, duellWurf, duellAus (u. a.). `lokal()/setLokal()` halten die lokale Kopie aktuell.
  Kopfzeile zeigt „📴 Offline · n wartet“, Antippen = jetzt senden; Wiederholung alle 30 s.
- **Strichliste offline:** lokal in `kt_abend_backup`, „schmutzig“-Flag `kt_abend_dirty`; nur ein Gerät führt die
  Tafel (`act.uebernehmen`). Abschließen braucht kurz Netz.
- **localStorage-Schlüssel:** kt_cfg, kt_me, kt_tab, kt_stil, kt_farbe (alt: kt_theme → wird migriert), kt_tafel_open,
  kt_fold_*, kt_sudoku (Sudoku-Stand), kt_ar_zul (Kellnerin-Ausrede: zuletzt gesehene Lagen/Ausreden), kt_wach_aus (Tablet-Modus aus), kt_abend_backup, kt_abend_dirty, kt_outbox, kt_cache:*, kt_admin_bis, kt_tour, kt_nutz, kt_mini_ton, kt_mini_stufe, kt_mini_cfg2, kt_journal (Admin: Journal zuletzt gesehen).

## 4. Fachliche Regeln (Kasse & Strafen)
- Strafen (`verein.strafen`): Pudel 0,10 € · Glöckchen 0,10 € · **Alle Neune 0,50 € und Kranz 1 € zahlen die anderen**
  (nur Anwesende, Gäste eingeschlossen) · Figur vergessen 1 € · Einsatz verpasst (Rauchen) 1 € · Teamspiel verloren 1 €.
- Spiele: Platzierung 0,10 € × (Platz − 1); verlorenes Teamspiel 1 €; manuelle Spielstrafen (je Spieler / pro Kopf / gesamt).
- **Platzierung = wenigste Strafe gewinnt** – überall: Spiel mit eigenen Beträgen, Tabelle des Abends, Statistik-Rangliste
  „Strafen“, Jahres-/Gesamtwertung. Gleiche Beträge teilen sich den Platz (1, 1, 3 …; Helfer `platzAus()`).
  Tabelle des Abends (`abendTabelle()`) zeigt nur Anwesende; Gäste und Abwesende darunter.
- Spiele mit **eigenen Beträgen je Spieler** brauchen keine Platzierung – sie ergibt sich aus den Beträgen. **Eigene Teams**
  (z. B. 4 Zweierteams) haben keinen Katalog: Betrag je Team, jeder im Team zahlt ihn; gewertet wird am Abend jeder einzeln.
- Teamspiele laut Katalog immer **Tafelseite gegen Türseite** (Sitzordnung einmal pro Abend auslosen, Nachzügler kommen auf die kleinere Seite).
- **Abwesende Mitglieder zahlen die höchste Strafe des Abends** (der Anwesenden).
- **Wochenbeitrag 5 €** pro Woche; **15 € Pauschale** pro ausgefallenem Termin (Juli–Sep Samos geschlossen).
- Samos-Rechnung (ab 1.4, `rechnung.v=2`: gesamt, essen, trinkgeld, extras[{pid,betrag}], runden[{pid,betrag}], ohneEssen[]),
  berechnet in `topfRechnung()`:
  Topf 1 = (gesamt − essen) − Schnapsrunden + Trinkgeld → durch alle Anwesenden (Gäste inkl.);
  Topf 2 = essen − Zuschläge → durch alle, die gegessen haben. Teures Essen: Preis je Person, Zuschlag = Preis − 20 €
  (`verein.teuerSchwelle`, beim Abschließen in `rechnung.schw` eingefroren) zahlt die Person; Schnapsrunde zahlt der Spender. Alte Abende ohne `v:2` → altes Verfahren
  (Gesamt + Trinkgeld − teures Essen komplett, durch alle). Rundung je Person auf Cent (Summe kann um Cent abweichen).
  Teures Essen wird **je Person summiert**, dann Zuschlag = Summe − 20 €.
- **Kassenzettel-Foto** (`act.bonFoto` → `bonErkennen` → `bonLesen`): Bild auf ~1200–2200 px skalieren, `bonAufbereiten`
  (farbiger Hintergrund weiß, Otsu-Schwelle), tesseract.js 7.0.0 (`deu`, PSM 6) lazy von jsDelivr (`OCR`-Objekt, Pfade
  überschreibbar für Tests). Samos-Kasse: Speisen = Steuerklasse **B**, Getränke/Kegelbahn = **A**. Essen = Total − (NETTO 19 % +
  MWST 19 %), wenn MwSt zum Netto passt; sonst Summe der A-Positionen bzw. B-Positionen. Getestet mit echtem Zettel
  (Total 540,30 / Essen 167,30) inkl. schief/klein/dunkel. Foto wird nie hochgeladen.
- **Abgleich Zettel ↔ Bestellung** (ab 1.8.1, `bestellAbgleich()`/`abgleichErgebnis()`/`abgleichHtml()`): nach dem Foto immer,
  wenn es eine Essensbestellung gibt. Jede Bestellung sucht ihr Gericht auf dem Zettel (gleicher Preis + bester Name, sonst Name
  ähnlich ≥ 0,45). Zettelpreis gilt; nicht gefunden → Kartenpreis + Hinweis; Zettel-Gericht ohne Bestellung → Person oder „alle
  Esser teilen“ wählen (sonst Rückfrage). Teures Essen **je Person summiert** → `extras` mit `quelle:'abgleich'`, `ohneEssen` = wer
  nichts hatte. Banner zeigt Abweichungen (fehlend, anderer Preis, Essens-Summe ≠ Zettel).
- Kontostand: `startSaldo` (Excel-Stichtag 08.11.2026, positiv = offen) + Wochenbeiträge + Abende + Buchungen.
  Anzeige: grün = Guthaben, rot = zu überweisen.
- Statistik: Pokale nach Schnitt pro Abend (mind. 2 Abende, wenn N ≥ 4); „Pudelkönig“ = **wenigste** Pudel;
  Platz 1–3 Kasse = niedrigste Strafen, nur Ganzjahresmitglieder. Saison 2020+2021 zusammengefasst.

- **Kegeltermine:** ca. 12 offizielle Abende im Jahr (5-Wochen-Takt). Verschieben (Admin): Datum im Termin ändern → `datum` neu,
  `planDatum` = ursprüngliches Datum, `id` bleibt. Sondertermin → „Zum offiziellen Kegelabend machen“ (Admin), optional
  „ersetzt Termin X“: dann wird X auf das neue Datum verschoben (Status wieder geplant, keine Ausfall-Pauschale), die Zusagen
  des Sondertermins wandern mit, der Sondertermin wird gelöscht. Wochenbeitrag entfällt für die **Woche** (Mo–So) eines
  Kegeltermins (`samstagVon()`/`terminWochen()`). Nie `fmtD(id)` – immer `tDat(id)` bzw. `t.datum`.

## 5. Rollen & Admin-Bereich
- Admin ist, wer auf dem Gerät das **Admin-Passwort** eingegeben hat (nicht über die Person). Kopfzeile zeigt immer das Schloss:
  🔒 = antippen zum Anmelden (`act.adminLogin()`), grüne Pille „🔓 Admin“ = angemeldet, antippen sperrt (`act.adminSperren()`). In `verein.admin`
  liegt nur ein PBKDF2-SHA256-Prüfwert (150 000 Iterationen). Auto-Sperre nach **30 Min.** ohne Tippen (`kt_admin_bis`).
- Erst-Einrichtung des Passworts nur für Mitglieder mit Rolle `admin` (Max, Ortelt). Vergessen → in `verein.json`
  den Abschnitt `admin` löschen und neu festlegen.
- **Nur mit Passwort** (Liste im Sicherheitsnetz vor `boot()`): Abend zurücksetzen, Buchungen, Ausgaben, Kassenstand,
  Mitglieder, Kegeltermine/Serien/Ausfall, Speisekarte, Einladungslink, Kontakte-Import, Gegenstand löschen, Grenze teures Essen,
  Sitzordnung zurücksetzen, Zusagen für andere.
- **Für alle:** Zusagen, Fahrer setzt andere in sein Auto / lässt sie aussteigen (`act.einsteigen`, `act.rauslassen`), Essen, Strichliste führen, **Abend abschließen und wieder öffnen**, Sondertermine, eigene
  Spiele, Pinnwand, Verleih, Profil. Gesperrte Knöpfe bleiben sichtbar (🔒) und fragen nach dem Passwort.

## 6. Design
- Zwei Einstellungen pro Gerät: **Stil** (`kt_stil`: auto, vereinsheim = hell, flutlicht = dunkel, anzeigetafel = plakativ)
  × **Farbwelt** (`kt_farbe`: sg = Vereinsfarben Schwarz-Gelb, bvb = Schwarz-Gelb mit BVB-Sprüchen, rw = Rot-Weiß mit Bayern-Sprüchen).
  Umsetzung über `data-stil` / `data-farbe` am `<html>` und CSS-Variablen (`--gelb` = Akzent, `--on-accent`, `--dark`,
  `--ink`, `--card`, `--bg`, …). 🌙/☀️ oben schaltet Vereinsheim ↔ Flutlicht.
- Schriften je Stil von Google Fonts (Plus Jakarta Sans / Space Grotesk / Barlow + Barlow Condensed), vom SW gecacht.
- **Keine offiziellen Vereinslogos** (BVB/FCB) – nur Farben und Sprüche; eigenes Wappen `logo.png`.
- Mobile first. **Das Dokument scrollt nie** (`html,body{height:100%;overflow:hidden}`), gescrollt wird nur `#app`
  (`position:fixed;inset:0;overflow-y:auto`) – sonst wandert die feste Leiste auf iOS 26 beim Scrollen mit (WebKit-Fehler).
  Scrollposition immer über `appY()` / `appTop(sanft)` / `SCR().scrollTop`, **nie** `scrollY`/`window.scrollTo` für den Inhalt.
  Untere Leiste immer volle Breite, beim Scrollen nur per `transform` niedriger (keine Höhenänderung –
  sonst springt sie auf dem iPhone). Fenster (`#sheet`) sitzen über Leiste und Tastatur: `#sheet` ist ein fester Rahmen genau über dem sichtbaren
  Bereich (`--vvt`/`--vvh` aus `visualViewport`, NICHT am unteren Seitenrand – das iPhone verschiebt die Ansicht bei Tastatur),
  dahinter ist die Seite gesperrt (`html.modal` → `#app` overflow hidden, `modalSperre()` merkt/stellt die Position wieder her).
  Fokus in einem Fenster → `feldZeigen()` scrollt das Fenster, bis das Feld über der Tastatur steht.
  **Kopfzeile** (`shell()`, ab 1.12): Logo links über zwei Zeilen; Zeile 1 = „Schwelmer Kegeltreff“ immer ausgeschrieben (`#htitle`, Schrift per
  `clamp` an die Breite angepasst, auf Unterseiten deren Titel); Zeile 2 (`.hz`) = Name · Demo · Spruch (kürzt mit „…“), `#sync`, Knöpfe in `.hbs`
  (Profil, Admin, Hell/Dunkel, ↻). Unter 420 px zeigt die Admin-Pille nur 🔓. `--hdr` 72 px; Querformat niedrig: alles in einer Zeile.
  Kopf/Leiste neu zeichnen ohne Hochspringen: `shellBleib()` statt `shell();rerender()`.
  `closeSheet()` nimmt vorher den Fokus weg (Tastatur zu), `focusout` rückt die iPhone-Ansicht zurück – sonst
  „hängt“ die App nach dem Schließen eines Fensters mit Eingabefeld.
- Strichliste: links Strafarten (`.katnav`), rechts Spieler-Kacheln (`.tap`), Tafel unten eingeklappt; Querformat
  auf Handy/Tablet ist der Haupt-Einsatzfall am Abend. Ab 1.12 ist der Bereich ein Raster `.erf.abl` (Kinder katnav, erf-main,
  abl-sp = Spiele heute, abl-taf = `#abend-sum`/Tafel, abl-re = Rechnung + Knöpfe): Handy einspaltig, ab 640 px zwei Spalten,
  **ab 1000 px im Querformat drei Spalten** (Strafarten | Kacheln | Tafel rechts, sticky, immer offen über `abendBreit()`).
  Kopfbereich `.kopf2` im Querformat zweispaltig (Anwesend-Karte `.anwk` rechts). Geprüft mit 1180×820, 1024×768, 820×1180, 844×390.
- Wischgesten: links/rechts = Reiter wechseln, auf Unterseiten rechts = zurück.
- **Tablet-Modus** (Abschnitt `TABLET-MODUS`): Screen Wake Lock, solange dieses Gerät die Strichliste führt (`wachSoll()`),
  wird nach jedem `render()` und beim Zurückholen der App geprüft. Knopf „☀️ Bildschirm bleibt an“ unter „Anwesend“.
  iPhone als Home-Bildschirm-App erst ab iOS 18.4 zuverlässig.
- Reiter Termine: Knopf „◀ Früher“ zeigt die letzten 8 vergangenen Termine; abgeschlossene Abende zeigen die Tabelle des Abends.
- **Kontrast prüfen**: In allen 6 Kombinationen (3 Stile × sg/rw) darf keine Schrift < 3:1 haben (Testskript `kontrast`).

## 7. Updates & Service Worker (wichtig!)
- Jede Lieferung: `APP_VERSION` hochzählen und `APP_NEU` (eine Zeile „Was ist neu“) setzen. Die App prüft
  `index.html?vcheck=…` beim Start, beim Zurückholen (max. alle 2 Min.), alle 10 Min. und per Knopf
  „🔄 Auf Updates prüfen“ (Startseite unten, Mehr). Neuere Version → gelber Hinweis „Jetzt aktualisieren“:
  lädt offene Eingaben hoch, meldet den SW ab (**nicht**, wenn ein Push-Abo besteht – dann nur `update()`), leert den Cache, lädt mit `?u=<version>` neu.
- `sw.js` (aktuell v5): Seiten **network-first am HTTP-Cache vorbei** (`new Request(url,{cache:'no-store'})` – NIE
  `fetch(navigateRequest, init)`, das wirft auf Navigationsanfragen und lieferte früher immer die alte Version!),
  5 s Timeout → gespeicherte Version, frische im Hintergrund nachladen. `?vcheck` nur Netz. `kalender.ics?d=<base64url>`
  erzeugt eine echte .ics-Datei (iPhone-Kalender). `sw.js` nur ändern, wenn nötig, dann Cache-Namen hochzählen.
- iPhone: data:-Links und Blob-Downloads funktionieren in der Home-Bildschirm-App nicht → Kalender über SW-Adresse;
  Android: Google-Kalender-Vorlage-Link.

## 7b. Kein Zoomen
Viewport `maximum-scale=1, user-scalable=no`, `html{touch-action:manipulation}`, `gesturestart/gesturechange` + `touchmove` mit `e.scale≠1` → `preventDefault`. Nicht wieder entfernen.

## 8. Weitere Funktionen (Überblick)
Start (nächster Abend, Konto, Pinnwand mit 👍/👎, Leih-Erinnerung, Minispiel-Karte, Geburtstage/Titelträger),
Termine (Zusagen, Anreise/Fahrgemeinschaft, Sondertermine mit Emoji, ICS), Abend (Strichliste, Sitzordnung,
Spiele heute, Tafel, Samos-Rechnung, Abschluss mit „Gut Holz!“-Animation, WhatsApp-Bericht), Essen (Nummer +
Sonderwunsch, Favoriten, Sammelliste), Spiele (Katalog + eigene), Kasse, Kassenstand, Statistiken (alle Excel-Jahre),
Anleitung & Rundgang (Bilder aus echten UI-Bausteinen, keine Screenshots mit echten Daten), Vereinsgegenstände &
Verleih, Minispiel „Kegelbahn“ (ab 1.10.0; Abschnitt `MINISPIEL` in index.html, Kopfkommentar beschreibt alles):
Physik `kpNeu(cfg, stehen)/kpWurf/kpSchritt/kpErgebnis` (Ergebnis mit `stehen[]`, `abgeraeumt`), Darstellung `kegelSpiel()`
(Holzwände, Lampen, Rückwand mit `logo.png` + Schriftzug, Anzeigetafel über `opt.tafel(lauf, phase)`), Töne `KT` (`kt_mini_ton`).
Spiele `MINI_SPIELE`: frei (1–3 Würfe) · gross/klein (Hausnummer, Platzwahl; Pudel = 0 bzw. 9) · abr (Abräumen, max. 27).
Stufen `KSTUFE` locker | samos (Samos bewusst hart: ≈18 % Pudel, 0,7 % Neune). Einstellungen je Gerät `kt_mini_cfg2`.
Statistik `kegelspiel.json`: je Wurf Op `miniWurf` (pro Stufe), je Runde Op `miniRunde` → `best['<spiel>[wuerfe]_<stufe>']`
(klein: niedriger ist besser). Seit 1.12 **nur noch in der Spielecke → Kegelbahn**: Knopf „Spielen“ + `miniBereich()` (Bilanz, Rekorde =
Vereinsrekord + eigene, Bestenliste meiste Neune). Kein automatisches Aufspringen beim Start mehr, keine Karte auf Startseite/im Profil), Admin (Übersicht „Wer nutzt die App?“, Kontakte-Import).

## 9. Arbeitsweise & Lieferung
Gearbeitet wird **lokal mit Claude Code**. Beide Repos liegen als Ordner nebeneinander (`App`, `App-Daten`),
dazu ein Ordner `node` mit Node.js ohne Installation. Hochladen macht Max selbst über **GitHub Desktop** –
Claude führt keine Git-Befehle aus, die etwas verändern (kein commit, push, pull, branch).
1. Änderung direkt in `App/index.html` (und nur bei Bedarf `sw.js`), `APP_VERSION` + `APP_NEU` anpassen, ggf. Anleitung (`ANL`)
   ergänzen, `CHANGELOG.md` und diese Datei mitpflegen.
2. Syntax prüfen: Skript-Teil aus `index.html` in eine temporäre Datei extrahieren und `node --check` darauf ausführen
   (Ergebnis-Datei nicht im Repo ablegen).
3. Tests (siehe `App-Daten/dev/README.md`): Offline-Sync, Admin, Update mit echtem Service Worker, Kontrast,
   betroffene Funktion. Neue `act.*`-Funktionen **nach** `const act={}` definieren (sonst Absturz beim Start).
   Pakete für Tests nur lokal installieren, nichts global.
4. Abschluss: Claude nennt, welche Dateien in welchem Repo geändert wurden. Max prüft die Änderungen in GitHub Desktop,
   schreibt eine kurze Commit-Nachricht und pusht. `main` von `App` ist **sofort live** (GitHub Pages) – also erst
   pushen, wenn die Tests grün sind.
5. `App-Daten` ist für Claude nur zum Lesen und Testen da. Daten in `App-Daten/data` nur auf ausdrücklichen Wunsch ändern,
   vorher in GitHub Desktop „Pull“ machen (die App schreibt laufend in dieses Repo). Nie Inhalte aus `App-Daten` nach `App` kopieren.

## 10. Start in einer neuen Sitzung
1. Max holt in GitHub Desktop für **beide** Repos den aktuellen Stand („Fetch origin“ → „Pull origin“).
2. Claude Code im übergeordneten Ordner (der `App`, `App-Daten` und `node` enthält) starten; die dortige `CLAUDE.md`
   bindet diese Datei ein und enthält die festen Arbeitsregeln.
3. Aktuelle Version steht in `index.html` unter `const APP_VERSION`.
4. Arbeiten, testen, Ergebnis wie in §9 Punkt 4 übergeben; `CLAUDE.md`/`CHANGELOG.md` mitpflegen.

## 11. Offene Punkte / Ideen
- Vollständige 2025-Excel (Pudel Aug–Dez fehlen im Detail).
- Laptop/Tablet-Ansicht: Seitenmenü und mehrspaltige Seiten für die übrigen Reiter (Strichliste ist seit 1.12 dreispaltig).
- Token-Ablaufdatum in der App eintragen (Admin → Einladungslink & Zugang); monatliche ZIP-Sicherung von `App-Daten` empfohlen.
- Tests in `App-Daten/dev` brauchen Python + Playwright (auf Max' Rechner nicht installiert) – bisher manuell im Browser (Demo-Modus) getestet.

## 12. Fahrgemeinschaften
- Zusage-Felder: `anreise` selbst/mitfahrt/…, Fahrer `plaetze` + `holtAb`, Mitfahrer `mitBei` + `abholen`. Op `zusage` setzt
  `mitBei/abholen` zurück, wenn Anreise ≠ mitfahrt, und `holtAb`, wenn ≠ selbst; fällt ein Fahrer weg, werden seine Mitfahrer wieder „suchend“.
- Fahrer darf die Zusage anderer ändern (nur ins eigene Auto setzen / herausnehmen), mit Platz-Prüfung.
- Adresse (aus `kontakte.json`) sieht ein Fahrer nur, wenn der Mitfahrer `abholen` gewählt hat und in seinem Auto sitzt.

## 13. Mitteilungen (Push)
- App: Abschnitt `MITTEILUNGEN` in `index.html`. **Fünf Gruppen** (`MITT`, alle Standard an), gespeichert als
  `prefs[who]['g_'+gruppe]`: **termine** (termine, abstimmen, kegeltag) · **fahrt** · **kasse** (abrechnung, verrechnung, buchung, geburtstag)
  · **pinnwand** (pinnwand inkl. Umfragen, verleih) · **spiele** (duell, ab 1.12). Zugang-Warnung an Admins hat kein Thema (immer). Alte Einzel-Einstellungen werden übernommen (Gruppe an, wenn mind. ein altes Thema an war –
  `pushPrefs()` in der App und `gruppeAn()` in `senden.cjs` rechnen identisch, `MITT_ALT`/`ALT_STANDARD`). Profil-Karte `mitteilungenKarte()`, `act.pushAn/pushAus/pushPref/pushTest`,
  `pushPruefen()` (beim Start, ordnet das Gerät der aktuellen Person zu, meldet verlorene Abos still neu an).
  Antippen → `?go=<reiter|unterseite>` → `gehe()`; läuft die App schon, schickt der SW `postMessage({go})`.
- **VAPID:** öffentlicher Schlüssel steht in `index.html` (`VAPID_PUB`) und in `senden.cjs`:
  `BN00qq-k0jGVypudHpvPojBEfANo8w4sv3A1TmKfSo5lhS4ZfC7Qeer9Epz7YFW0JnpN7_-AMjXImMMGZKNiEH8`
  Der private Schlüssel liegt **nur** als GitHub-Secret `VAPID_PRIVATE` in App-Daten (nie in ein Repo/Dokument!).
  Neues Schlüsselpaar ⇒ alle müssen Mitteilungen neu erlauben.
- **Versand** (Repo App-Daten): `mitteilungen/senden.cjs` + `.github/workflows/mitteilungen.yml`.
  Auslöser: Push auf `data/termine.json|bemerkungen.json|push.json|kasse.json|duelle.json` (vergleicht `github.event.before` mit neu) und
  zeitgesteuert `17 6,16 * * *` UTC (Erinnerungen: abstimmen 1–3 Tage vorher einmalig, Kegeltag morgens, Verleih
  morgen/heute/überfällig alle 3 Tage, Duell „du bist seit 20 Std. dran“ einmal je Wurf, Zugang läuft ab 30/14/7/3/1/0 Tage vorher
  und bis 14 Tage danach täglich an Rolle admin). Akteur = Spitzname vor „:“ in der Commit-Nachricht bzw. `von` im Eintrag →
  bekommt keine eigene Mitteilung. 404/410 vom Push-Dienst ⇒ Gerät aus `push.json` entfernt.
- Kasse (`kasse()` in `senden.cjs`): Verrechnung neu/geändert/gelöscht → Zahler + `mit` (alt ∪ neu), `anteile()` = Kopie von
  `vrAnteile()`; neue Buchung → das Mitglied. Akteur = `von`/`geaendertVon`, beim Löschen aus der Commit-Nachricht.
- Testen: `DRY_RUN=1 DATA_DIR=… BEFORE_DIR=… EVENT=push|schedule HEUTE=JJJJ-MM-TT STUNDE=8 node mitteilungen/senden.cjs`.
- iPhone: nur als Home-Bildschirm-App (iOS ≥ 16.4); Erlaubnis nur nach Tippen. Android: Badge meist nur Punkt.

## 14. Pinnwand-Fotos
- Max. 2 pro Eintrag (`FOTO_MAX`), Canvas auf 720 px, JPEG q 0,6 (bis ~110 KB Base64 runter auf q 0,3) → ca. 30–60 KB.
- Ablage: App-Daten, **Zweig `fotos`**, Pfad `fotos/<eintrag-id>-<n>.jpg` (Contents API mit `branch`/`ref`). Der Zweig wird
  beim ersten Foto aus `main` angelegt (`fotoZweig()`); `fotos.cjs` im Ablauf ersetzt ihn 2× täglich durch einen Commit
  ohne Vorgänger mit nur den Fotos sichtbarer Einträge (+ Fotos jünger als 3 Std.), `--force-with-lease`.
- Anzeige: `img[data-foto]` → `fotosNachladen()` (afterHook) → `fotoHol()` (Speicher → Cache `kegeltreff-fotos` → API).
  Löschen des Eintrags → `fotoWeg()`. Upload nur online, vor dem Eintrag; Eintrag selbst über die Warteschlange.
- Flutlicht: `.chip.on` gelb (Regel steht vor `.hero .chip.on`, damit der Kopfbereich seine Farbe behält).

## 15. Profilbilder (ab 1.6)
- Mehr → Profil: `pbKarte()`, `act.pbWahl` (Bildmitte quadratisch zuschneiden, groß 600 px/≤60 KB + mini 96 px), `act.pbWeg`
  (eigenes jeder, fremdes nur Admin – auch in Verwaltung → Mitglied), `act.pbZeigen` (Vollansicht, lädt groß nach).
- Anzeige über `av(id, name, cls, zoom)`: Bild oder Initialen. Kopfzeile oben rechts (→ Profil), Teilnehmerliste (antippen = groß),
  Fahrgemeinschaften, Kasse, Mitglieder, „Wer bist du?“. Ein gelöschtes Bild bleibt im Git-Verlauf des privaten Repos.

## 16. Speisekarte
- `renderKarte()`: ohne Suche Gruppen als einklappbare Köpfe (`KARTE_OFFEN`, nur im Speicher → beim App-Start alles zu);
  erste Gruppe „⭐ Meine Favoriten“ = Sterne der eigenen Person; `getraenk`-Einträge ohne Stern und nicht antippbar.
  Mit Suche: flache Trefferliste.
- **Sterne** (`act.stern`, Op `stern` auf `bestellhistorie.json`, Schlüssel `sternKey()` = Nr. bzw. `n:`+Name): nur die
  eigenen. „⚡ Schnell hinzufügen“ zeigt die Sterne der Person im Feld „Für“ (`sternGerichte`) + Top 3 aus der Historie
  (ohne Doppelte). Vorgegebene Vereins-Favoriten gibt es nicht mehr (Max' Wunsch: jeder wählt selbst).
- Karte ändern: Admin → „Speisekarte pflegen“ (CSV `Nr;Name;Preis;Kategorie;Beschreibung;Merkmal`) oder JSON in App-Daten.

## 17. Interne Verrechnung (ab 1.7, „wie Splitwise“)
- Mehr → Kasse → „🤝 Interne Verrechnung“ (für alle). `kasse.json → verrechnungen[]`: {id, datum, text, zahler, betrag,
  mit[] (ohne Zahler), selbst (Zahler trägt Anteil mit), modus `gleich`|`einzeln`, einzeln{id:betrag}, von, ts, geaendertVon/Am}.
- `vrAnteile(v)` → {andere{id:betrag}, selbst}: gleich = auf Cent verteilt (Restcent zuerst beim Zahler); einzeln = eingetragene
  Beträge, Rest = eigener Anteil. In `konto()`: Zahler −Summe der anderen (Gutschrift), andere +Anteil → Vereinskasse ±0.
  Läuft NICHT über `buchungen` (Kassenstand/Einzahlungen bleiben unberührt).
- Erfassen jeder für sich (Admin wählt beliebigen Zahler); ändern/löschen: Ersteller, Zahler oder Admin (`vrDarf`).
- Kasse: **ein Buchungsfenster** `buchungKarte()` (aufklappbar, für alle sichtbar) mit Art `BART`: Zubuchung (= belastung),
  Abbuchung (= gutschrift), Einzahlung – nur Admin (🔒) – und interne Verrechnung (alle, öffnet `vrSheet`).
- **Buchungsjournal** `journalKarte()` (nur Admin, Kasse): alle Buchungen + Verrechnungen nach Eintragezeit (`ts`/`geaendertAm`),
  „eingetragen/geändert von … am …“, Filter Alle/Von Mitgliedern (nicht admin/kassenwart-Rolle)/Verrechnungen/Buchungen,
  „neu“ seit letztem Aufklappen (pro Gerät `kt_journal`). Kontoblatt zeigt für Admins „eingetragen von …“.
  Jeder Eintrag antippbar: Verrechnung → `act.vrEdit`, Buchung → `act.bEdit`/`act.bSpeichern` (Art, Mitglied, Betrag, Datum,
  Text; setzt `geaendertVon/geaendertAm`, Löschen im selben Fenster).
- Startseite `vrHinweis()`: Verrechnungen mit mir (nicht von mir erfasst), bis der nächste Kegelabend nach dem Datum vorbei ist.

## 18. Geburtstagsspende (ab 1.11)
- Regel: Hat ein aktives Mitglied Geburtstag (`kontakte.json → geburtstag`), zahlt jedes **andere** aktive Mitglied
  (Eintritt ≤ Geburtstag) `verein.geburtstagBetrag` (Standard **7 €**, Admin: Strafenkatalog → Beiträge, 0 = aus) aufs Konto.
  Der Kassenwart überweist die Summe ans Geburtstagskind (z. B. PayPal), das Geburtstagskind spendet.
- Gilt für Geburtstage ab `verein.geburtstagAb` (Standard `GEB_AB` = 2026-12-05). 29.02. → 28.02. in Nicht-Schaltjahren.
- Ablage: `kasse.json → geburtstage[]` {id `<mid>:<jahr>`, mid, datum, betrag, mit[], ts, `ueberwiesen{am,von}`, `spende{am,wohin}`}.
  `gebFaellig()` berechnet noch nicht gespeicherte Geburtstage, `gebSichern()` (afterHook der Startseite, still) friert sie ein –
  danach ändern spätere Änderungen an Betrag/Mitgliedern nichts mehr. `gebListe()` = gespeichert ∪ berechnet, `konto()` bucht daraus.
- Startseite `gebHinweis()`: Geburtstagskind → „Alles Gute zum Geburtstag“ + `act.gebSpende` (Ziel optional, leer = nur „gespendet“);
  Kassenwart (`kassenwarte()` = Rolle kassenwart, sonst admin) → offene Überweisungen, `act.gebUeberwiesen` (Admin-Passwort)
  setzt `ueberwiesen` und legt eine Ausgabe (`kategorie:'Geburtstagsspende'`, `geb:id`) an. `gebMannschaft()` → „Rund um die Mannschaft“ (14 Tage).
- Push (Thema `geburtstag`, Gruppe **kasse**, `senden.cjs` mit eigenem `gebListe()` = gleiche Rechnung wie die App): morgens am
  Geburtstag Glückwunsch ans Geburtstagskind (`geb:<id>` im push-log) und an den Kassenwart „bitte überweisen“; solange nicht
  `ueberwiesen`, Erinnerung an den Kassenwart alle 3 Tage (max. 30 Tage). Bei Push auf kasse.json: neues `ueberwiesen` →
  Geburtstagskind, neue `spende` → Kassenwart.

## 19. Spielecke (ab 1.12): Kegelbahn + Duelle, Zapf-König, Pissoir-Profi, Gyros-Fresser, Kellnerin-Ausrede, Schluckspecht, Sudoku
- Reiter `spielecke` (🕹️, `vSpielecke()`), Abschnitt `SPIELECKE` in index.html (Kopfkommentar beschreibt das Datenformat).
  Aufbau: **Übersicht** mit einem großen Knopf je Spiel (`ECKE_SPIELE`, `.spiel-k`, Hinweis-Pille z. B. „⚔️ Du bist dran“), dahinter
  die Seite des Spiels über `S.ecke` (`act.ecke(k)`; zurück = „‹ Spielecke“, nach rechts wischen oder Reiter nochmal antippen).
  **Kegelbahn** (`kegel`): Spielen + Duell starten, Duelle, Letzte Duelle, Statistik (`miniBereich()` + Duell-Rangliste) – das Minispiel
  ist komplett hierher umgezogen. **Sudoku** (`sudoku`): `sudokuKarte()`, keine Statistik. `gehe('kegelbahn'|'zapf'|'sudoku')` springt direkt
  hin (Startseite „Zum Duell“, Push-Links `./?go=kegelbahn` bzw. `./?go=zapf`). Neues Spiel = Eintrag in `ECKE_SPIELE` + Seite in `vSpielecke()`. 7 Reiter → Leiste per CSS schmaler (`nav button{min-width:0}`).
- **Duell** (`duelle.json`): `{id, von, gegner|null, stufe locker|samos, n 5|10, ts, zuletzt, w{pid:[{h,t,ts}]}, status laeuft|fertig|abgebrochen,
  ende{ts,sieger,grund punkte|aufgabe|zeit|zurueck|abgelehnt|verfallen,von}}`. Abwechselnd je **ein** Wurf in die Vollen auf der
  Minispiel-Bahn (`minispiel(true, dm)` mit Duell-Optionen: 1 Wurf, Stufe fest, eigene Anzeigetafel, Ergebnis-Karte über `dm.onErgebnis`).
  Das Duell entsteht erst mit dem ersten Wurf (Op `duellNeu`), Würfe über Op `duellWurf` (prüft, wer dran ist, und den Index `i`),
  `duellDran(d)` → Person, `'*'` (offen, jeder außer `von`) oder null. Offenes Duell: erster Werfer wird `gegner`.
- Fristen: 3 Tage kein Wurf → kampflos verloren; offenes Duell ohne Gegner verfällt nach 7 Tagen. Eingetragen von irgendeinem Gerät
  (`duelleFristen()` → Op `duellAus` grund `zeit`, prüft die Frist mit `o.ts` erneut). Zurückziehen/ablehnen nur vor dem ersten
  Gegenwurf, aufgeben danach (= Niederlage). Beendete Duelle 30 Tage sichtbar, `bilanz` (Rangliste) bleibt (`duellBuchen()`).
- Startseite `duellHinweis()` („Du bist im Duell dran!“, offene Duelle anderer). Push: Thema `duell`, Gruppe **spiele** (siehe §13;
  `duelleMelden()` in senden.cjs mit eigenem `dW/dSum/dDran` = gleiche Rechnung wie die App).
- **Sudoku** (nur auf dem Gerät, keine Statistik): `sdErzeuge(stufe)` erzeugt mit dem Bitmasken-Löser `sdSuche` ein Rätsel mit genau
  einer Lösung (Vorgaben leicht 38 / mittel 31 / schwer 25). Stand in `kt_sudoku` `{stufe,p,s,u,no[],zeit,tipps,fertig}` (p/s/u = 81-stellige
  Strings). Vollbild `#sudo` (z-index 39, in `modalSperre`/Wischgesten-Ausnahmen), Notizen, Tipp, Konflikte rot, Tastatur am Laptop.
- **Zapf-König** (`zapf`, Abschnitt `ZAPF-KÖNIG`): Vollbild `#zapf` (`zapfSpiel(dm)`, Canvas `zapfZeichne`). Knopf/Glas gedrückt halten = zapfen,
  loslassen = Schaum setzt sich (`ZP.setzen` 2,5 s, `ZP.sinken`); in dieser Zeit erneut drücken = **nachzapfen** (sonst wären schäumende
  Fässer unschaffbar). Je Glas zufälliges Fass (`druck`, Schaumanteil `sa`). Punkte = 90 × (1 − |Bier − 0,8| / 0,08) + 10 Schaumkrone
  (Schaum 0,025–0,09, nur wenn Bier im Bereich); Überlauf = 0. Freies Spiel 3 Gläser (Ops `zapfGlas`/`zapfRunde` → `zapf.json`),
  `zapfBereich()` = Bilanz + „Zapf-König des Monats“ + ewiger Rekord.
- **Spaß-Spiele** (Abschnitt „Spaß-Spiele“ vor Sudoku): gemeinsames Vollbild `#ecke` (`ecOeffnen(titel, html)`, `ecZu()`, laufendes Spiel `EC`,
  gleiche CSS wie `#zapf` über `:is(#zapf,#ecke)`; in `modalSperre`, Wischgesten- und touchmove-Ausnahmen eingetragen). Statistik gemeinsam in
  `spielecke.json` (`ecSpeichern(sp,pkt,x)`, `ecBereich(sp)` = Bilanz + „… des Monats“ + ewiger Rekord, Texte in `EC_INFO`). Seiten über `seite()` in `vSpielecke()`.
  · **Pissoir-Profi** `pissoirSpiel()` (`PIS`): Zielen über das **Lenkfeld** unten (`geo()` → `pad`, verkleinertes Becken `m`
    bildet auf den Zielbereich `A` ab, `zielAus()`; Finger = `P.fgx/fgy` – nicht `P.fx`, das ist die Liste der Schwebetexte). Finger oberhalb
    des Lenkfelds: Zielpunkt 70 px über dem Finger. Verzögert, wackelt je Pegel 1–5 Bier.
    Blase 10 s Strahl, Druck lässt nach (Strahl fällt bis 12 % tiefer). Ziel 1 s getroffen = erledigt +25; daneben −30/s; Ende × Pegel-Bonus.
    Perfekter Test-Bot über das Lenkfeld ≈ 550 Punkte → Stufen 110/220/330.
  · **Gyros-Fresser** `gyrosSpiel()` (`GY`): 20 s tippen, Happen 25 g, Übelkeit +0,08 × (1 + g/2500) je Happen, −0,42/s. Voll → „Da gibt der Ouzo nochmal
    Pfötchen“, die Hälfte zählt. Ereignisse „Mehr Tzatze!“ (3 s ×2) und „Ouzo aufs Haus“ (−35 %, ab dem 4. +15 %). Mit Gefühl ≈ 2 kg ohne Ereignisse.
    Teller: Fleisch, Gyros-Tasche, Pita, Oliven, Tomate, Zwiebel (**keine Pommes** – gibt’s beim Griechen nicht), dahinter ein gezeichneter Gyros-Spieß.
  · **Schluckspecht** `fangSpiel()` (`SP`, `SP_ART`, sp `fang`): Getränke fallen von oben. Bier 🍺 (+10) und Ouzo (+15, schmales Glas milchig-weiß)
    antippen, Alkoholfrei (🍺 + grünes „0,0“) und Wasser (gleiches Glas, klar-blau) liegen lassen (−20). Promille +0,08/+0,13 → CSS-`blur` auf dem
    Canvas (max. 3,5 px), Geisterbild (doppelt sehen), Schwanken. Tempo und Menge steigen mit der Zeit. **Kein Überlappen:** Bahnen (Spalten),
    neues Getränk nur in eine Bahn, deren letztes weit genug unten ist, alle gleich schnell. Ende nach 5 durchgefallenen echten Getränken.
    Simulierter, mit Pegel ungenauer Spieler ≈ 420 Punkte nach ~65 s → Stufen 200/450/700. Emojis im Canvas: vorher `fillStyle` deckend setzen
    (sonst übernimmt Chrome die Transparenz der letzten Farbe).
  · **Kellnerin-Ausrede** `ausredeSpiel()` (`AR`, Textfläche `.ar-feld` statt Canvas): 5 Anrufe aus `AUSR_LAGEN` (27 Lagen über `arL(ic,kurz,text,top[],mittel[],mies[],wer)`,
    je 3 Top/Mittel/Mies, bewusst herb – ab 18; `wer` = Anrufer, Standard „Schatz“), 12 s (`AR.zeit`). **Namen:** `{A}`/`{B}` im Text → `arFill()` mit zufälligen
    anderen aktiven Mitgliedern (`arNamen()`, Spitznamen aus verein.json – nie echte Namen fest in den Code schreiben, Repo ist öffentlich; Demo: Ersatznamen).
    **Abwechslung:** `kt_ar_zul` merkt gesehene Lagen (ungesehene zuerst) und Ausreden (Gewicht ×0,1). Eigene Ausreden aller Nutzer (`ausreden.json`,
    `act.arNeu/arSpeichern/arDel`) werden 3× gewichtet, eingebaute „passt immer“ 0,35×. Auf der Spielseite steht nur die Anzahl (`arListe()`); die Liste
    selbst (`arListeHtml()`) gibt es nur im Fenster „Ausrede ergänzen“, damit man im Spiel nicht schon die Top-Antwort kennt. Löschen: Verfasser oder Admin (zweimal tippen).
- **Töne** (`KT`, ohne Sounddateien): Kompressor + Raumhall; `holz()` mit festen Eigenfrequenzen (modal), `rollen()` braunes Rauschen mit Rumpeln, `jubel()`
  Menge + Klatschen + Pfiff, `pudel()` „Ooohh“ (Stimmen mit Formanten), `fluss(art)` Plätschern mit Blubberblasen (zapf/strahl/boden), `ding/mampf/wuerg/klingel`.
  Pegel mit OfflineAudioContext gemessen (Spitzen ≈ 0,3–1,2 vor dem Kompressor).
- **Duelle für mehrere Spiele vorbereitet:** `DSPIEL` (Texte, Anzahl, Bilanz-Schlüssel, Ziel-Seite je Spiel), `dSp(d)`/`dCfg(d)`,
  `duellBereich(sp)`/`duellRang(sp)`, senden.cjs `dArt(d)`. **Zapf-Duelle sind auf Max' Wunsch ausgeblendet** (kein Knopf, keine Liste auf der
  Zapf-Seite); Duelle gibt es vorerst nur auf der Kegelbahn. Wieder einschalten = in `vSpielecke()` Knopf `act.duellNeu('','zapf')`, `duellBereich('zapf')`,
  `duellRang('zapf')` und `pille('zapf')` ergänzen – der übrige Code (Zapf-Zug in `duellSpielen`, Texte) ist noch da.

## 20. Umfragen & Zugang (ab 1.12)
- **Umfrage** = Pinnwand-Eintrag mit `kat:'umfrage'` und `umfrage{optionen[2–6], mehrfach, stimmen{id:[i]}}`. `umfrageHtml()`, Op `umfStimme`
  (einfach: ersetzt, mehrfach: umschalten, nochmal tippen = zurück). Kein 👍/👎 bei Umfragen. Push „📊 Neue Umfrage“ (Gruppe pinnwand).
- **Zugang (Token) läuft ab:** GitHub gibt das Ablaufdatum nicht an Webseiten heraus (Header nicht per CORS lesbar) → Admin trägt es in
  Admin → „🔗 Einladungslink & Zugang“ ein (`verein.zugangBis`, `act.zugangSetzen`, Admin-Passwort). `zugangHinweis()` auf der Startseite
  für Mitglieder mit Rolle admin ab 30 Tagen vorher, mit Schritt-für-Schritt-Anleitung. Push an Admins siehe §13. Fehler 401 zeigt
  „bitte beim Admin einen neuen Einladungslink holen“.

