# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **The store file is deliberately `.startos-store.json`, not `store.json`.** It shares the volume with ArchiveBox's collection at `/data`, and the dot keeps it out of the user's archive listing. Renaming it to match the rest of the fleet puts StartOS state in the middle of their files.
- **Keep the explicit `0.0.0.0:8000` in the daemon's server command.** Upstream's default CMD listens on 5797, and changing the bound port gives the interface new addresses, breaking every existing user's bookmarks and domains.
