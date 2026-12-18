# pdf-termine

> **⚠️ Archived:** This project has been migrated to the website repository and is no longer maintained here.
> Development continues at [ErfindergeistJuelichOfficial/website → `downloads/`](https://github.com/ErfindergeistJuelichOfficial/website/tree/main/downloads).

Generates event schedule PDFs for **Erfindergeist Jülich e.V.**
Events are fetched live from [erfindergeist.org](https://erfindergeist.org).

## Prerequisites

- [Podman](https://podman.io) with `podman-compose` **or** [Docker](https://www.docker.com) with `docker compose`

## Generate PDFs

build once

```bash
podman compose build --no-cache
```

generate pdf:

```bash
podman compose up --build --force-recreate
```

The finished PDFs will be placed in the `output/` folder:

| File | Format | Content |
| --- | --- | --- |
| `Verein/terminuebersicht_hoch.pdf` | A4 Portrait | next 7 events |
| `Verein/terminuebersicht_quer.pdf` | A4 Landscape | next 5 events |
| `Angebote/Repaircafe/termine_repaircafe_hoch.pdf` | A4 Portrait | Repair Café — all events |
| `Angebote/Repaircafe/termine_repaircafe_quer.pdf` | A4 Landscape | Repair Café — all events |
| `Angebote/Repaircafe/repaircafe_haftungsbegrenzung.pdf` | A4 Landscape | Repair Café liability waiver (2× A5) |
| `Angebote/Repaircafe/repaircafe_laufzettel.pdf` | A4 Landscape | Repair Café repair tracking form (2× A5) |
| `Verein/Compliance/datenschutz.pdf` | A4 Portrait | Repair Café privacy notice |
| `Verein/Compliance/videoueberwachung.pdf` | A4 Portrait | Hinweisschild Videoüberwachung (Art. 13 DSGVO) |
| `Verein/vereinssatzung.pdf` | A4 Portrait | Vereinssatzung Erfindergeist Jülich e.V. |
| `Angebote/Werkstatt/einweisung_werkstatt.pdf` | A4 Portrait | Einweisungsbestätigung &amp; Haftungsausschluss Offene Werkstatt |
| `Angebote/Werkstatt/verhaltensregeln.pdf` | A4 Portrait | Verhaltensregeln Offene Werkstatt |
| `Verein/Vorlagen/kassenpruefbericht.pdf` | A4 Portrait | Kassenprüfbericht (Formular) |
| `Verein/Vorlagen/unterschriften_mitgliederversammlung.pdf` | A4 Portrait | Unterschriftenliste Mitgliederversammlung |
| `Verein/Taetigkeitsnachweise/taetigkeitsnachweis_{year}.pdf` | A4 Portrait | Tätigkeitsnachweis je Geschäftsjahr (aus Vereinschronik) |

## Configuration

The API URL is set as `TERMINE_JSON_URL` in a `.env` file, which is required before the first run.
`.env.example` points to the live data from erfindergeist.org:

```bash
cp .env.example .env
```

The Tätigkeitsnachweise are built from `chronicle.json` and `links.json`, which are loaded directly from the
public Nextcloud share on cloud.erfindergeist.org (`Public/Configs`, URL in `src/fetch.py`).

The HTML templates and their two stylesheets (`paper.css`, `style.css`) are loaded from the same share
(`Public/Templates`) on every run. Changes there take effect on the next run, without a commit.
How to add a new template is described in [pdf_to_template_plan.md](pdf_to_template_plan.md) (German).

## Automated Generation

A GitHub Actions workflow runs **every Monday at 03:17 UTC** and publishes a new
[Release](../../releases) with all PDFs.
The workflow can also be triggered manually via **Actions → PDF generieren → Run workflow**.

## VS Code Extensions

This project recommends two extensions (`.vscode/extensions.json`):

- **[PDF Preview](https://marketplace.visualstudio.com/items?itemName=tomoki1207.pdf)** (`tomoki1207.pdf`) — preview generated PDFs directly in the editor without leaving VS Code.
- **[Jinja](https://marketplace.visualstudio.com/items?itemName=samuelcolvin.jinjahtml)** (`samuelcolvin.jinjahtml`) — syntax highlighting for the Jinja2 HTML templates (in a folder named `templates`), suppresses false HTML error markers caused by `{{ }}` and `{% %}` expressions.

---

[erfindergeist.org](https://erfindergeist.org) · [kontakt@erfindergeist.org](mailto:kontakt@erfindergeist.org)
