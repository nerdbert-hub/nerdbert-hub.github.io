# Nerdblog

Persönlicher Blog mit Hugo und Hextra. Der Quellcode und der Pages-Workflow basieren auf dem [offiziellen Hextra-Starter](https://github.com/imfing/hextra-starter-template). Die Website liegt unter [nerdbert-hub.github.io](https://nerdbert-hub.github.io/).

## Lokal starten

Installiere [Hugo Extended 0.156.0](https://github.com/gohugoio/hugo/releases/tag/v0.156.0), [Go 1.26.12](https://go.dev/dl/#go1.26.12) und Git. `hugo` und `go` müssen im `PATH` liegen. Beim ersten Start lädt Hugo Hextra v0.13.1 über Hugo Modules.

```sh
hugo version
go version
hugo server -D
```

Die Vorschau öffnet sich unter [localhost:1313](http://localhost:1313/). Mit `-D` wird auch der neutrale [Markdown-Beispielentwurf](content/blog/markdown-beispiel/index.md) sichtbar.

## Beiträge schreiben

Für einen Artikel mit Bildern erstelle ein Page Bundle.

```sh
hugo new content --kind blog blog/mein-artikel/index.md
```

Bearbeite `content/blog/mein-artikel/index.md`. Lege Bilder neben die Datei und verwende im Markdown relative Pfade wie `![Beschreibung](bild.png)`. Den Galerie-Shortcode, einen aufklappbaren Hinweis und einen Codeblock findest du im Beispielentwurf. Für einen Beitrag ohne eigene Bilder funktioniert auch `hugo new content blog/mein-artikel.md`.

Trage Titel, Datum, Kurzbeschreibung, Autor, Kategorien und Tags im YAML-Front-Matter ein. Die Kurzbeschreibung erscheint in den Übersichten und oberhalb des Artikels. Entferne `draft: true` oder setze es auf `false`, sobald der Artikel veröffentlichungsbereit ist.

Ein Entwurf wird aus dem Produktionsbuild ausgeschlossen. Dateien in einem öffentlichen GitHub-Repository sind direkt einsehbar. Vertrauliche Texte und Bilder gehören lokal in den ignorierten Ordner `private/`, außerhalb von `content/` und `static/`.

## Veröffentlichen

```sh
hugo --gc --minify
git add content/blog/mein-artikel/
git commit -m "Neuen Blogartikel veröffentlichen"
git push origin main
```

Unter **Settings → Pages → Build and deployment → Source** ist **GitHub Actions** die Veröffentlichungsquelle. Ein Push auf `main` baut die Website und veröffentlicht das Pages-Artefakt. Unter **Actions → Deploy Hugo site to Pages → Run workflow** kann der Workflow auf `main` auch manuell gestartet werden. `public/` ist lokaler Build-Ausgabeordner.

Der Workflow übernimmt die BaseURL aus GitHub Pages. Das deckt sowohl Benutzerwebsites im Domain-Stamm als auch Projektwebsites unter einem Repository-Pfad ab. Für einen lokalen Pfadtest verwende beispielsweise `hugo server -D --baseURL http://localhost:1313/Nerdblog/`.

## Design und Updates

In [hugo.yaml](hugo.yaml) stehen Seitentitel, Navigation, BaseURL und Hextra-Einstellungen. Für ein Logo setze unter `params.navbar` die Option `displayLogo: true` und hinterlege die Pfade unter `logo.path` und bei Bedarf `logo.dark`. Gemeinsame statische Bilder können in `static/images/` liegen. Die Akzentfarbe steht in [assets/css/custom.css](assets/css/custom.css). Hextra liefert die Systemtypografie, die responsive Navigation und den auf dem Systemfarbschema basierenden Designmodus.

Lies vor einem Upgrade die [Hextra-Release-Hinweise](https://github.com/imfing/hextra/releases) und prüfe die Hugo-Mindestversion. Ersetze in diesem Beispiel den Versionswert durch die gewünschte konkrete Version.

```sh
hugo mod get github.com/imfing/hextra@v0.13.1
hugo mod tidy
hugo mod graph
hugo --gc --minify
```

Prüfe auch Suche, Navigation und Galerie in der Vorschau. Committe `go.mod` und `go.sum` gemeinsam. Falls du Hugo oder Go aktualisierst, gleiche die Angaben in `pages.yaml`, `go.mod`, dieser README und `AGENTS.md` ab.
