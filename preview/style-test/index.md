---
title: "Local Markdown style test"
date: 2026-12-30
description: "Neutral examples using a conversion from minutes to seconds."
draft: true
build:
  list: never
---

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

[Blog overview](../) · [Archive]({{< relref "/archives" >}})

![One minute equals 60 seconds](eine-minute.png)

## Alerts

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

> [!TIP]- Optional details
> Five minutes contain 300 seconds.

> [!NOTE]+ Quick check
> One minute contains 60 seconds.

{{< callout type="info" >}}
The output is measured in seconds.
{{< /callout >}}

## Hextra shortcodes

{{< cards >}}
  {{< card link="../" title="Blog overview" icon="book-open" >}}
{{< /cards >}}

{{< badge content="Example" color="blue" >}}

{{% steps %}}

### Read the input

Use the value in minutes.

### Convert the value

Multiply the input by 60.

{{% /steps %}}

{{< tabs >}}
  {{< tab name="Minutes" >}}**Input:** 5 min{{< /tab >}}
  {{< tab name="Seconds" >}}**Output:** 300 s{{< /tab >}}
{{< /tabs >}}

{{< details title="Conversion factor" closed="true" >}}
Each minute contains 60 seconds.
{{< /details >}}

{{< icon "clock" >}} Duration

{{< filetree/container >}}
  {{< filetree/folder name="conversion" >}}
    {{< filetree/file name="duration.py" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

{{< gallery type="grid" cols="2" >}}
  {{< gallery-item src="eine-minute.png" alt="One minute equals 60 seconds" caption="One minute" >}}
  {{< gallery-item src="fuenf-minuten.png" alt="Five minutes equal 300 seconds" caption="Five minutes" >}}
{{< /gallery >}}

## Mermaid

~~~mermaid
flowchart LR
    A[Minutes] --> B[Multiply by 60]
    B --> C[Seconds]
~~~
