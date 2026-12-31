# Nerdblog

Nerdblog ist das Repository der Nerdbert-Website von Nerdbert Designs. Die Website sammelt technische Notizen, Anleitungen und kleine Experimente. Sie ist unter [nerdbert-hub.github.io](https://nerdbert-hub.github.io/) erreichbar.

## Projektstruktur

| Pfad | Inhalt |
| --- | --- |
| `content/blog/` | Veröffentlichte Beiträge und ihre Page Bundles |
| `content/garden.md`, `content/journal.md`, `content/reviews.md` | Gefilterte Einstiegsseiten und ihre deutschen Entsprechungen |
| `content/` | Startseite, Über-Seite, Archiv, Taxonomie-Seiten und vorhandene Starter-Dokumentation unter `docs/` |
| `archetypes/` | Markdown-Vorlagen für Garden, Journal und Reviews |
| `hugo.yaml`, `go.mod`, `go.sum` | Website-Konfiguration und festgelegtes Hextra-Modul |
| `layouts/_partials/custom/`, `layouts/_shortcodes/`, `assets/css/custom.css` | Lokale Hextra-Ergänzungen für Startseite, Beiträge, Footer und Markenfarben |
| `static/images/nerdbert/` | Original-SVG und Original-Pattern für die Website |
| `.github/workflows/pages.yaml` | Build und Veröffentlichung auf GitHub Pages |
| `preview/`, `private/drafts/` | Vorschau-Konfigurationen und lokal ignorierte Entwürfe |

## Werkzeuge und Workflow

- Lokal verifiziert sind Hugo Extended `0.156.0`, Go `1.26.12` und Git `2.56.1.windows.2`. Der Workflow übernimmt Git vom Runner `ubuntu-latest`.
- Hextra `v0.13.1` ist als Hugo Module in `go.mod` festgelegt. Prüfe die Auflösung mit `hugo mod graph`. [Hextra v0.13.1](https://github.com/imfing/hextra/releases/tag/v0.13.1)
- GitHub Actions verwendet `actions/checkout@v6`, `actions/setup-go@v6`, `actions/configure-pages@v5`, `actions/upload-pages-artifact@v4` und `actions/deploy-pages@v4`. Der Workflow liest die Go-Version aus `go.mod`, installiert Hugo Extended `0.156.0` und übernimmt die Base-URL von GitHub Pages.
- Nutze zuerst Hugo-Konfiguration, Hextra-Layouts und vorhandene Shortcodes. Prüfe neue Abhängigkeiten erst, wenn diese Mittel für die Aufgabe fehlen.
- Prüfe Änderungen mit `hugo server -D --renderToMemory` und führe `hugo --gc --minify` aus. Teste geänderte Links und Medien auch unter einem Pages-Unterpfad. Die [README](README.md) enthält die Befehle und die Vorschau der Stiltestseite.
- Ein Push auf `main` startet Build und Deployment. Der Workflow lässt sich auf `main` auch manuell starten. `public/` und `resources/` bleiben lokal. Schreibe unveröffentlichte Beiträge in `private/drafts/` und halte Patreon-Originale sowie vertrauliche Medien außerhalb von `content/` und `static/`. Übernimm nach Freigabe nur zur Veröffentlichung bestimmte Dateien.

## Beiträge und Sprache

Englisch steht am Hauptpfad, Deutsch unter `/de/`. Hugo verbindet `index.en.md` und `index.de.md` im selben Bundle. Übersetze einen Beitrag, wenn eine zweite Fassung sinnvoll ist. Der deutsche Auftakt behält seine historische URL. Erhalte bestehende Artikelpfade bei Änderungen. [Hextra-Sprachkonfiguration](https://imfing.github.io/hextra/docs/advanced/multi-language/)

Garden sammelt Tutorials, Guides, How-tos, Experimente und Wissensartikel. Journal enthält persönliche Notizen und Projekt-Updates. Reviews umfasst Tischrollenspiele, Videospiele, Software, Hardware und Produkte. Jeder Beitrag hat genau einen Bereich über `area: garden`, `area: journal` oder `area: reviews`. Blog und Archiv bleiben gemeinsame Chroniken. Verknüpfe verwandte Inhalte per Link. Für einen neuen Anzeigenamen des Gardens ändere den Titel seiner Einstiegsseiten. Der Bereichsschlüssel und der URL-Pfad bleiben stabil.

Verwende YAML-Frontmatter nach dem gewählten Archetype. Pflege `title`, `date`, `description`, `tags`, `draft`, `lastmod` und `area`. `date` ist das Veröffentlichungsdatum. Ändere `lastmod` bei inhaltlichen Aktualisierungen. Garden kann `maturity` mit `Seedling`, `Growing` oder `Mature` verwenden. Reviews kann `rating` und im Text Pro, Contra und Fazit enthalten, wenn sie zum Beitrag passen.

Verwende Tags bereichs- und sprachübergreifend in derselben Schreibweise. Prüfe vorhandene Begriffe, bevor du Tags wie `Graphic Design`, `Coding`, `Tools`, `Technology`, `Tabletop RPGs` oder `Gaming` neu verwendest. Lege einen weiteren Tag an, wenn bestehende Begriffe das Thema nicht abdecken. Für die Veröffentlichung gilt der [Workflow in der README](README.md#vom-entwurf-zur-veröffentlichung).

~~~yaml
---
title: "Convert minutes to seconds"
date: 2026-12-30
lastmod: 2026-12-30
description: "A short example of converting minutes to seconds."
draft: true
area: garden
tags:
  - Tools
---
~~~

- Der Seitentitel kommt aus dem Frontmatter. Beginne Abschnitte mit `##` und unterteile sie mit `###`. Nutze Tabellen für vergleichbare Werte, Aufzählungen für gleichrangige Punkte und nummerierte Listen für Abläufe. Gib bei Codeblöcken die Sprache an.
- Lege Beiträge mit eigenen Medien als Page Bundle an, etwa `private/drafts/blog/my-post/index.en.md`. Lege Bilder neben die Markdown-Datei und verwende Dateinamen mit Kleinschreibung und Bindestrichen. Beschreibe im Alt-Text die Information, die das Bild vermittelt.
- Nutze für interne Links relative Pfade oder Hugos `relref`. Verwende in Menüs `pageRef` für Inhaltsseiten und in Templates `.RelPermalink`. Prüfe, dass Links den Pages-Unterpfad enthalten oder relativ dazu auflösen.
- Verwende native Markdown-Alerts mit `NOTE`, `TIP`, `IMPORTANT`, `WARNING` und `CAUTION`. Hextra und Obsidian unterstützen zusätzlich einklappbare Alerts. Die [Markdown-Referenz](MARKDOWN.md) enthält Beispiele für alle geprüften Komponenten.

~~~md
![One minute equals 60 seconds](eine-minute.png)
[Blog overview](../)
[Archive]({{< relref "/archives" >}})

> [!NOTE]
> Input values represent minutes.

> [!TIP]- Optional details
> Five minutes contain 300 seconds.
~~~

## Skills und Leitfäden

- **Ponytail** für kleine Änderungen mit vorhandenen Hugo- und Hextra-Mitteln.
- **Unslop** und **Technical Writing** für klare Anleitungen mit ausführbaren Befehlen. **Write Like Me** für Blogtexte, wenn geeignete Schreibproben verfügbar sind.
- **Frontend Design** bei späteren visuellen Änderungen. Die Frontend-Design-Vorgaben der Umgebung sind verfügbar. Ein gleichnamiger separater Skill ist hier nicht installiert.
- **Verification Before Completion** für frisch ausgeführte Vorschau- und Build-Prüfungen vor dem Abschluss.

Gestaltungsentscheidungen gehören in [DESIGN.md](DESIGN.md). Stimme, Aufbau und Regeln für zweisprachige Beiträge stehen in [WRITING.md](WRITING.md).
