# Straddie Tip Loop Lab

A public, question-led static site exploring a lawful tip-loop and local recycling sister site for Straddie Maker-Space Lab.

The site asks how Minjerribah / North Stradbroke Island might recover more useful material locally, build practical skills, and keep more value on-island before everything gets shipped away.

## Page Map

- `index.html` - Home
- `streams.html` - Material streams
- `loop.html` - Lawful loop design
- `microfactory.html` - AI, robotics and microfactory tools
- `governance.html` - Pilot governance and rule-change pathway
- `ecosystem.html` - Links to the wider Straddie / Aura ecosystem
- `forms.html` - Markdown AI-context builder
- `sources.html` - Public source trail

## How It Works

The source of truth is `tools/build_site.py`.

In simple terms:

1. The Python file stores the page list and public copy.
2. Running it writes the public HTML files.
3. The forms page lets a visitor draft a portable AI-context Markdown file.
4. Hero images live in `assets/img/heroes/`.

## Local Build

```powershell
python tools\build_site.py
```

Then preview:

```powershell
python -m http.server 4188 --bind 127.0.0.1
```

Open:

```text
http://127.0.0.1:4188/
```

## Public Posture

This is a proposal and learning workbench. It is not an approval claim, legal advice, engineering design, handling manual, waste-operation authority, cultural authority statement, funding commitment or Council project page.
