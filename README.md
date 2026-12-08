<div align="center">

  <a href="https://github.com/NousResearch/hermes-agent">
    <img src="https://github.com/user-attachments/assets/ac2f5702-c842-4b2e-9340-737481fa0ece" width="96" height="96" alt="Nous Research Hermes mark" />
  </a>

  # Hermes in Hebrew · עברית

  **Hermes, right to left.**

  A Hebrew language pack for Hermes Agent: the CLI, the messaging gateway, the TUI and Hermes Desktop.
  Desktop flips to a right-to-left layout; prompts, replies and tips come back in Hebrew.

  <sub>POWERED BY <a href="https://github.com/NousResearch/hermes-agent">HERMES AGENT</a> &nbsp;·&nbsp; COMMUNITY PLUGIN &nbsp;·&nbsp; VERSION 0.1.1</sub>

  <br /><br />

  [What it covers](#what-it-covers) &nbsp;·&nbsp; [Install it](#install) &nbsp;·&nbsp; [What it does on your machine](#what-it-does-on-your-machine)

</div>

![A marble Hermes reads a mirrored, right-to-left window of dithered glyphs](assets/catalog-banner.png)

## What it covers

Hermes does not ship Hebrew, so this pack brings all three catalogs:

| Surface | File | Translated | Covers |
| --- | --- | --- | --- |
| Core | `locales/he.yaml` | 3,451 of 3,542 | CLI prompts and messages, approval prompts, gateway replies, platform messages, tips |
| TUI | `locales/he.tui.yaml` | 1,427 of 1,451 | `hermes --tui`: status bar, composer, hotkey help, prompts |
| Desktop | `locales/he.desktop.yaml` | 5,946 of 6,045 | Hermes Desktop in both the redesigned and the classic shell, with the layout flipped to right-to-left |

Counts are against Hermes `main` at the commit named in each file's header. Anything the pack does not translate falls back to English, so a newer Hermes never shows a blank label.

What stays in English:

- What the agent itself writes. Ask it to answer in Hebrew in your prompt or in `SOUL.md`.
- Commands, flags, config keys, environment variables, file paths and product names, so they still match what you type.
- Answer letters the code matches on (`[o]`, `[s]`, `[a]`, `[d]` in approval prompts), and markers Hermes reads back.
- A handful of Desktop and TUI labels whose English wording changes with an argument (Show/Hide, on/off). The pack format carries one wording per label, so those keep the correct English text instead of a Hebrew one that would be wrong half the time.
- Parts of the redesigned Desktop shell that Hermes keeps outside its catalogs: the "Welcome to Hermes" home, the Settings home rows, Connections, Notifications, "This device", the usage-stats card and a few Appearance and Agents labels. They only exist in the languages Hermes bundles, so a language pack cannot reach them yet.
- Lists in the catalogs, such as the rotating composer placeholders and the backup "keeps / replaces" lists. Language packs carry text only.

## Install

```sh
hermes plugins install Adolanium/hermes-lang-he
hermes config set display.language he
```

Restart a running gateway or TUI so it picks up the pack. In Desktop, pick **עברית** in the language switcher.

The pack needs Hermes Agent 0.21.6 or later.

## What it does on your machine

Nothing beyond adding text.

- Three YAML catalogs and a manifest. No network calls, no files read outside its own folder, no shell commands, no background processes, no telemetry.
- `__init__.py` exists only so Desktop's "Install from Git" accepts the pack ([hermes-agent#138118](https://github.com/NousResearch/hermes-agent/issues/138118)); its `register()` does nothing.
- Installing the pack never changes your language. You opt in with `display.language`.

## Translation notes

- Gender-neutral wording throughout: impersonal forms ("יש ל…", "אפשר ל…") and verbal nouns for buttons ("שמירה", "סגירה").
- The Desktop uses the redesigned shell's names: צ׳אטים, סוכנים, שגרות, מכונות, ספרייה. A pack has one wording per label, so the classic shell shows the same names.
- Terms: session = סשן, skill = מיומנות, plugin = תוסף, profile = פרופיל, provider = ספק, agent = סוכן, subagent = סוכן משנה.
- Product names stay in Latin script, joined with a hyphen when Hebrew adds a prefix ("ה-backend", "ב-Stripe").
- The Desktop catalog started from the Hebrew translation proposed in [hermes-agent#124840](https://github.com/NousResearch/hermes-agent/pull/124840), brought up to date with current Hermes.

Corrections are welcome as issues or pull requests.

## Keeping it current

Hermes adds and renames strings often. To see what changed against a hermes-agent checkout:

```sh
python tools/sync_keys.py ../hermes-agent
python tools/sync_keys.py ../hermes-agent --missing missing.txt   # list untranslated keys
python tools/sync_keys.py ../hermes-agent --fix                   # drop keys Hermes no longer has
```

Then check the pack the same way the catalog does:

```sh
hermes plugins validate .
```

<br />

<div align="center">
  <strong>Hermes in Hebrew</strong><br />
  <sub>The same agent, right to left.</sub>
</div>

<br />

## License

[MIT](LICENSE).

> **Community project**
>
> Hermes in Hebrew is an independent community plugin. It is not affiliated with, endorsed by, sponsored by, or officially associated with [Nous Research](https://github.com/NousResearch) or the [Hermes Agent project](https://github.com/NousResearch/hermes-agent). Hermes, Hermes Agent and Nous Research are names and marks belonging to their respective owners.
