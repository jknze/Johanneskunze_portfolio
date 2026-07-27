# Portfolio-Website — Projektkontext

## Ziel der Seite
Persönliche Portfolio-Website für Johannes, verlinkbar in Lebenslauf/LinkedIn.
Positionierung: Produktmanager mit Fokus auf AI-native Produktprozesse und
agentische Workflows. Bewusst generisch gehalten — aktueller Arbeitgeber wird
nicht genannt, keine explizite Freelancer-Positionierung, eher offen für
interessante Anfragen/Projekte.

## Domain & Hosting
- Domain: johanneskunze.com (bereits gekauft via Namecheap)
- Geplanter Hosting-Stack: Vercel oder Cloudflare Pages, verbunden mit einem
  GitHub-Repo (Auto-Deploy bei jedem Push)
- Aktuell: statische Single-Page-Site (index.html mit eingebettetem CSS)

## Inhalt der Seite (bereits umgesetzt)
- Hero: Vorstellung als Produktmanager, Fokus AI-native Prozesse
- Hauptprojekt "Johnny AI": selbst gebautes natives macOS-Tool für
  Meeting-Transkription. Kernpunkte: läuft komplett lokal/offline (NVIDIA
  Parakeet für Transkription, lokale Sprechererkennung), optionale
  Zusammenfassung lokal via Ollama oder per API, Kalenderintegration, direkte
  Übergabe von Transkript/Zusammenfassung an Claude Code, selbst entwickelt
  mit Claude Code, im täglichen Einsatz bei Johannes und Kollegen
- Abschnitt "Arbeitsweise": Haltung zu KI/Produktarbeit, 6-stufiger
  AI-nativer Produktprozess, Toolkit-Tags
- Weitere Projekte: NextBahn Berlin (Berlin-ÖPNV-App, standortbasiert),
  Russian Case Trainer (Multiple-Choice-App zum Üben russischer Fälle),
  SlowMind (deutschsprachige Hypno-Meditation-App, bewusst nicht
  weitergeführtes Konzept/Prototyp)
- Kontakt-Sektion im Footer

## Offene TODOs
- [ ] Platzhalter-E-Mail `hallo@dein-name.de` im Footer durch echte Adresse ersetzen
- [ ] Platzhalter-Links für LinkedIn und GitHub im Footer durch echte Profil-URLs ersetzen
- [ ] Vier Screenshot-Platzhalter in der Johnny-AI-Sektion durch echte Screenshots ersetzen
      (Hauptfenster im Format 16:10, drei weitere im Format 4:3: Transkript-Ansicht,
      Zusammenfassung/Aufgaben, lokale Modelle/Kalender)
- [ ] Inhalt zu "NextBahn Berlin" nochmal mit Johannes gegenprüfen — stammt aus einer
      früheren Claude-Design-Session, war in diesem Chat noch nicht im Detail bestätigt
- [ ] GitHub-Repo aufsetzen (öffentlich ist hier unproblematisch, kein sensibler Code),
      mit Vercel/Cloudflare Pages verbinden, DNS bei Namecheap auf den Host zeigen lassen

## Design
Editorial/Zeitungs-Look: warmer Creme-Hintergrund (#efece4), Terrakotta-Akzent
(#8a5a3c), Newsreader (Serif, Überschriften) + IBM Plex Mono (Eyebrows/Labels) +
Geist (Fließtext). Alles in index.html als eine Datei, kein Build-Step nötig.
