@AGENTS.md

# Claude-only notes

## Keep the claude.ai artifact up to date

Besides GitHub Pages, the game is published as a claude.ai artifact (shared by
link): https://claude.ai/artifact/84kUEjHb6Vzo3ZVvR7GWBN

After any change that affects the game, in addition to the steps in AGENTS.md:

1. `npm run build:artifact` (writes `dist-artifact/golden-fortune.html`)
2. Republish that file to the URL above (Artifact publish with `url` set to it;
   read it first if this conversation hasn't published or read it yet)

Do this without being asked, and tell the user it was republished.
