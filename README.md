# Integrations documentation

Central documentation for the systems and integrations behind foodwatch's Windmill setup. It is the entry point for all workspaces: `de-integrations`, `fr-integrations`, `at-integrations`.

## Layout

```
f/                      one folder per connector (system), named after its Windmill folder
  typo3/                README.md: what TYPO3 sends to Windmill and what it receives
  optimizely/           README.md
  fundraisingbox/       README.md
  evewa4/               README.md (VeWa 7 via the eVEWA4 API)
  processes/              one folder per process (domain), one YAML file per event
    donations/
    newsletter/
    petitions/
    donorcare/
    shared/
index.yaml              processes, systems and departments
sonderfaelle.yaml       edge cases that apply to all events
```

## What lives where

| Topic | Documented in |
|---|---|
| Systems (connectors): purpose, owner, status, events sent and received | this repo, `f/<system>/README.md` |
| Processes and their events (triggers, data, responses) | this repo, `f/processes/<domain>/<event-id>.yaml` |
| Edge cases valid for every event | this repo, `sonderfaelle.yaml` |
| Workspace-specific flows and scripts | the matching `*-integrations` repo |

Rule: every event has exactly one home in this repo. Nothing is copied between repos.

## Conventions

- **One workspace per country or entity:** `de-`, `fr-`, `at-integrations`. Each has its own Windmill workspace.
- **Connectors by system:** the folder name is the system, not the Windmill route. Each event YAML names its `windmill_route`.
- **Events by process:** the folder is the process (domain). The file name is the event id.
- **Generated, not hand-written:** all YAML is exported from the event catalog. Do not edit it directly; change the catalog and export again.
- **Workspace-spanning processes:** not documented here for now, for privacy reasons. Each event is documented in the workspace whose Windmill route runs it.

## Open points

- Assign each event to its owning workspace (de, fr, at).
- Decide whether the Windmill routes move to match the folder layout.
- Ohme exists only in France and is not in the catalog yet.
