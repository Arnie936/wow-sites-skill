# wow-sites: Claude Code Skill für Webseiten, die mit einem Film starten

Mit diesem Skill baut Claude Code komplette Webseiten. Die Bilder kommen von **Nano Banana 3**, der Film von **Happy Wan**, beide über Higgsfield. Die Seite öffnet mit einem Film, den der Besucher per Scrollen steuert, und jeder Abschnitt hat einen eigenen interaktiven Effekt. Am Ende stellt Claude die Seite selbst live auf `https://<name>.higgsfield.app`.

**Ausführliche Anleitung auf Deutsch:** https://wow-sites-anleitung.vercel.app

## Was du brauchst

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- Einen Higgsfield-Account mit Abo, denn Bilder und Videos kosten Credits. Noch keinen? Hier anlegen: **https://higgsfield.ai/ab/bsiify**
- Python auf deinem Rechner, für Seiten mit Film auch `ffmpeg`

## Installation

Beide Schritte erledigt Claude Code für dich.

**1. Skill installieren**

Öffne Claude Code in dem Ordner, in dem deine Webseite entstehen soll, und schick:

```
Installier den Skill in diesem Projektordner: https://github.com/Arnie936/wow-sites-skill

Falls git nicht installiert ist, installier auch das.
```

Von Hand: Repo klonen und den Ordner `wow-sites` nach `<projekt>/.claude/skills/wow-sites/` kopieren (oder nach `~/.claude/skills/`, dann gilt er in jedem Projekt).

**2. Higgsfield verbinden**

Noch kein Account? Erst hier anlegen: **https://higgsfield.ai/ab/bsiify**. Dann schick:

```
Richte Higgsfield für mich ein, damit ich von hier aus Bilder und Videos erstellen kann.
1. Installier die CLI: Führ `npm i -g @higgsfield/cli` aus.
2. Anmelden: Führ `higgsfield auth login` aus. Die Anmeldung im Browser, der sich dabei öffnet, mache ich selbst.
3. Installier die Begleit-Skills: Führ `npx skills add higgsfield-ai/skills` aus.
Sag mir Bescheid, wenn alles bereit ist.
```

Der Skill prüft bei jedem Start, ob Higgsfield läuft, und hilft beim Einrichten, falls etwas fehlt. Ein bereits verbundener Higgsfield-Connector (MCP) funktioniert genauso.

**3. Loslegen**

Schreib im selben Ordner zum Beispiel:

```
Nutze wow-sites und bau mir eine Webseite für eine kleine Bäckerei in Wien,
die Sauerteigbrot und Zimtschnecken verkauft. Ziel: Vorbestellen.
```

Claude fragt zuerst, in welcher Sprache die Seite sein soll, und einmal gesammelt nach allem, was im Prompt fehlt: Film mit Happy Wan oder nur Bilder (rund 350–450 gegenüber 30–50 Credits pro Seite), Angebot, Zielaktion, echte Fakten wie Preise und Öffnungszeiten, eigene Bilder und Wunsch-Look. Danach plant es die Seite, erzeugt Bilder und Film, baut alles, prüft es und stellt es online.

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
    layers.md           Nur Bilder: Hero aus Bild-Ebenen (Image Decompose) statt Film
    deploy.md           Live stellen auf Higgsfield
```

## Hinweis zum Affiliate-Link

Der Anmelde-Link für Higgsfield (`https://higgsfield.ai/ab/bsiify`) ist ein Referral-Link von mir. Meldest du dich darüber an, bekomme ich eine kleine Provision, für dich entstehen keine Mehrkosten. Du kannst dich genauso direkt bei Higgsfield anmelden, der Skill funktioniert identisch. Danke =)
