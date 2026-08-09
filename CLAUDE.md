# Portfolio-Website — Projektkontext

## Ziel der Seite
Persönliche Portfolio-Website für Johannes, verlinkbar in Lebenslauf/LinkedIn.
Positionierung (Stand: zweite Design-Iteration): Senior Product Manager bei
KMS Mobility Solutions (Plattform „OneOS"), mit Fokus auf KI-Features, die es
bis in ein Live-Produkt schaffen (Chat-/Dashboard-Agent, OCR), 0-to-1-Aufbau
eines neuen Segments, und eigene Tools/Agenten (Johnny AI). Arbeitgeber wird
hier — anders als in der ersten Iteration — explizit genannt, weil er als
Beleg ("was schon in Produktion läuft") dient.

## Domain & Hosting
- Domain: johanneskunze.com (via Namecheap)
- Hosting: Vercel, verbunden mit GitHub-Repo github.com/jknze/Johanneskunze_portfolio
  (Auto-Deploy bei jedem Push auf main)
- `johanneskunze.com` leitet per 308 auf `www.johanneskunze.com` (Production-Domain),
  daher zeigen Canonical- und OG-URLs auf die www-Variante

## Dateistruktur
Statische Multi-Page-Site, kein Build-Step. Fünf gleichrangige Seiten mit
durchgängiger Navigation (Start · Arbeitsweise · Projekte · Über mich ·
Kontakt) statt der früheren Einzelseite mit Anker-Sprungmarken:
- `index.html` — Startseite (Hero, Proof-Band „was schon in Produktion läuft",
  drei Kernangebote, Projekt-Ausschnitt, Kontakt-Footer)
- `arbeitsweise.html` — Haltung, 6-stufiger AI-nativer Produktprozess, Toolkit
- `projekte.html` — Johnny AI ausführlich (inkl. 4 Screenshots + Workflow),
  drei weitere Projekte (NextBahn, Russian Case Trainer, SlowMind)
- `ueber-mich.html` — Werdegang, Kompetenzen, Stationen, Ausbildung, Sprachen
- `kontakt.html` — Kontaktwege, Gesprächsthemen
- `impressum.html`, `datenschutz.html` — Rechtliches (eigener schlanker
  Header/Footer statt der vollen Navigation, Inhalt unverändert)
- `assets/site.css` — gemeinsames Stylesheet aller Seiten (Design-Tokens als
  CSS-Variablen in `:root`, wiederverwendbare Klassen statt Inline-Styles)
- `assets/fonts.css` + `assets/fonts/*.woff2` — selbst gehostete Schriften
- `assets/img/` — Screenshots, Porträt, OG-Bilder
- `assets/favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`

Alte Struktur (eine `index.html` mit Anker-Sektionen `#johnny`/`#haltung`/
`#kontakt` plus separater `ueber-mich.html`) wurde mit diesem Redesign
vollständig ersetzt — Links auf die alten Anker existieren nicht mehr.

Lokale Vorschau: `.claude/launch.json` startet einen Python-Server (nicht im Repo,
via .gitignore ausgeschlossen). Achtung: ein `python3 -m http.server` direkt im
Projektordner scheitert, weil `os.getcwd()` im iCloud-Pfad von der Sandbox
blockiert wird — deshalb serviert das Skript aus einem Spiegel im Scratchpad.

## Inhalt der Seite (umgesetzt)
- Start: Hero ("Ich baue KI-Produktprozesse — und bringe sie in Produktion"),
  Proof-Band zur aktuellen Rolle (Senior PM bei KMS Mobility Solutions,
  Plattform OneOS) mit vier Production-Beispielen (Chat-Agent, Dashboard-Agent,
  OCR, SME-Segment 0-to-1), drei Kernangebote, Johnny-AI-Aufmacher + drei
  weitere Projektkacheln, Kontakt-Footer
- "Arbeitsweise": Haltungs-Statement ("KI soll die Arbeit übernehmen, die
  nicht menschlich ist"), 6-stufiger AI-nativer Produktprozess (inkl.
  Agent-Harness als eigene Phase), Toolkit-Tags
- "Projekte": Johnny AI ausführlich — selbst gebautes natives macOS-Tool für
  Meeting-Transkription, komplett lokal/offline (NVIDIA Parakeet oder
  Whisper, lokale Sprechererkennung), optionale Zusammenfassung lokal via
  Ollama oder per API, Kalenderintegration, Übergabe an Claude Code
  → Screenshot-Plätze aktuell Platzhalter (`.shot-placeholder`), siehe
    TODO unten — die vier zuvor eingebundenen Screenshots zeigten ein
    echtes Kundenmeeting und wurden entfernt
  Dazu drei weitere Projekte: NextBahn (Berlin-ÖPNV, standortbasiert),
  Russian Case Trainer (Multiple-Choice-App zum Üben russischer Fälle),
  SlowMind (deutschsprachige Hypno-Meditation-App, bewusst nicht
  weitergeführtes Konzept/Prototyp)
- "Über mich": Werdegang von Wirtschaftspsychologie/Behavioral Economics zur
  Produktverantwortung, Kernkompetenzen, Stationen (inkl. Choice AG, Raisin
  GmbH, Auslandspraktikum Moskau), Ausbildung, Auslandsaufenthalte, Sprachen,
  Zertifikate, Engagement, Porträtfoto
- "Kontakt": Kontaktwege (E-Mail, LinkedIn), Themen für Austausch
- Footer auf jeder Seite: E-Mail + LinkedIn (Start/Kontakt/Über-mich),
  Impressum/Datenschutz-Links (alle Seiten)

## Offene TODOs
- [ ] **Johnny-AI-Screenshots ersetzen.** Die vier Screenshots aus dem
      Design-Export (Hauptfenster, Transkript, Zusammenfassung, Modelle)
      zeigten alle dieselbe echte Aufnahme eines Kundenmeetings
      ("Discovery Partnerportal-Integration – Ostermann Consulting") mit
      echten vollen Namen von Teilnehmenden (Julia Krämer, Daniel Ostermann,
      Fabian Wei) und vertraulichen Anforderungsdetails; die Sidebar zeigte
      zusätzlich weitere echte Meeting-Titel/Namen. Wurden entfernt (Bilder
      gelöscht, `index.html`/`projekte.html` zeigen `.shot-placeholder`),
      auch aus dem Open-Graph-Bild `og.jpg` (durch eine textbasierte Karte
      ersetzt). Für echte Screenshots: entweder mit Demo-/Fake-Daten neu
      aufnehmen oder vorhandene Aufnahmen mit Einverständnis der genannten
      Personen/des Kunden freigeben. Achtung: die alten Bilder stecken noch
      in der Git-Historie (Commit `661d8f3`) und ggf. im Vercel-Cache
      früherer Deployments — falls das relevant ist (Repo ist public auf
      GitHub), Historie separat bereinigen (z. B. BFG/`git filter-repo`) und
      alte Vercel-Deployments löschen.
- [ ] Inhalt zu "NextBahn" nochmal mit Johannes gegenprüfen — stammt
      ursprünglich aus einer früheren Claude-Design-Session
- [ ] Falls NextBahn und/oder Russian Case Trainer öffentlich erreichbar
      sind: direkte Links in den Projektkarten ergänzen
- [ ] Optional: kurzes GIF/Video von Johnny AI statt reiner Standbilder (mit
      anonymisierten/Demo-Daten)
- [ ] Impressum/Datenschutz sind selbst erstellte Texte, keine Rechtsberatung —
      im Zweifel juristisch prüfen lassen. Inhaltlich unverändert seit der
      letzten Prüfung (siehe Redesign-Notiz unten).
- [ ] Lebenslauf-PDF (`Johannes_Kunze_Lebenslauf_2026_latest.pdf` aus dem
      Design-Export) ist bewusst NICHT im Repo/online: nirgends verlinkt und
      enthält personenbezogene Daten. Bei Bedarf bewusst einbinden.
- [x] Redesign auf 5 Einzelseiten (Start/Arbeitsweise/Projekte/Über
      mich/Kontakt) mit neuer Positionierung (Senior PM, KMS Mobility
      Solutions) umgesetzt; Navy/Terrakotta-Palette ersetzt das vorherige
      Creme/Braun
- [x] Echte E-Mail (johannes_kunze@hotmail.de) und LinkedIn-URL im Footer
- [x] Screenshot-Platzhalter durch echte Screenshots ersetzt; Porträts waren
      im Design-Export vertauscht (Start-Slot enthielt das Hochkant-Foto,
      Über-mich-Slot das Querformat) — beim Import korrigiert
- [x] GitHub-Repo aufgesetzt, mit Vercel verbunden, DNS bei Namecheap umgestellt —
      Seite läuft live unter johanneskunze.com
- [x] Google Fonts lokal eingebunden (kein Request an fonts.googleapis.com mehr,
      damit auch keine IP-Übertragung an Google) — ungenutztes "Fraunces" entfernt
- [x] Favicon (serifenbetontes "J") und Open-Graph-Tags ergänzt/aktualisiert

## Design
Editorial/Zeitungs-Look, zweite Iteration: Navy (#13203a) als Trägerfarbe für
Nav und dunkle Bänder, warmes Creme (#f4f1ea) als Seitengrund, Terrakotta-Akzent
(#c94b1e — abgelöst vom bräunlichen #8a5a3c der ersten Iteration), Newsreader
(Serif, Überschriften) + IBM Plex Mono (Eyebrows/Labels) + Geist (Fließtext,
jetzt inkl. Schriftschnitt 600 für `<strong>`-Hervorhebungen im Proof-Band).
Alle Farben/Schriftfamilien als CSS-Variablen in `assets/site.css` (`:root`),
Komponentenklassen (`.card`, `.row`, `.tag`, `.btn--*`, …) statt Inline-Styles
je Element — neue Seiten sollten diese Klassen wiederverwenden statt neue
Inline-Styles zu erfinden.

Schriften werden lokal ausgeliefert (Subsets latin + latin-ext, `unicode-range`
sorgt dafür, dass der Browser nur die tatsächlich benötigten Dateien lädt).
Wenn eine Schrift/ein Schnitt ergänzt wird: woff2 nach `assets/fonts/` legen
und einen `@font-face`-Block in `assets/fonts.css` ergänzen — nicht von einer
CDN laden, sonst wird die Aussage in der Datenschutzerklärung falsch.

UI-Screenshots werden mit `object-fit: contain` in feste Rahmen gesetzt, damit
nichts abgeschnitten wird; Porträts nutzen `cover` (4:3 im Start-Hero, 4:5 auf
Über mich).

Impressum/Datenschutz behalten bewusst einen eigenen, schlanken Header (nur
Brand + "← Startseite", keine volle Navigation) statt der fünfteiligen
Hauptnavigation — passend zu ihrer Nebenrolle als Rechtsseiten.
