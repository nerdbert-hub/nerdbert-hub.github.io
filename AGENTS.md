# Nerdblog

- Beiträge liegen unter `content/blog/` und verwenden Markdown mit YAML-Front-Matter.
- Für Bilder und Galerien ein Page Bundle mit `index.md` und lokalen Bilddateien verwenden. Interne Links müssen unter einem Pages-Unterpfad funktionieren.
- Hugo Extended 0.156.0, Go 1.26.12 und Hextra v0.13.1 gemeinsam testen. Theme und Funktionen zuerst über Hugo-Konfiguration, Hextra-Layouts und Shortcodes umsetzen.
- Vertrauliche Texte und Zugangsdaten lokal außerhalb von `content/` halten. `public/` und generierte Ressourcen bleiben lokal.
- Änderungen mit `hugo server -D` prüfen und einen Produktionsbuild mit `hugo --gc --minify` ausführen. `main` veröffentlicht auf GitHub Pages.
