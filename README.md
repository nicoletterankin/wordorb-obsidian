# Word Orb Vocabulary -- Obsidian Plugin

Look up an English word from your note and add its definition, pronunciation, etymology, an example sentence and a translation. It uses the Word Orb API.

## What it does

All three commands are in the command palette (`Ctrl+P`, or `Cmd+P` on Mac):

| Command | What happens |
|---------|--------------|
| Enrich selected word | Looks up the word you selected and inserts the result below it. Shortcut: `Ctrl+Shift+W` (`Cmd+Shift+W` on Mac). |
| Enrich word at cursor | The same, for the word under the cursor. |
| Look up word (show in panel) | Looks up the selected word, or the word under the cursor, and shows the result in a window without changing your note. |

The result goes into your note as a callout block or as inline text. You choose which parts to include.

## Installation

### From Community Plugins

1. Open Obsidian Settings.
2. Go to **Community plugins** and click **Browse**.
3. Search for "WordOrb Vocabulary".
4. Click **Install**, then **Enable**.
5. Go to the plugin settings and enter your API key.

### Manual Installation

1. Download `main.js`, `manifest.json`, and `styles.css` from the [latest release](https://github.com/nicoletterankin/wordorb-obsidian/releases).
2. Create a folder: `<vault>/.obsidian/plugins/wordorb-vocabulary/`
3. Place the three files inside that folder.
4. Restart Obsidian, then enable the plugin in Settings > Community plugins.

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| API Key | -- | Your Word Orb API key. The plugin needs one. Get it at [wordorb.ai](https://wordorb.ai). |
| Translation language | Spanish | The language for the translation line, or None. |
| Insert format | Callout block | Callout block or inline text. |
| Include fields | All on | IPA pronunciation, etymology, example sentence, translation. |

## Limits

A key on the $0 plan allows 10,000 lookups a day. Plans and limits are at [wordorb.ai/pricing](https://wordorb.ai/pricing). Coverage varies by word and language.

## About

Word Orb is made by [Lesson of the Day, PBC](https://lotdpbc.com), a California Public Benefit Corporation based in Malibu, California.

## License

MIT
