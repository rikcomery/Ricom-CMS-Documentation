# Ricom Application Architecture

**Status:** Draft  
**Version:** 0.2  
**Last updated:** 2026-07-22

## Product Position

Ricom is a website management platform for content editors, marketing teams, digital teams, corporate communications teams and non-technical site owners. Technical users remain important, but they are not the primary audience for day-to-day content work.

## Context Model

```text
Tenant
└── Site Group
    └── Site
        └── Page
            └── Placements
                ├── Blocks
                ├── Forms
                ├── Documents
                └── Media
```

Reusable resources may appear in multiple placements. The UI must distinguish ownership, placement, navigation context and editing context.

## Application Shell

Normal mode contains:

```text
Navigation | Header
           | Workspace
```

### Navigation

The Navigation is the permanent structural anchor. It contains Ricom identity, the Workspace Family Switcher, active site context and the workspaces available in the selected family.

It does not collapse to icon-only mode. Hiding navigation is handled by Focus Mode.

### Header

The Header sits above the Workspace and to the right of Navigation. It provides workspace orientation plus global capabilities:

- Global Search and Discovery
- Notifications
- Help and Support
- Account

### Workspace

The Workspace is the active working surface and may contain independently scrolling regions.

## Workspace Families

Initial families:

- Content
- Administration

Future families may include Reports or Analytics.

A selector is used rather than a binary toggle so the model can expand.

## Site Context

Ricom always has an active site. Site context remains visible even in tenant-scoped workspaces.

Switching site retains the equivalent workspace where practical, reloads scoped content, clears invalid selections and shows a brief confirmation.

## Focus Mode

Focus Mode removes the shell and expands the active Workspace. It is a single predictable state, not a set of focus presets.

## Search

Ricom distinguishes Workspace Search from Global Search and Discovery.

Global results should explain what the item is, where it is, why it matched, where it is used and what the user can do next.

## Workspace Archetypes

- Dashboard Workspace
- Manager + Editor Workspace
- Directory Workspace
- Settings Workspace
- Builder Workspace
- Report Workspace
- Decision Dialog and Picker

## Canonical Interface Vocabulary

| Concept | Canonical term |
|---|---|
| Outer frame | Application Shell |
| Content / Administration area | Workspace Family |
| Family selector | Workspace Family Switcher |
| Active working area | Workspace |
| Editing environment | Builder Workspace |
| Central editing area | Canvas |
| Left hierarchy | Hierarchy Navigator |
| Placeable-resource panel | Resource Panel |
| Editing-session controls | Command Bar |
| Identity and lifecycle strip | Object Summary |
| Editable fields | Properties |
| Drop zones | Regions |
| Object sections | Canvas Tabs |
| Shell-hidden state | Focus Mode |
