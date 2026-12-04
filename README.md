# mcp-video-editor-plugins

A curated collection of the top 20 GitHub results for **"mcp server video editor"**
(GitHub search, best-match order, collected 2026-12-03 by Bobbi for Robert Pelloni).

## Layout
- `base/` — the base module: **kajisho5/ffmpeg-skill** (vendored copy; upstream
  https://github.com/kajisho5/ffmpeg-skill). Chosen as base: 14,022 stars, an MCP
  server (`mcp/`, `server.json`) exposing 41 FFmpeg tools — trim, concat,
  transitions, overlays, captions, effects — all local, no account, runs anywhere
  FFmpeg runs (this machine and pink alike).
- `reference/<name>/` — the other 19 results as **git submodules**, kept for
  inspiration and reference: editor-specific integrations (CapCut, OpenCut,
  Filmora), full AI-native editors with MCP built in (OpenEdit, CutVoke,
  MakeMyClip, ChatCut), and more.

## The 20 (best-match order)
| # | Repo | Stars | What it is |
|---|------|-------|-----------|
| 1 | AISEO-VirtualabDigital/mcp-video-editor | 82 | MCP server for CapCut + OpenCut (TypeScript) |
| 2 | mrbuslov/capcut-ai-editor | 130 | CapCut MCP: talking-head automation, pause removal |
| 3 | **kajisho5/ffmpeg-skill** | **14,022** | **BASE — 41 FFmpeg tools as an MCP server + agent skill** |
| 4 | MakeMyClip/editor | 76 | MCP server + CLI: silence removal, transcript editing, 19 FFmpeg tools |
| 5 | ABO3SKRALMASAOODI/awesome-ai-video-editing | 6 | Awesome-list of AI video editing |
| 6 | kenimo49/opencut-mcp | 9 | MCP for OpenCut classic (Playwright-driven) |
| 7 | Cassette-Editor/oh-my-cassette | 217 | AI montage co-editor plugin + MCP server |
| 8 | 1mrnewton/cutlass | 87 | Open-source video editor (Rust), effects/transitions |
| 9 | Avik-creator/markdown_video | 46 | Markdown → MP4 renderer |
| 10 | ChatCut-Inc/agent-plugin | 1,120 | ChatCut AI video editor plugin + MCP server |
| 11 | AH64-dll/OpenEdit | 63 | AI-native editor app, local MCP server, Windows+Linux |
| 12 | dongnguyenvie/BashCut | 80 | Native macOS editor drivable by coding agents |
| 13 | jaisurya-dev-art/rigby2d | 440 | 2D skeletal animation editor (search noise, kept for completeness) |
| 14 | x777/frontstage | 16 | AI-native editor, browser/Windows |
| 15 | aj47/gmclip-video | 5 | Video tool (Rust) |
| 16 | timkulbaev/ai-video-editor | 14 | CLI auto-editor: silence/filler removal |
| 17 | chandler767/mcp-video-editor | 5 | MCP video editor (Go) — in `reference/mcp-video-editor-go/` |
| 18 | OrellBuehler/kerf | 15 | AI-assisted video/audio editor (Rust+Tauri) with MCP server |
| 19 | frankShan001/CutVoke | 60 | Open-source AI editor with built-in MCP server |
| 20 | SkieAdmin/FilmoraMCP-Server | 8 | MCP server for Filmora |

## Notes
- Submodule pins are the HEAD commits as of 2026-12-03 (shallow clones).
- `base/` is a vendored working copy (not a submodule) so it can be patched and
  extended directly; its upstream is recorded in `.gitmodules` for provenance.
