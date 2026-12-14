# wow-sites: Claude Code Skill für Webseiten, die mit einem Film starten

Mit diesem Skill baut Claude Code komplette Webseiten. Die Bilder kommen von **Nano Banana 3**, der Film von **Happy Wan**, beide über Higgsfield. Die Seite öffnet mit einem Film, den der Besucher per Scrollen steuert, und jeder Abschnitt hat einen eigenen interaktiven Effekt. Am Ende stellt Claude die Seite selbst live auf `https://<name>.higgsfield.app`.

**Ausführliche Anleitung auf Deutsch:** https://wow-sites-anleitung.vercel.app

## Was du brauchst

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- Einen Higgsfield-Account mit Abo, denn Bilder und Videos kosten Credits. Noch keinen? Hier anlegen: **https://higgsfield.ai/s/CCIEEH**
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

Das kann der Skill beim ersten Start auch selbst: Er prüft die Verbindung, schickt dich bei Bedarf zur Anmeldung und trägt den Server ein. Von Hand geht es so:

```bash
claude mcp add --transport http --scope user higgsfield https://mcp.higgsfield.ai/mcp
```

Danach Claude Code neu starten, `/mcp` eingeben, Higgsfield auswählen, **Authenticate** wählen und im Browser anmelden.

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
    setup.md            Higgsfield verbinden, läuft bei jedem Start zuerst
    taste.md            Geschmack: Text, Farbe, Schrift, Bewegung
    effects.md          Katalog mit über 40 Effekten, nach Wirkung sortiert
    nb3.md              Bilder mit Nano Banana 3
    film.md             Film mit Happy Wan, Schnitt und Encoding
    deploy.md           Live stellen auf Higgsfield
```

## Hinweis zum Affiliate-Link

Der Anmelde-Link für Higgsfield (`https://higgsfield.ai/s/CCIEEH`) ist ein Referral-Link von mir. Meldest du dich darüber an, bekomme ich eine kleine Provision, für dich entstehen keine Mehrkosten. Du kannst dich genauso direkt bei Higgsfield anmelden, der Skill funktioniert identisch. Danke =)
