# wow-sites: Claude Code Skill für Webseiten, die mit einem Film starten

Mit diesem Skill baut Claude Code komplette Webseiten. Die Bilder kommen von **Nano Banana 3**, der Film von **Happy Wan**, beide über Higgsfield. Die Seite öffnet mit einem Film, den der Besucher per Scrollen steuert, und jeder Abschnitt hat einen eigenen interaktiven Effekt. Am Ende stellt Claude die Seite selbst live auf `https://<name>.higgsfield.app`.

**Ausführliche Anleitung auf Deutsch:** https://wow-sites-anleitung.vercel.app

## Was du brauchst

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- Einen Higgsfield-Account mit Credits (Bilder und Videos kosten Credits)
- `ffmpeg` und Python auf deinem Rechner

## Installation

**1. Skill holen**

macOS / Linux:

```bash
git clone https://github.com/Arnie936/wow-sites-skill.git
mkdir -p ~/.claude/skills
cp -r wow-sites-skill/wow-sites ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/Arnie936/wow-sites-skill.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse wow-sites-skill\wow-sites "$env:USERPROFILE\.claude\skills\"
```

Soll der Skill nur in einem Projekt gelten, kopierst du den Ordner stattdessen nach `<projekt>/.claude/skills/wow-sites/`.

**2. Higgsfield verbinden**

```bash
claude mcp add --transport http --scope user higgsfield https://mcp.higgsfield.ai/mcp
```

Danach in Claude Code `/mcp` eingeben, Higgsfield auswählen und anmelden.

**3. Loslegen**

Starte Claude Code in einem leeren Ordner und schreib zum Beispiel:

```
Nutze wow-sites und bau mir eine Webseite für eine kleine Bäckerei in Wien,
die Sauerteigbrot und Zimtschnecken verkauft. Ziel: Vorbestellen.
```

Claude fragt zuerst, in welcher Sprache die Seite sein soll. Danach plant es die Seite, erzeugt Bilder und Film, baut alles, prüft es und stellt es online.

## Aufbau

```
wow-sites/
  SKILL.md              Regeln und Ablauf
  references/
    taste.md            Geschmack: Text, Farbe, Schrift, Bewegung
    effects.md          Katalog mit über 40 Effekten, nach Wirkung sortiert
    nb3.md              Bilder mit Nano Banana 3
    film.md             Film mit Happy Wan, Schnitt und Encoding
    deploy.md           Live stellen auf Higgsfield
```
