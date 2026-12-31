# Markdown in Nerdblog

Die Beispiele laufen in der [lokalen Stiltestseite](preview/style-test/index.md). Den Startbefehl findest du in der [README](README.md).

## Überschriften, Tabellen, Listen und Code

Der Titel steht im YAML-Frontmatter. Gliedere den Text mit `##` und `###` und lass vor Blöcken eine Leerzeile. Halte Tabellen schmal. Richte Zahlenspalten mit `---:` rechts aus. Rücke Unterlisten unter den zugehörigen Listenpunkt ein. Verwende Aufgabenlisten für Checklisten.

~~~~md
## Converting minutes

### Results

| Minutes | Seconds |
| ------: | ------: |
|       1 |      60 |
|       5 |     300 |

- Input is in minutes.
- Output is in seconds.
  - The conversion factor is 60.

1. Read the input.
2. Multiply by 60.

- [x] Check one minute.
- [ ] Check ten minutes.

~~~python {filename="duration.py"}
def to_seconds(minutes):
    return minutes * 60
~~~
~~~~

Kennzeichne im Codeblock die Sprache für Syntaxhervorhebung. Hextras optionales `filename` zeigt den Dateinamen über dem Block an. Bilder und interne Links stehen mit Beispielen in [AGENTS.md](AGENTS.md#beiträge-und-sprache).

## Alerts

Die fünf Standardtypen funktionieren in Hextra, GitHub und Obsidian. Wähle den Typ nach Bedeutung. Nutze `NOTE` für Kontext, `TIP` für einen praktischen Hinweis, `IMPORTANT` für eine Voraussetzung, `WARNING` für eine mögliche Fehlhandlung und `CAUTION` für das Risiko einer schädlichen Folge. [Hextra Markdown](https://imfing.github.io/hextra/docs/guide/markdown/#alerts) · [GitHub Alerts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts) · [Obsidian Callouts](https://help.obsidian.md/callouts)

~~~md
> [!NOTE]
> Input values represent minutes.

> [!TIP]
> Label the units in table headers.

> [!IMPORTANT]
> Use a factor of 60.

> [!WARNING]
> Convert each value only once.

> [!CAUTION]
> Check the units before combining results.
~~~

Hextra und Obsidian öffnen Alerts mit `+` und schließen Alerts mit `-` beim Laden der Seite. Der Text nach dem Vorzeichen ist der optionale Titel. GitHub dokumentiert die fünf einfachen Alerts ohne Einklappfunktion. [Hextra 0.13](https://imfing.github.io/hextra/blog/v0.13/#foldable-alerts)

~~~md
> [!TIP]- Optional details
> Five minutes contain 300 seconds.

> [!NOTE]+ Quick check
> One minute contains 60 seconds.
~~~

Verwende für einfache Hinweise die portable Markdown-Syntax. Wenn du eine Hextra-spezifische Variante brauchst, verwende den [Callout-Shortcode](https://imfing.github.io/hextra/docs/guide/shortcodes/callout/).

~~~md
{{< callout type="info" >}}
The output is measured in seconds.
{{< /callout >}}
~~~

## Hextra-Shortcodes

Eine Card verlinkt auf ein Ziel. Ein Badge kennzeichnet einen Status oder eine kurze Eigenschaft. Ein Icon neben Text ergänzt die Beschriftung. Die folgenden Beispiele nutzen die mitgelieferten Icons.

~~~md
{{< cards >}}
  {{< card link="../" title="Blog overview" icon="book-open" >}}
{{< /cards >}}

{{< badge content="Example" color="blue" >}}

{{< icon "clock" >}} Duration
~~~

Tabs zeigen gleichwertige Ansichten. Details blenden Zusatzinformationen ein. FileTree stellt Pfade dar.

~~~md
{{< tabs >}}
  {{< tab name="Minutes" >}}**Input:** 5 min{{< /tab >}}
  {{< tab name="Seconds" >}}**Output:** 300 s{{< /tab >}}
{{< /tabs >}}

{{< details title="Conversion factor" closed="true" >}}
Each minute contains 60 seconds.
{{< /details >}}

{{< filetree/container >}}
  {{< filetree/folder name="conversion" >}}
    {{< filetree/file name="duration.py" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}
~~~

Steps verwendet Markdown-Überschriften der Ebene `###`. Bei Hextra v0.13.1 benötigt der HTML-Wrapper `markup.goldmark.renderer.unsafe: true`. Die Einstellung ist auf die lokale Stilvorschau beschränkt. Verwende in veröffentlichten Beiträgen nummerierte Markdown-Listen für Abläufe. [Hextra Steps](https://imfing.github.io/hextra/docs/guide/shortcodes/steps/)

~~~md
{{% steps %}}

### Read the input

Use the value in minutes.

### Convert the value

Multiply the input by 60.

{{% /steps %}}
~~~

Lege Galeriebilder neben `index.md`. Setze das Raster mit `type="grid"` und die Spaltenzahl mit `cols`. Gib jedes Bild mit einem Alt-Text und bei Bedarf einer sichtbaren Bildunterschrift an. Hextra bindet PhotoSwipe für die Bildansicht ein. [Hextra Gallery](https://imfing.github.io/hextra/docs/guide/shortcodes/gallery/)

~~~md
{{< gallery type="grid" cols="2" >}}
  {{< gallery-item src="eine-minute.png" alt="One minute equals 60 seconds" caption="One minute" >}}
  {{< gallery-item src="fuenf-minuten.png" alt="Five minutes equal 300 seconds" caption="Five minutes" >}}
{{< /gallery >}}
~~~

## Mermaid

Hextra lädt Mermaid für Codeblöcke mit der Sprache `mermaid`. Prüfe das Diagramm im Browser. Hugo bezieht Mermaid und PhotoSwipe standardmäßig beim Build von jsDelivr. Ein leerer Cache benötigt Zugriff auf das CDN. [Hextra Diagrams](https://imfing.github.io/hextra/docs/guide/diagrams/)

~~~~md
~~~mermaid
flowchart LR
    A[Minutes] --> B[Multiply by 60]
    B --> C[Seconds]
~~~
~~~~
