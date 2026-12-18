# CLAUDE.md — pdf-termine

## Ausführen

Niemals `pip install` oder `python` direkt auf dem Host. Alles via Container:

```bash
podman compose up --build
```
Werden die Limits geändert, müssen **README.md** und **`.github/workflows/generate-pdf.yml`** (Release-Body-Tabelle) synchron angepasst werden.
Umbenennung von Datein müssen in **README.md**, **`.github/workflows/generate-pdf.yml`** (Release-Body-Tabelle), den python scripten und im Template-Ordner in der Cloud synchron angepasst werden.

## Neue Templates

Anleitung mit Checkliste, Vorlagen, Design-Werten und Asset-URLs: **`pdf_to_template_plan.md`**. Vor dem Anlegen oder Umbauen eines Templates lesen. Ändern sich Design-Werte, Assets oder die Template-Liste, die Datei mitpflegen.

## CSS

- Kein CSS in den HTML-Templates: weder `<style>`-Blöcke noch `style="..."`-Attribute.
- Es gibt genau zwei CSS-Dateien, sie liegen neben den Templates in der Cloud. Jedes Template bindet beide ein: `paper.css` (Seitenformat, Rand, Grundschrift, Fußzeile) und `style.css` (alle Bausteine). Keine weiteren CSS-Dateien anlegen.
- Alle Dokumente sollen gleich aussehen: ein Seitenrand, eine Grundschrift. Einzige Ausnahme sind die Terminplakate (gemeinsame Klasse `.poster`, größere Schrift und Caveat). Keine eigenen Ränder, Schriftgrößen oder Abschnitte je Template, sondern vorhandene Klassen nutzen (`.grid`, `.list`, `.block`, `.check`, `.sig-row`, ...).
- Der Seitenrand (15mm) steht in `paper.css`. `.two-up`, `.copy` und `.poster-bottom` in `style.css` rechnen damit und müssen bei einer Änderung mit angepasst werden.
- Der Text in der Fußzeile kommt aus `<body data-title="...">`. Querformat über `<body class="landscape">`.
- Kein Jinja in CSS-Dateien (sie werden nicht gerendert).

## Nicht-offensichtliche Logik

- Templates und CSS liegen nicht im Repo, sondern in der Nextcloud (gleicher Share wie die Configs, Ordner `Public/Templates`). `fetch_templates()` in `src/fetch.py` lädt beim Start alle `.html`- und `.css`-Dateien in ein temporäres Verzeichnis. Der Share ist nur lesbar: Änderungen muss der Nutzer selbst in die Cloud hochladen, sie wirken dann ohne Commit beim nächsten Lauf.
- `src/fetch.py` liest Tags aus dem `description`-Feld der API und leitet daraus Ort und Beschreibungstext ab.
- Events werden gefiltert wenn: `status != "CONFIRMED"`, Titel enthält `"PLATZHALTER"`, oder Tag `#platzhalter` gesetzt ist.
- `chronicle.json` und `links.json` (Tätigkeitsnachweise) kommen direkt aus der Nextcloud (öffentlicher Share, `Public/Configs`), nicht von share.erfindergeist.org. Der Share-Token steht in `src/fetch.py` und im Website-Repo in `deploy-share.yml`; bei einem neuen Link beide anpassen.
- Assets (Bilder, QR-Codes, Fonts) und `config/tags.json` (Zuordnung Tag → Ort/Beschreibung) liegen auf https://share.erfindergeist.org/. Die Asset-URLs stehen in `pdf_to_template_plan.md`.
