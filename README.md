# AI Writing Rules

Een skill voor Claude Code die AI-achtige schrijfpatronen herkent en vermijdt.

Geef dit aan je AI en het schrijft menselijker: geen contrastieve formules, geen onweerlegbare algemeenheden, geen performatieve authenticiteit.

---

## Wat het doet

De meeste AI-tekst klinkt glad en voorspelbaar. Dezelfde constructies komen steeds terug:

- "Succes draait niet om perfectie; het draait om voortgang."
- "Maar hier is de realiteit:"
- "Wat is jouw volgende stap?"
- "krachtig", "transformatief", "baanbrekend"

Deze skill bevat een lijst verboden constructies en legt uit wat menselijk schrijven wél doet. Geef hem aan je AI en die patronen verdwijnen uit je output.

---

## Installatie (Claude Code)

1. Kopieer de `content/` map naar `.claude/skills/` in je project:

```
your-project/
└── .claude/
    └── skills/
        └── content/
            └── SKILL.md
```

2. De skill triggert automatisch bij schrijftaken: LinkedIn posts, blogs, scripts, e-mails, advertentieteksten.

---

## Gebruik zonder Claude Code

Kopieer de inhoud van `content/SKILL.md` (het gedeelte ná de frontmatter) en plak het als systeem-prompt of instructie aan je AI naar keuze.

---

## Patronen die worden vermeden

- Contrastieve formules ("niet X maar Y", "niet omdat X maar omdat Y")
- Onweerlegbare algemeenheden
- Performatieve authenticiteit ("gewoon", neppe bescheidenheid)
- Nep-revelaties ("Maar hier is de realiteit:")
- Drieslagen
- Retorische afsluitvragen
- Woordherhaling voor dramatisch effect ("Dit. Is. Belangrijk.")
- Brede wereldopeners
- Pseudo-empathie openers
- Em-dashes, overdaad aan uitroeptekens en emoji
- Zware bijvoeglijke naamwoorden en hyperbool
- Overmatig gebruik van metaforen
