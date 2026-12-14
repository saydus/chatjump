# ChatJump

**Spotlight for your AI chats.** Press <kbd>⌃</kbd><kbd>⌥</kbd><kbd>Space</kbd>, type whatever you remember, and jump straight to the right conversation in Claude, ChatGPT, Codex, or Amp.

ChatJump is a small native macOS menu-bar app. It reads the chats open in your desktop apps, and [Jev](https://docs.typesafe.ai) ranks them by meaning, so `lisbon hotels` finds the thread titled *"Weekend trip ideas"* because that's what its last message was about. For Claude Code, Codex and Amp it also searches everything said earlier in each conversation.

```
┌──────────────────────────────────────────────────────────────┐
│  lisbon hotels                                       ✦ Jev   │
├──────────────────────────────────────────────────────────────┤
│  ◉  Weekend trip ideas                                  97%  │
│     Codex · last message 2h ago · Thread                     │
│  ◉  Compare travel credit cards                          2%  │
│     ChatGPT · Chat                                           │
└──────────────────────────────────────────────────────────────┘
```

## What it searches

| Source | How it's read | What gets matched |
|---|---|---|
| **Claude** desktop app | Sidebar, through macOS Accessibility | Title, plus every user and assistant message for Code sessions (from `~/.claude/projects`) |
| **ChatGPT** desktop app | Sidebar, through macOS Accessibility | Title |
| **Codex** | `~/.codex/session_index.jsonl` (last 30 days) | Title, plus every user and assistant message (from `~/.codex/sessions`) |
| **Amp** | `amp threads list` (last 30 days, uses your existing `amp` login) | Title, plus every user and assistant message (exported with `amp threads export` and cached in `~/Library/Caches/ChatJump/amp`) |
| **Chrome** | Tabs on `claude.ai` and `chatgpt.com`, through AppleScript | Tab title |

For Claude Code, Codex and Amp, ChatJump indexes every message you and the assistant wrote, skipping tool calls, tool output and injected context. The index lives in memory, is built in the background after the chat list loads, and only rereads transcripts that changed.

Picking a result opens it: ChatJump clicks the sidebar row, opens `codex://threads/<id>`, opens the Amp thread in the Amp app (or on ampcode.com if the app isn't installed), or focuses the Chrome tab.

## How ranking works

1. **As you type**, a local keyword matcher shows results instantly. For chats with a transcript, a local BM25 search over ~400-character passages finds the one passage per chat that best matches the query (in about a millisecond), and how much of the query it covers adds to that chat's score.
2. **When you pause** (about 0.3 s), ChatJump sends one request to Jev with every open chat: its title, its last exchange when there is one, its best passage (for the 40 chats whose passages match best), when its last message was sent, and a coarse keyword-overlap hint. The time lets queries like `yesterday`, `latest` or `a few weeks ago` find the right chat, and breaks near-ties in favor of recent chats.
3. Jev answers two questions in that request:
   - a **Choice** over the chat ids, whose probabilities become the ranking (the percentages you see), and
   - a **Noul** asking whether *any* chat matches, which drives the "weak match" label when nothing does.

A search takes about 0.1 s. Results are cached per query until the chat list refreshes. Without an API key, ChatJump falls back to keyword matching.

## Install

Requires macOS 14 or later and the Xcode command-line tools (`xcode-select --install`).

```bash
git clone https://github.com/saydus/chatjump.git
```

```bash
cd chatjump && ./build.sh
```

`build.sh` compiles the app, signs it locally (ad-hoc), and installs it to `/Applications/ChatJump.app`. Then:

1. **Open ChatJump.** A speech-bubble icon appears in the menu bar. The app also registers itself to open at login; you can turn that off in its menu.
2. **Grant Accessibility.** Go to **System Settings → Privacy & Security → Accessibility**, drag in `/Applications/ChatJump.app`, and turn it on. This is what lets ChatJump read the Claude and ChatGPT sidebars.
3. **Allow Chrome control** when macOS asks. This is only needed for Chrome tabs.
4. **Add a TypeSafe API key.** Choose **Set Jev API key…** from the menu-bar icon, or put it in the environment as `TYPESAFE_API_KEY`. The key is stored in `~/.config/chatjump/typesafe_key` with `0600` permissions.

## Use

| Key | Action |
|---|---|
| <kbd>⌃</kbd><kbd>⌥</kbd><kbd>Space</kbd> | Open or close ChatJump from anywhere |
| <kbd>↑</kbd> <kbd>↓</kbd> | Move through results |
| <kbd>Return</kbd> | Open the selected chat |
| <kbd>Esc</kbd> | Close |
| <kbd>⌘</kbd><kbd>V</kbd> <kbd>⌘</kbd><kbd>C</kbd> <kbd>⌘</kbd><kbd>X</kbd> <kbd>⌘</kbd><kbd>A</kbd> <kbd>⌘</kbd><kbd>Z</kbd> | Paste, copy, cut, select all and undo in the search box. Paste a snippet from a chat to find that chat. |
| <kbd>⌘</kbd><kbd>C</kbd> with nothing selected | Copy the highlighted chat's title |

With an empty query you see every open chat, in sidebar order for Claude and ChatGPT and by recency for Codex and Amp.

Each result shows how long ago its last message was sent (`last message 3h ago`), when ChatJump can tell: for Claude Code sessions and Codex threads it reads the timestamp of the last message in the transcript, and for Amp threads it uses the time Amp reports the thread was last updated. ChatGPT and claude.ai chats don't store messages on your Mac, so they show no time.

## Privacy

Everything runs locally except the ranking call. When Jev is enabled, each search sends your query and, for every open chat, its **title, app name, last user and assistant messages** (truncated to roughly 750 characters) **and the time of its last message** to `api.typesafe.ai`. For up to 40 Claude Code, Codex and Amp chats it also sends the **one passage of about 400 characters** that best matches the query. That passage can come from anywhere in the conversation, so it may include something said long ago. Full transcripts are searched on your Mac and never sent; the index is kept in memory only. Amp threads live on Amp's servers, so ChatJump asks your `amp` CLI for them and keeps a text-only copy of each thread's messages in `~/Library/Caches/ChatJump/amp` (delete it any time). Nothing else leaves your Mac, and nothing else is stored by ChatJump beyond the API key file.

If that's more than you want to share, leave the key unset and ChatJump uses local keyword matching only.

## Troubleshooting

**The Claude or ChatGPT sidebar shows no chats.** Accessibility is probably off. The menu-bar menu shows `Accessibility: on` or `OFF`.

**It stopped working after I rebuilt it.** macOS ties the Accessibility permission of an ad-hoc-signed app to that exact build. After every `./build.sh`, remove ChatJump from the Accessibility list with **–** and add it again. Signing with a real Developer ID certificate avoids this.

**A source finds nothing.** Run the diagnostic mode, which writes what each source found to `~/Library/Logs/ChatJump/items.txt` and the raw sidebar trees to `ax-claude.txt` and `ax-chatgpt.txt`:

```bash
open /Applications/ChatJump.app --args --dump
```

The sidebar layouts of the Claude and ChatGPT apps change between versions. If one stops parsing, those dumps show what changed. Please include them in an issue, after removing anything private.

## Limitations

- ChatGPT conversations and claude.ai chats are matched on **titles only**, because their messages aren't stored on your Mac.
- Only chats the sidebar has loaded are visible. Chats hidden behind "Show more" or far down a long list may be missed.
- Amp needs the `amp` CLI installed and signed in. It lists your 60 most recent threads. Messages for a new or changed thread appear on the next refresh after it is exported (up to 12 threads per refresh).
- Jev's Choice question takes up to 255 options, so only the top 255 chats by keyword score are ranked.

## Roadmap

- Semantic (embedding) search over transcript passages, so a query can find a passage that shares no words with it.
- A configurable hotkey.
- More sources (Safari, Arc, other agent apps).

## Project layout

```
Sources/
  main.swift            App, hotkey, menu bar, search panel
  Collectors.swift      Claude, ChatGPT and Chrome sources, plus Accessibility helpers
  MoreCollectors.swift  Codex and Amp sources, local transcript reader
  Ranker.swift          Keyword matcher, transcript passage search (BM25) and the Jev request
build.sh                Build, sign and install
```

## License

[MIT](LICENSE)
