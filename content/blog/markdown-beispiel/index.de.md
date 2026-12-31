---
title: "Markdown-Beispiel: Ein Einheitenumrechner"
url: /blog/markdown-beispiel/
area: garden
date: 2026-12-31
draft: true
description: "Ein Beispielentwurf mit Codeblock, Tabelle, Callout und Bildergalerie."
authors:
  - nerdbert
categories:
  - Beispiele
tags:
  - Markdown
  - Python
---

Ein kleiner Rechner macht aus einer Dauer in Minuten die entsprechende Anzahl Sekunden. Der Umrechnungsfaktor bleibt bei jedem Aufruf gleich.

## Code

```python {filename="dauer.py"}
def in_sekunden(minuten: int) -> int:
    return minuten * 60


print(in_sekunden(5))
```

{{< callout type="info" >}}
Der Rückgabewert steht in Sekunden. Aus fünf Minuten werden 300 Sekunden.
{{< /callout >}}

> [!TIP]- Schreibweise für Zeitangaben
> In Fließtext ist „fünf Minuten“ oft besser lesbar. In Tabellen sind `5 min` und `300 s` kompakter.

## Ergebnisse

| Minuten | Sekunden |
| ------: | -------: |
|       1 |       60 |
|       5 |      300 |
|      10 |      600 |

## Bilder

![Eine Minute besteht aus 60 Sekunden.](eine-minute.de.png)

{{< gallery layout="grid" cols=2 >}}
  {{< gallery-item src="eine-minute.de.png" caption="Eine Minute entspricht 60 Sekunden." >}}
  {{< gallery-item src="fuenf-minuten.de.png" caption="Fünf Minuten entsprechen 300 Sekunden." >}}
{{< /gallery >}}

[Zur Blogübersicht]({{< relref "/blog" >}})
