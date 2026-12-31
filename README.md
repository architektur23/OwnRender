<p align="center">
  <img src="assets/ownrender-icon.png" alt="OwnRender logo" width="96">
</p>

<h1 align="center">OwnRender</h1>

<p align="center">
  <b>AI rendering for Autodesk® Revit® 2025, 2026 and 2027</b><br>
  From Revit view to rendered sheet – in a few clicks.<br>
  <a href="https://ownrender.com/en/">Website</a> ·
  <a href="../../releases/latest">Download</a> ·
  <a href="https://ownrender.com/en/guide">Guide</a> ·
  <a href="https://ownrender.com/en/#pricing">Pricing</a> ·
  <a href="#deutsch">Deutsch</a>
</p>

<p align="center">
  <img src="assets/revit-view.jpg" alt="Revit view of a residential building before AI rendering" width="49%">
  <img src="assets/rendering-daylight.jpg" alt="AI rendering of the same Revit view with OwnRender, daylight" width="49%">
</p>

> This repository contains **no source code**. It presents OwnRender and provides the Windows installer under [Releases](../../releases/latest). OwnRender is proprietary software, see [LICENSE](LICENSE).

## English

Pick a view, render it, place it on your sheet – all inside Autodesk® Revit®, without exporting and re-importing images. With your own AI and no credit subscription with us.

For architects and architecture offices: architectural visualization straight from the BIM model. OwnRender turns cameras, 3D views, floor plans and sections into photorealistic renderings, sketches or colored presentation plans. You decide what changes: by Revit element selection, brush or region. You pay your AI provider directly.

### Features

- **Presets by category:** Exterior, Interior, Floor plan, Elevation/Section. Presets with reference images let you share palette, materials and graphic style in the office.
- **Variants:** up to 4 variations in parallel, compare side by side, keep the best one.
- **Place on sheet:** straight from the add-in onto a new or existing Revit sheet.
- **Place as underlay in view:** to scale under a Revit plan, elevation or section, for tracing with Revit elements.
- **Floor plans (new in 1.1):** floor-plan designs from your exterior walls – rooms, doors, windows and furniture, in several variants. Existing floor plans can be furnished in three styles: plan style, rendered or sketch. The AI delivers designs as images, not Revit elements; you check dimensions, codes and structure yourself.
- **Precise control from Revit:** pixel-accurate mask from Revit element selection (with occlusion), line image for better geometry, Revit materials added to the prompt.
- **Edit like in an image editor:** layers, brush and eraser, high-resolution regions, before/after slider, prompt chips like dusk, winter, people.
- **Save Revit views as images, free of charge:** PNG or JPG up to 4096 px wide, no license, AI or API key needed.
- **Output:** layered Photoshop file (PSD), upscaling to 2×, 4K or 8K.
- **Costs under control:** cost estimate before every rendering, counter per project, no automatic retries.

<p align="center">
  <img src="assets/floor-plan-variants.jpg" alt="Four floor-plan variants from the same exterior walls, compared side by side in OwnRender" width="80%">
</p>

<p align="center">
  <img src="assets/style-daylight.jpg" alt="Daylight preset" width="24%">
  <img src="assets/style-blue-hour.jpg" alt="Blue hour preset" width="24%">
  <img src="assets/style-winter.jpg" alt="Winter preset" width="24%">
  <img src="assets/style-watercolor.jpg" alt="Watercolor sketch preset" width="24%">
</p>

### Your AI, your costs

Use your own access to Google Gemini (Nano Banana), OpenAI (GPT Image) or OpenRouter – or render locally and free of AI costs with ComfyUI on your own NVIDIA graphics card. No credit packages from us, no markup: you pay the provider's own prices.

### Privacy

Your Revit file stays on your computer, and so do geometry and BIM data. Only the image of the view (with mask, line image and reference images if used) and your prompt go to your AI provider. Your images and prompts never pass through our servers. With ComfyUI everything stays on your computer. Details: [Privacy policy](https://ownrender.com/en/privacy).

### System requirements

- Windows 10 or 11
- Autodesk® Revit® 2025, 2026 or 2027
- An API key from Google Gemini, OpenAI or OpenRouter, **or** ComfyUI locally (recommended: NVIDIA RTX with 16 GB VRAM and 64 GB RAM; minimum 12 GB / 32 GB)
- Internet connection for license checks and cloud AI providers

### Installation

1. Close Revit.
2. Download `OwnRender-Setup-<version>.exe` from [Releases](../../releases/latest) (or from [ownrender.com](https://ownrender.com/en/)) and run it. No admin rights required.
3. Accept the license agreement, choose your Revit versions (2025, 2026 and/or 2027) and install.
4. Start Revit. The **OwnRender** tab appears in the ribbon.

The trial runs for 14 days with all features from the first start – no account, no payment details. Set up your AI provider as described in the [guide](https://ownrender.com/en/guide).

After the trial, these functions require a license: generating AI images (including AI upscaling), "Place on Revit sheet" and "Place as underlay in view". All other functions can be used free of charge without a license, for example capturing views, editing layers, presets, saving images and exporting to the web app. The [license agreement](https://ownrender.com/en/terms) applies.

**For IT:** silent install with `OwnRender-Setup.exe /silent /accepteula` (installs for all included Revit versions; pick specific ones with e.g. `/years:2025,2026`), uninstall with `/uninstall /silent`.

Each release lists the SHA-256 checksum of the installer.

### License and support

- License and prices: [ownrender.com/en/#pricing](https://ownrender.com/en/#pricing) (online purchase is not available yet)
- Would you like to test longer than 14 days? Write to [support@ownrender.com](mailto:support@ownrender.com) and we will send you a free extended trial license for another 30 days.
- License agreement (EULA): [ownrender.com/en/terms](https://ownrender.com/en/terms)
- Support: [support@ownrender.com](mailto:support@ownrender.com) – please include your OwnRender and Revit versions.

---

<a id="deutsch"></a>

## Deutsch

**KI-Rendering für Autodesk® Revit® 2025, 2026 und 2027.** Von der Revit-Ansicht zum gerenderten Plan – mit wenigen Klicks.

Ansicht wählen, rendern, auf den Plan setzen – alles in Autodesk® Revit®, ohne Bilder zu exportieren und wieder zu importieren. Mit Ihrer eigenen KI und ohne Credit-Abo bei uns.

Für Architekten und Planungsbüros: Architekturvisualisierung direkt aus dem BIM-Modell. OwnRender macht aus Kameras, 3D-Ansichten, Grundrissen und Schnitten fotorealistische Renderings, Skizzen oder farbige Präsentationspläne. Sie bestimmen, was sich ändert: per Revit-Elementauswahl, Pinsel oder Ausschnitt. Die KI zahlen Sie direkt bei Ihrem Anbieter.

> Dieses Repository enthält **keinen Quellcode**. Es stellt OwnRender vor und bietet den Windows-Installer unter [Releases](../../releases/latest) zum Download an. OwnRender ist proprietäre Software, siehe [LICENSE](LICENSE).

### Funktionen

- **Presets nach Kategorien:** Außen, Innen, Grundriss, Ansicht/Schnitt. Mit Presets samt Bildvorlagen teilen Sie Farbpalette, Materialien und Grafikstil im Büro.
- **Varianten:** bis zu 4 Varianten parallel, nebeneinander vergleichen, die beste behalten.
- **Auf den Plan setzen:** direkt aus dem Add-in auf einen vorhandenen oder neuen Revit-Plan.
- **Als Unterlage in die Ansicht legen:** maßstäblich unter Grundriss, Ansicht oder Schnitt, zum Nachzeichnen mit Revit-Bauteilen.
- **Grundrisse (neu in 1.1):** Grundriss-Entwürfe aus den Außenwänden – Räume, Türen, Fenster und Möbel, in mehreren Varianten. Vorhandene Grundrisse möbliert OwnRender in drei Stilen: Planstil, gerendert oder Skizze. Die KI liefert Entwürfe als Bild, keine Revit-Bauteile; Maße, Normen und Tragwerk prüfen Sie selbst.
- **Präzise Steuerung aus Revit:** pixelgenaue Maske aus der Elementauswahl (mit Verdeckung), Kantenbild für bessere Geometrietreue, Revit-Materialien im Prompt.
- **Bearbeiten wie in der Bildbearbeitung:** Ebenen, Pinsel und Radierer, hochaufgelöste Ausschnitte, Vorher/Nachher mit Trennlinie, Prompt-Bausteine wie Abendstimmung, Winter, Personen.
- **Revit-Ansichten kostenlos als Bild speichern:** PNG oder JPG bis 4096 px Breite, ohne Lizenz, KI oder API-Key.
- **Ausgabe:** Photoshop-Datei mit Ebenen (PSD), Hochskalieren auf 2×, 4K oder 8K.
- **Kosten im Griff:** Kostenschätzung vor jedem Rendering, Zähler pro Projekt, keine automatischen Wiederholungen.

<p align="center">
  <img src="assets/floor-plan-underlay.jpg" alt="Grundriss-Entwurf maßstäblich als Unterlage in der Revit-Ansicht" width="80%">
</p>

### Ihre KI, Ihre Kosten

Sie nutzen Ihren eigenen Zugang zu Google Gemini (Nano Banana), OpenAI (GPT Image) oder OpenRouter – oder rechnen lokal und ohne KI-Kosten mit ComfyUI auf Ihrer eigenen NVIDIA-Grafikkarte. Keine Credit-Pakete bei uns, kein Aufschlag: Sie zahlen direkt die Preise des Anbieters.

### Datenschutz

Ihre Revit-Datei bleibt auf Ihrem Rechner, ebenso Geometrie und Bauteildaten. An Ihren KI-Anbieter geht nur das Bild der Ansicht (ggf. mit Maske, Kantenbild und Bildvorlagen) und Ihr Prompt. Ihre Bilder und Prompts laufen nie über unsere Server. Mit ComfyUI bleibt alles auf Ihrem Rechner. Details: [Datenschutzerklärung](https://ownrender.com/datenschutz).

### Systemvoraussetzungen

- Windows 10 oder 11
- Autodesk® Revit® 2025, 2026 oder 2027
- Ein API-Key von Google Gemini, OpenAI oder OpenRouter, **oder** ComfyUI lokal (empfohlen: NVIDIA RTX mit 16 GB Grafikspeicher und 64 GB RAM; mindestens 12 GB / 32 GB)
- Internetverbindung für die Lizenzprüfung und Cloud-KI-Anbieter

### Installation

1. Revit schließen.
2. `OwnRender-Setup-<Version>.exe` unter [Releases](../../releases/latest) (oder auf [ownrender.com](https://ownrender.com/)) herunterladen und starten. Admin-Rechte sind nicht nötig.
3. Lizenzvertrag bestätigen, die Revit-Versionen auswählen (2025, 2026 und/oder 2027) und installieren.
4. Revit starten. Im Menüband erscheint der Tab **OwnRender**.

Die Testversion läuft ab dem ersten Start 14 Tage mit allen Funktionen – kein Konto, keine Zahlungsdaten. Ihren KI-Anbieter richten Sie ein, wie in der [Anleitung](https://ownrender.com/anleitung) beschrieben.

Nach der Testphase brauchen diese Funktionen eine Lizenz: KI-Bilder erzeugen (einschließlich Hochskalieren mit KI), „Auf Revit-Plan setzen“ und „Als Unterlage in Ansicht legen“. Alle anderen Funktionen sind ohne Lizenz kostenlos nutzbar, zum Beispiel Ansichten aufnehmen, Ebenen bearbeiten, Presets, Bilder speichern und der Export zur Web-App. Es gilt der [Lizenzvertrag](https://ownrender.com/eula).

**Für die IT:** Stille Installation mit `OwnRender-Setup.exe /silent /accepteula` (installiert für alle enthaltenen Revit-Versionen; einzelne Versionen mit z. B. `/years:2025,2026`), Deinstallation mit `/uninstall /silent`.

Zu jedem Release ist die SHA-256-Prüfsumme des Installers angegeben.

### Lizenz und Support

- Lizenz und Preise: [ownrender.com/#preise](https://ownrender.com/#preise) (der Online-Kauf ist noch nicht verfügbar)
- Möchten Sie länger als 14 Tage testen? Schreiben Sie uns an [support@ownrender.com](mailto:support@ownrender.com), dann schicken wir Ihnen kostenlos eine verlängerte Testlizenz für weitere 30 Tage.
- Lizenzvertrag (EULA): [ownrender.com/eula](https://ownrender.com/eula)
- Support: [support@ownrender.com](mailto:support@ownrender.com) – bitte nennen Sie Ihre OwnRender- und Revit-Version.

---

<sub>Autodesk and Revit are registered trademarks of Autodesk, Inc. OwnRender is an independent product and is not affiliated with, endorsed or sponsored by Autodesk, Inc. All other trademarks mentioned (including Google, Gemini, OpenAI, OpenRouter, ComfyUI, Photoshop) belong to their respective owners.<br>
Autodesk und Revit sind eingetragene Marken der Autodesk, Inc. OwnRender ist ein unabhängiges Produkt, steht in keiner Verbindung zu Autodesk, Inc. und wird von Autodesk, Inc. weder unterstützt noch gesponsert. Alle weiteren genannten Marken (u. a. Google, Gemini, OpenAI, OpenRouter, ComfyUI, Photoshop) gehören ihren jeweiligen Inhabern.</sub>

<sub>© 2026 Architektur23 · [Legal notice / Impressum](https://ownrender.com/en/imprint)</sub>
