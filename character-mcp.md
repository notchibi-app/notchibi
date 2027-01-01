# Make a character by describing it

Notchibi has an MCP server. With it, an AI assistant that runs on your Mac, like Claude Code, Codex or Kiro, can make a character from your words: "a sleepy fox with a pirate hat that loves pizza".
You see it, get a `.notchibi` file, and Notchibi asks you before it adds it. It is made of Notchibi's own parts, so it hangs, dances, eats and sleeps from the first second.

There is nothing else to install: the server is Notchibi itself, started by your assistant with `--mcp`. It works whether or not Notchibi is running.

## Setup

These lines are for Notchibi in the Applications folder. If yours is somewhere else, change the path.

**Claude Code**

    claude mcp add --scope user notchibi -- /Applications/Notchibi.app/Contents/MacOS/Notchibi --mcp

**Codex**

    codex mcp add notchibi -- /Applications/Notchibi.app/Contents/MacOS/Notchibi --mcp

**Kiro CLI**

    kiro-cli mcp add --scope global --name notchibi --command /Applications/Notchibi.app/Contents/MacOS/Notchibi --args '["--mcp"]'

**The Kiro app and others** that take a file with servers, for Kiro `~/.kiro/settings/mcp.json`:

```json
{
  "mcpServers": {
    "notchibi": {
      "command": "/Applications/Notchibi.app/Contents/MacOS/Notchibi",
      "args": ["--mcp"]
    }
  }
}
```

Start a new session afterwards. To remove it: `claude mcp remove notchibi`, `codex mcp remove notchibi`, or `kiro-cli mcp remove --name notchibi`.

Tried with Claude Code 2.1 and Kiro CLI 3.8. The line for Codex is from its documentation and has not been tried.

## An example

> Make me a Notchibi character: a sleepy fox with a pirate hat that loves pizza. Then open it in Notchibi.

The assistant reads which parts there are, draws the fox, looks at the picture, changes what it does not like, saves `Rusty the Sleepy Pirate Fox.notchibi` in Downloads, and hands it to Notchibi, which shows
it and asks. Then go on in your own words: "darker fur", "let it say something about naps". Any language works. Each version you save is a new file.

Your assistant may ask before it uses a tool. macOS may ask once whether the app you use it in, such as Terminal, may use the Downloads folder.

## The tools

| Tool | What it does |
|---|---|
| `character_parts` | Lists the parts, colors, sizes, and what does not go together |
| `preview_character` | Draws a character, large and at its real size, and says what could not be drawn as written. Saves nothing |
| `save_character` | Writes a new `.notchibi` file, in Downloads or a folder you name |
| `open_in_notchibi` | Opens such a file in Notchibi, which asks you before adding it |

## What it cannot do

- **Add a character by itself**, or change the one in your notch. You decide, in Notchibi.
- **Draw something new.** There are 16 heads and about 100 things to wear, but no surfboard and no tutu, and some things have one color: the bandana is always yellow. The assistant takes what comes closest, and should say so.
- **Write over a file.** If the name is taken, the new one gets a number. It writes nothing but new `.notchibi` files, and never into Notchibi's own folder.

Making, previewing and saving characters is free. Hanging your own from the notch comes with a license, as with those from the workshop.

## Privacy

What you write goes to the AI service that your assistant uses, and so do the character and its picture, because the assistant looks at it. The rules of that service apply.
Notchibi itself sends nothing: the server uses no network and no account. It does not read your settings, your license or the characters you have. The file holds only the character
and its words, nothing about you or your Mac.

## If it does not work

- **The assistant does not find the tools:** check the path, then start a new session. `/mcp` shows the servers in Claude Code and Kiro CLI.
- **It cannot save:** macOS may not let the app that runs the assistant write in that folder. Name another one, or allow it in System Settings, Privacy & Security, Files and Folders.
- **After Notchibi was updated or moved:** start a new session, so that the assistant starts the new version, and change the path if it was moved.
