# Portfolio-Website — Projektkontext

## Ziel der Seite
Persönliche Portfolio-Website für Johannes, verlinkbar in Lebenslauf/LinkedIn.
Positionierung: Produktmanager mit Fokus auf AI-native Produktprozesse und
agentische Workflows. Bewusst generisch gehalten — aktueller Arbeitgeber wird
nicht genannt, keine explizite Freelancer-Positionierung, eher offen für
interessante Anfragen/Projekte.

## Domain & Hosting
- Domain: johanneskunze.com (via Namecheap)
- Hosting: Vercel, verbunden mit GitHub-Repo github.com/jknze/Johanneskunze_portfolio
  (Auto-Deploy bei jedem Push auf main)
- `johanneskunze.com` leitet per 308 auf `www.johanneskunze.com` (Production-Domain),
  daher zeigen Canonical- und OG-URLs auf die www-Variante

## Dateistruktur
Statische Multi-Page-Site, kein Build-Step:
- `index.html` — Startseite (Hero, Johnny AI, Arbeitsweise, weitere Projekte, Kontakt)
- `ueber-mich.html` — Werdegang, Kompetenzen, Stationen, Ausbildung, Sprachen
- `impressum.html`, `datenschutz.html` — Rechtliches
- `assets/site.css` — gemeinsames Stylesheet aller Seiten
- `assets/fonts.css` + `assets/fonts/*.woff2` — selbst gehostete Schriften
- `assets/img/` — Screenshots, Porträt, OG-Bilder
- `assets/favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`

Lokale Vorschau: `.claude/launch.json` startet einen Python-Server (nicht im Repo,
via .gitignore ausgeschlossen). Achtung: ein `python3 -m http.server` direkt im
Projektordner scheitert, weil `os.getcwd()` im iCloud-Pfad von der Sandbox
blockiert wird — deshalb serviert das Skript aus einem Spiegel im Scratchpad.

## Inhalt der Seite (umgesetzt)
- Hero: Vorstellung als Produktmanager, Fokus AI-native Prozesse
- Hauptprojekt "Johnny AI": selbst gebautes natives macOS-Tool für
  Meeting-Transkription. Kernpunkte: läuft komplett lokal/offline (NVIDIA
  Parakeet für Transkription, lokale Sprechererkennung), optionale
  Zusammenfassung lokal via Ollama oder per API, Kalenderintegration, direkte
  Übergabe von Transkript/Zusammenfassung an Claude Code, selbst entwickelt
  mit Claude Code, im täglichen Einsatz bei Johannes und Kollegen
  → vier echte Screenshots: Hauptfenster/Zusammenfassung, Transkript,
    Modell-Einstellungen, Sprecher-Verwaltung
- Abschnitt "Arbeitsweise": Haltung zu KI/Produktarbeit, 6-stufiger
  AI-nativer Produktprozess, Toolkit-Tags
- Weitere Projekte: NextBahn Berlin (Berlin-ÖPNV-App, standortbasiert),
  Russian Case Trainer (Multiple-Choice-App zum Üben russischer Fälle),
  SlowMind (deutschsprachige Hypno-Meditation-App, bewusst nicht
  weitergeführtes Konzept/Prototyp)
- Unterseite "Über mich": Werdegang von Wirtschaftspsychologie/Behavioral
  Economics zur Produktverantwortung, Stationen, Ausbildung, Auslandsaufenthalte,
  Sprachen, Zertifikate, Engagement, Porträtfoto
- Kontakt im Footer (E-Mail + LinkedIn), Footer-Leiste mit Impressum/Datenschutz

## Offene TODOs
- [ ] Inhalt zu "NextBahn Berlin" nochmal mit Johannes gegenprüfen — stammt aus einer
      früheren Claude-Design-Session, war noch nicht im Detail bestätigt
- [ ] Falls NextBahn Berlin und/oder Russian Case Trainer öffentlich erreichbar sind:
      direkte Links in den Projektkarten ergänzen
- [ ] Optional: kurzes GIF/Video von Johnny AI statt reiner Standbilder
- [ ] Impressum/Datenschutz sind selbst erstellte Texte, keine Rechtsberatung —
      im Zweifel juristisch prüfen lassen
- [ ] Lebenslauf-PDF (`Johannes_Kunze_Lebenslauf_2026_latest.pdf` aus dem
      Design-Export) ist bewusst NICHT im Repo/online: nirgends verlinkt und
      enthält personenbezogene Daten. Bei Bedarf bewusst einbinden.
- [x] Echte E-Mail (johannes_kunze@hotmail.de) und LinkedIn-URL im Footer
      (GitHub-Link im neuen Design entfallen)
- [x] Screenshot-Platzhalter durch echte Screenshots ersetzt
- [x] GitHub-Repo aufgesetzt, mit Vercel verbunden, DNS bei Namecheap umgestellt —
      Seite läuft live unter johanneskunze.com
- [x] Google Fonts lokal eingebunden (kein Request an fonts.googleapis.com mehr,
      damit auch keine IP-Übertragung an Google) — ungenutztes "Fraunces" entfernt
- [x] Favicon (serifenbetontes "J" auf Terrakotta) und Open-Graph-Tags ergänzt

## Design
Editorial/Zeitungs-Look: warmer Creme-Hintergrund (#efece4), Terrakotta-Akzent
(#8a5a3c), Newsreader (Serif, Überschriften) + IBM Plex Mono (Eyebrows/Labels) +
Geist (Fließtext). Alle Farben als CSS-Variablen in `assets/site.css`.

Schriften werden lokal ausgeliefert (Subsets latin + latin-ext, `unicode-range`
sorgt dafür, dass der Browser nur die tatsächlich benötigten Dateien lädt).
Wenn eine Schrift ergänzt wird: woff2 nach `assets/fonts/` legen und einen
`@font-face`-Block in `assets/fonts.css` ergänzen — nicht von einer CDN laden,
sonst wird die Aussage in der Datenschutzerklärung falsch.

UI-Screenshots werden mit `object-fit: contain` in feste Rahmen gesetzt, damit
nichts abgeschnitten wird; das Porträt nutzt `cover` in einem 4:5-Rahmen.
