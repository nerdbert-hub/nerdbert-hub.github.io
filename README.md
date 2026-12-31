# Nerdblog

Nerdbert ist das unabhängige Blog und der Digital Garden von Nerdbert Designs. Garden, Journal und Reviews teilen sich die Beitragsübersicht und das Archiv. Die Website läuft mit Hugo und Hextra auf [nerdbert-hub.github.io](https://nerdbert-hub.github.io/). Der Pages-Workflow basiert auf dem [Hextra-Starter](https://github.com/imfing/hextra-starter-template).

## Lokal starten

Installiere Hugo Extended 0.156.0, Go 1.26.12 und Git. Füge die drei Werkzeuge deinem `PATH` hinzu und führe die Befehle im Repository-Stamm aus. Hextra v0.13.1 steht in `go.mod`. Beim ersten Lauf lädt Hugo das Modul und die benötigten Skripte. [Hugo Extended 0.156.0](https://github.com/gohugoio/hugo/releases/tag/v0.156.0) · [Go 1.26.12](https://go.dev/dl/#go1.26.12)

```sh
hugo version
go version
git --version
hugo mod graph
hugo server -D --renderToMemory
```

Öffne [localhost:1313](http://localhost:1313/). `-D` zeigt auch Entwürfe. `--renderToMemory` hält die gerenderten Entwurfsseiten aus `public/` heraus. Für einen Test der Navigation unter einem Pages-Unterpfad ergänze `--baseURL http://localhost:1313/Nerdblog/`.

## Vom Entwurf zur Veröffentlichung

Lege einen Beitrag als Page Bundle im ignorierten Ordner `private/drafts/` an. Führe die folgenden Befehle in PowerShell im Repository-Stamm aus. Ersetze `garden` bei Bedarf durch `journal` oder `reviews`.

```powershell
New-Item -ItemType Directory -Force private/drafts
hugo new content --contentDir private/drafts --kind garden blog/my-guide/index.en.md
hugo server -D --config "hugo.yaml,preview/drafts.yaml" --renderToMemory --bind 127.0.0.1 --port 1315 --baseURL http://localhost:1315/Nerdblog/
```

Öffne [die Entwurfsvorschau](http://localhost:1315/Nerdblog/). Bearbeite `private/drafts/blog/my-guide/index.en.md` in Obsidian oder VS Code. Lege Bilder neben die Datei und verwende relative Bildpfade. Eine optionale `index.de.md` im selben Bundle verbindet Hugo automatisch mit dem englischen Beitrag. Für sprachspezifische Bilder nutze bei Bedarf einen Suffix wie `diagram.de.png`. Englisch liegt am Hauptpfad, Deutsch unter `/de/`. Prüfe die Sprachwahl im Footer und die Links zwischen vorhandenen Übersetzungen im Beitrag. Die Suche folgt der gewählten Sprache. Beitragsübersicht, Archiv, gemeinsame Themenseiten und Blog-RSS-Feed zeigen Beiträge aus beiden Sprachen und bevorzugen die jeweils passende Fassung.

Prüfe Titel, Beschreibung, Tags, Links, Bilder und Suchergebnis in der Vorschau. Die Regeln für Bereiche und Frontmatter stehen in [AGENTS.md](AGENTS.md), die Schreibstimme in [WRITING.md](WRITING.md) und die Syntaxbeispiele in [MARKDOWN.md](MARKDOWN.md).

Nach der Freigabe übernimm ausschließlich die freigegebene Sprachfassung und ihre freigegebenen Medien nach `content/blog/my-guide/`. Setze `draft: false` in dieser Fassung. Weitere Entwürfe und Medien bleiben in `private/drafts/`, ebenso die neutralen Workflow-Beispiele dieser Arbeitskopie. Patreon-Originale bleiben in OneDrive oder lokal außerhalb von Hugo.

```sh
hugo --gc --minify
git add -- content/blog/my-guide/
git diff --cached --name-status
git diff --cached
```

Prüfe die vorbereiteten Änderungen vor dem Commit. Bei einem öffentlichen Repository bleiben auch Entwürfe aus `content/` in der Git-Historie einsehbar. Pushe den geprüften Commit erst nach der Veröffentlichungsfreigabe. Ein Push auf `main` startet den Pages-Workflow.

## Stiltestseite öffnen

```sh
hugo server -D --config "hugo.yaml,preview/hugo.yaml" --bind 127.0.0.1 --port 1314 --baseURL http://localhost:1314/Nerdblog/
```

Öffne die [lokale Startseite](http://localhost:1314/Nerdblog/) und die [Stiltestseite](http://localhost:1314/Nerdblog/blog/style-test/). Prüfe beide Seiten im hellen und dunklen Modus auf schmalen und breiten Ansichten. Öffne und schließe die Alerts und Details, wechsle Tabs und öffne die Galerie. Prüfe das Mermaid-Diagramm im Browser. Die Gestaltungsregeln stehen in [DESIGN.md](DESIGN.md).

Die Testseite liegt in `preview/`. Hugo liest sie erst mit der zusätzlichen Vorschau-Konfiguration ein. Sie ist als Entwurf markiert, fehlt in den Übersichten und schreibt ihre Vorschau nach `private/style-preview/`. GitHub Actions baut nur mit der regulären Konfiguration und veröffentlicht `public/`.

## Build und Veröffentlichung

```sh
hugo --gc --minify
git diff --check
```

Prüfe bei Änderungen an der Vorschau den Produktionsbuild in einem frischen Zielordner, etwa mit `hugo --gc --minify --destination private/pages-check`, solange der Ordner leer ist. Dort darf `blog/style-test/` nicht erscheinen. In einem bereits genutzten `public/` können Dateien aus älteren Vorschauen liegen bleiben. `public/` und `resources/` sind in Git ignoriert.

Ein Push auf `main` löst den Pages-Workflow aus. Unter **Settings → Pages → Build and deployment → Source** ist **GitHub Actions** eingestellt. Der Workflow übernimmt die Base-URL von GitHub Pages, baut die Website und veröffentlicht das Artefakt aus `public/`. Zum manuellen Start wähle unter **Actions → Deploy Hugo site to Pages → Run workflow** den Branch `main`. Die Konfiguration steht in [pages.yaml](.github/workflows/pages.yaml).

Prüfe vor einem Hextra-Upgrade die Hugo-Mindestversion und teste Vorschau und Produktionsbuild. Committe `go.mod` und `go.sum` bei einem Modulupdate gemeinsam. [Hextra-Releases](https://github.com/imfing/hextra/releases)
