---
title: "Projects"
# Screenshots float beside their section's text on wide screens (page.html, main.css)
figures: aside
description: "ferrite — an intercepting proxy in Rust; Doc Works — an Obsidian plugin with 1,500+ downloads; reach — a tiling Wayland window manager in Zig; lazygentoo — an Ansible Gentoo installer; and more."
---

Most of what follows is public on [github.com/zarnuq](https://github.com/zarnuq); private work is marked as such.

## ferrite

![ferrite's HTTP history, scoped to one host, with the selected request and its response side by side below](/images/projects/ferrite.png)

**Rust** · [github.com/zarnuq/ferrite](https://github.com/zarnuq/ferrite) · Oct 2026 – present

A Burp Suite-style intercepting proxy for web application penetration testing, written in Rust with
an egui interface.

- **Proxy:** HTTP/1.1, HTTP/2 and WebSockets, TLS MITM with a generated CA, intercept, match & replace, scope, upstream HTTP/SOCKS5
- **Manual tools:** Repeater, WebSocket Repeater, Intruder (all four attack types), Sequencer, Decoder, Comparer
- **Automated:** passive and active scanner, crawler, content discovery, race-condition tester, authorization comparison across identities, OpenAPI/Postman/GraphQL/WSDL import
- Python extension SDK, project files, HAR import/export; packaged as a live ebuild in my Gentoo overlay

## Doc Works & HTML Works

![Doc Works editing a Word document inside Obsidian: ribbon toolbar, ruler, an embedded photo, a callout box and paginated pages](/images/projects/docworks.png)

**TypeScript** · [Doc Works](https://github.com/zarnuq/DocWorks) · [HTML Works](https://github.com/zarnuq/HTMLWorks) · GPL-3.0 · Oct 2026 – present

A matching pair of plugins, both listed in the official Obsidian community plugin directory.
**Doc Works** opens and edits Word, PowerPoint and Excel files inside Obsidian and has passed
**1,500 downloads**. **HTML Works** previews `.html` files and edits their source in Obsidian's own
editor, with Vim motions and editor extensions.

## netdash

**Go** · private repository

A self-hosted homepage that doubles as a hand-authored, live network map. One
[KDL](https://kdl.dev) file describes every host and how they connect; a small Go server probes each
one and serves two views off the same status feed — a **dashboard** of service tiles with status
lights and uptime percentages, and a **map**, an auto-laid-out topology graph derived from how hosts
uplink into each other. Nodes turn red in both views the moment a check fails. It runs CCSO's
service dashboard, watching 40+ club services.

- **Topology is declared, not discovered.** Nesting in the config *is* the uplink, so there is no separate edge list to drift out of sync — declare a host once, reference it by id
- **Strict-parsed config:** unknown properties are an error and every id must resolve, so typos fail the load loudly rather than silently dropping a node
- **HTTP and TCP probes only** — deliberately no ICMP, which would need raw-socket privileges that complicate containers; a TCP connect answers "reachable?" without them
- **SQLite-backed history** with a windowed uptime API
- **Ships as a single static binary** — frontend embedded with `//go:embed` and a pure-Go SQLite driver, so no cgo, no sidecars, no runtime dependencies
- Cytoscape.js + dagre for topology layout; deploys into scratch/distroless

## reach

![reach tiling four terminals, one main window and a stack of three, with the built-in status bar along the top](/images/projects/reach.png)

**Zig** · [github.com/zarnuq/reach](https://github.com/zarnuq/reach) · active since Jun 2026

A custom tiling Wayland window manager built on the [river](https://codeberg.org/river/river)
compositor's window-management protocol — roughly **5,900 lines of Zig**.

- Built-in status bar
- Window rules and multi-monitor support
- Live config reload
- Virtual desktops

## lazi

![lazi's three-column file manager browsing my projects folder](/images/projects/lazi.png)

**Rust** · [github.com/zarnuq/lazi](https://github.com/zarnuq/lazi) · Sep 2026 – present

A terminal workspace whose main tab is a fast three-column file manager in the style of yazi and
ranger — vim keys, image previews over kitty's graphics protocol — plus a git tab that shows the
status of every repository under your project folders. Every key, previewer and opener comes from
config files. Packaged in my Gentoo overlay.

## gendtree

![gendtree tracing why python is installed: the dependency tree from @world on the left, the package's details and reverse dependencies on the right](/images/projects/gendtree.png)

**Rust** · [github.com/zarnuq/gendtree](https://github.com/zarnuq/gendtree)

A graphical dependency browser for Gentoo Portage, with tree and column views, that answers *why is
this installed* by tracing a package back to `@world`. Ships as a single binary.

## lazygentoo

**Ansible / Shell** · [github.com/zarnuq/lazygentoo](https://github.com/zarnuq/lazygentoo) · May – Jul 2026

A custom Gentoo Linux installer driven by three modular Ansible playbooks.

- Partitions disks with **LUKS** full-disk encryption
- Builds a custom kernel and deploys a prebuilt Catalyst stage4 image
- Automates **Secure Boot** key enrollment and kernel image signing
- **TPM2** auto-unlock of the encrypted root, bound to Secure Boot state (PCR 7)

Related: [gentoo-overlay](https://github.com/zarnuq/gentoo-overlay), a personal ebuild repository.

## arsenal-ng

**Go** · [github.com/halilkirazkaya/arsenal-ng](https://github.com/halilkirazkaya/arsenal-ng) · Contributor, Nov 2026

The classic pentest command launcher, rebuilt in Go: 250+ tools and 3,000+ commands behind a fast
terminal UI, packaged in [Kali Linux's official repositories](https://pkg.kali.org/pkg/arsenal-ng),
with 770+ stars and 110+ forks on GitHub. My contribution
([#37](https://github.com/halilkirazkaya/arsenal-ng/pull/37), merged Nov 18, 2026) adds tab
completion for file paths in argument fields, so wordlists and target files can be filled in without
leaving the launcher:

- Completes values starting with `/`, `~/`, `./` or `../`, and moves to the next field when there is nothing left to complete
- Lists multiple matches under the field; Ctrl+N and Ctrl+P cycle through them
- Leaves every other value alone, so it never touches the filesystem unasked
- Ships with unit tests

## Other work

| Project | Language | What it is |
|---|---|---|
| [zhimmer](https://github.com/zarnuq/zhimmer) | Shell (zsh) | A zsh plugin, ~2,600 lines, with benchmarks in the README. 0BSD |
| [pweq](https://github.com/zarnuq/pweq) | Python | PipeWire config generator from an EQ file — replaces EasyEffects and lsp-plugins. MIT |
| [gentoo-overlay](https://github.com/zarnuq/gentoo-overlay) | Shell | Personal Gentoo ebuild repository |
| [musicmux](https://github.com/zarnuq/musicmux) | Python | Curses TUI that cleans up a music library: dedupes by decoded audio, quarantines broken files, re-tags from MusicBrainz + Deezer. Every change is reviewed and reversible |
| [canvasDL](https://github.com/zarnuq/canvasDL) | Python | Browse and bulk-download Canvas LMS courses from a TUI or through an MCP server, signing in via Microsoft SSO |
| [mrm360](https://github.com/CyberLions/mrm360) | TypeScript | CCSO's member management platform: events, RSVP and attendance, Discord. I added an RSVP QR code alongside the check-in QR |
| [wiretap](https://github.com/CyberLions/wiretap) | JavaScript | CCSO's OpenStack VM platform for workshops and competitions. I fixed serial console reconnects and the blank-terminal pane |
| [blue-scripts](https://github.com/zarnuq/blue-scripts) | Shell | Personal blue team scripts |
| [ncae-scripts](https://github.com/zarnuq/ncae-scripts) | Shell | Scripts for NCAE Cyber Games |
| [dotfiles](https://github.com/zarnuq/dotfiles) | — | Linux desktop configuration |
