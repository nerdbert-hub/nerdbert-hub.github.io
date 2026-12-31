# Nerdbert Design

Nerdbert ist das persönliche Notizbuch von Nerdbert Designs. Hextra v0.13.1 liefert Grundlayout, Typografie und Komponenten. Die verbindlichen Projektwerte stehen in [custom.css](assets/css/custom.css). Navigation und Logo sind in [hugo.yaml](hugo.yaml) konfiguriert. [Hextra Customization](https://imfing.github.io/hextra/docs/advanced/customization/)

## Logo und Pattern

- Nutze das unveränderte Original-SVG als Markenzeichen. In der Navbar steht es mit `36 × 36` CSS-Pixeln neben dem Namen Nerdbert. In der Hero-Grafik steht es auf dem dunklen Pattern und ist dekorativ. Lass das Seitenverhältnis und die Originalfarben einschließlich des Freiraums im SVG bestehen. [Logo](static/images/nerdbert/logo.svg)
- Das originale PNG-Pattern mit `2366 × 1331` Pixeln bleibt auf die rechte Hero-Fläche begrenzt. Auf schmalen Ansichten rückt diese Fläche unter die Einführung. Navbar, Karten und Leseflächen behalten ihre neutralen Hintergründe. [Pattern](static/images/nerdbert/pattern.png)
- Das Pattern liegt als wiederholbarer CSS-Hintergrund auf `#111`. Der Hero-Shortcode setzt `--nerdbert-pattern-image` mit einem Hugo-relativen Pfad. `--nerdbert-pattern-size` steht für das PNG auf `64rem auto`. Ersetze für eine spätere nahtlose SVG-Kachel den Bildpfad und passe diese Größe an den Rapport an. [Hero-Shortcode](layouts/_shortcodes/nerdbert-hero.html)

## Farben

Die Primärfarbe `#FEBC11` kommt aus der Brille im Logo. `--nerdbert-brand` setzt Hextras Primärstufe 500 exakt auf diesen Wert. Farbton `43.291deg`, Sättigung `99.163%` und Helligkeit `53.137%` speisen Hextras übrige Abstufungen. Links und Fokus verwenden im hellen Modus dunklere Werte, damit sie sich von den hellen Flächen abheben.

| Rolle | CSS-Variable | Light Mode | Dark Mode |
| --- | --- | --- | --- |
| Seite | `--nerdbert-page` | Hextra White `#fff` | Hextra Dark `#111` |
| Footer und Codefläche | `--nerdbert-surface` | Gray 100 `oklch(96.7% .003 264.542)` | Neutral 900 `oklch(20.5% 0 0)` |
| Fließtext | `--nerdbert-text` | Hextra Black `#000` | Gray 100 `oklch(96.7% .003 264.542)` |
| Vorspann und Metadaten | `--nerdbert-muted` | Gray 600 `oklch(44.6% .03 256.802)` | Gray 400 `oklch(70.7% .022 261.325)` |
| Dezenter Rahmen | `--nerdbert-border` | Gray 200 `oklch(92.8% .006 264.531)` | Neutral 800 `oklch(26.9% 0 0)` |
| Links und aktiver Text | `--nerdbert-link`, `--nerdbert-active-text` | `#745000` | `#FEBC11` |
| Tastaturfokus und aktiver Tab-Rand | `--nerdbert-focus` | `#8A6000` | `#FEBC11` |
| Aktive Navbar-Fläche | `--nerdbert-active-bg` | `#FFF4D1` | Neutral 800 `oklch(26.9% 0 0)` |

Fließtextlinks sind unterstrichen. Die aktive Navigation kombiniert Fläche und Unterstreichung. Für gelb gefüllte Bedienelemente gilt schwarzer Text, etwa beim fokussierten Sprunglink. Hinweise behalten ihre semantischen Hextra-Farben mit Icon und Typbezeichnung.

## Typografie, Maße und Flächen

- Nutze Hextras System-Sans-Serif für Oberfläche und Lesetext sowie den System-Monospace-Stack für Code. Der Seitentitel ist die `h1`. Beginne Abschnitte mit `##` und unterteile sie mit `###`. Die Hero-Überschrift und der Untertitel kommen aus Hextras Shortcodes.
- Seite, Navbar und Footer bleiben bei Hextras `normal` mit maximal `80rem`. Der Blog-Content-Container hat maximal `72rem`. Die Liste „Aktuelle Beiträge“ bleibt bei maximal `46rem`. Die Navbar ist `3.5rem` hoch.
- Der lokale Abschnittsabstand beträgt `2rem`, Hextras Kartenabstand `1rem`. Die Hero-Fläche ist mindestens `11rem` hoch, ab `48rem` Fensterbreite mindestens `15rem`. Sie nutzt einen `1px`-Rahmen und `0.75rem` Rundung. Ergänzte Navbar-Bedienelemente verwenden `0.375rem` Rundung.
- Behalte die feinen Hextra-Rahmen und Schatten. Cards haben `0.5rem` Rundung und einen zurückhaltenden Schatten im hellen Modus. Codeblöcke nutzen Hextras `0.75rem` Rundung. Der Hero arbeitet mit Rahmen und Patternfläche.

## Komponenten

| Komponente | Regel |
| --- | --- |
| Navbar | Verwende Hextras fixe Navigation, Suche und Farbschema-Wahl. Bluesky steht zuerst unter den Profillinks, gefolgt von Linktree. GitHub und der Patreon-Support sind als zusätzliche Icons verfügbar. Unter `40rem` bleiben Bluesky und Linktree in der Navbar, und Patreon ist weiter im Footer erreichbar. [Profilquelle](https://linktr.ee/nerdbert) |
| Footer | Behalte die neutrale Hextra-Fläche und den Hextra-Hinweis. Der Footer bietet die native Sprachwahl und den beschrifteten Patreon-Link. |
| Hero | Platziere Einführung und Markenmotiv nebeneinander ab `48rem`. Auf schmaleren Ansichten steht die Einführung vor dem Motiv. Die Darstellung enthält keinen Text im Pattern. |
| Cards | Nutze die Hextra-Karten als gefilterte Einstiege in Garden, Journal und Reviews. Titel und Beschreibung stammen aus den jeweiligen Einstiegsseiten. Darunter folgen die neuesten Beiträge. |
| Tags | Nutze Hextras verlinkte `#Tags` in den Übersichten und vor dem Artikeltext. Tags zeigen Themen. Badges kennzeichnen bei Bedarf einen Status. |
| Alerts und Callouts | Blau steht für `NOTE`, Grün für `TIP`, Violett für `IMPORTANT`, Amber für `WARNING` und Rot für `CAUTION`. Klappe nur optionale Details ein. |
| Code | Nutze Chroma für sprachbezogene Syntaxfarben und die neutrale Codefläche. Erhalte horizontales Scrollen sowie Hextras Dateiname- und Kopierfunktion. [Markdown-Konventionen](MARKDOWN.md) |

## Vorschau und Barrierefreiheit

Das Farbschema folgt standardmäßig dem System und lässt sich über Hextras Umschalter wählen. Prüfe Startseite und Stiltestseite in beiden Modi und auf schmalen und breiten Ansichten. Tastaturfokus erhält `2px` Kontur mit `2px` Abstand. Prüfe auch das mobile Menü, die Suche, die Links und die Zustände der Stiltest-Komponenten. Das Pattern bleibt dekorativ. Informative Bilder behalten Alt-Texte. [Vorschau und Build](README.md)
