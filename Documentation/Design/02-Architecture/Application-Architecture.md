# Ricom Application Architecture

**Status:** Draft  
**Version:** 0.1  
**Last updated:** 2026-07-21

## Purpose

This document defines the structural and behavioural architecture of the Ricom CMS interface. It describes the permanent application shell, workspace model, persistent context, navigation behaviour, and major interface regions.

It deliberately does not define visual styling, component appearance, colours, typography, or implementation details. Those belong in the Ricom Design System and Component Catalogue.

## Product Position

Ricom is a website management platform.

Its primary users are people responsible for managing website content and operations, including marketing content editors, web content editors, digital teams, corporate communications teams, and non-technical site owners.

The primary user is not assumed to be a developer or technical administrator. Ricom may expose powerful and complex capabilities, but the interface must not require users to understand the underlying implementation.

## Core Product Model

From an end-user perspective, Ricom has a clear contextual hierarchy:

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

This hierarchy must not be interpreted as strict ownership in every case. Reusable resources may be placed in more than one location.

The interface must distinguish between:

- **Ownership** — which entity governs or contains another entity.
- **Placement** — where a reusable resource is currently used.
- **Navigation context** — where the user opened an entity from.
- **Editing context** — the item and surrounding composition the user is currently working within.

## Global Application Shell

The application shell consists of three persistent regions:

```text
Navigation
Header
Workspace
```

### Navigation

The navigation is the permanent structural anchor of the application.

It:

- remains visible at all times;
- does not move with workspace content;
- contains the active site context;
- provides access to workspaces;
- may contain its own internal scrolling when necessary;
- must never require the user to scroll the workspace back to the top in order to navigate.

### Header

Ricom has a permanent application header positioned above the workspace and to the right of the navigation.

The header exists primarily to provide a familiar location for global and personal controls, such as:

- user account;
- notifications;
- help;
- preferences;
- logout;
- future global utilities.

The header must not become a second navigation bar or a dumping ground for workspace-specific actions.

### Workspace

The workspace is the active working surface.

Each workspace is organised around a specific task or domain. The navigation may be organised by domain, but the workspace itself should support the user’s workflow.

Examples include:

- Dashboard Workspace;
- Builder Workspace;
- Directory Workspace;
- Settings Workspace;
- Modal or decision-dialog experiences.

## Site Context

Every user is assigned access to at least one site when their account is created. Ricom therefore always has an active site context.

Site context persists across the entire application, including tenant-scoped workspaces where the active site does not filter the content.

The interface must preserve the active site without falsely implying that every workspace is site-scoped.

When the user changes site:

1. Ricom keeps the user in the equivalent workspace wherever practical.
2. Site-scoped content reloads for the newly selected site.
3. Invalid selections are cleared.
4. A clear but unobtrusive confirmation indicates that the site has changed.
5. No leave-page confirmation is required because user changes are auto-saved into drafts.

The Dashboard is the default landing page after login unless future personalisation overrides it.

## Scrolling Model

The browser window itself should not be the primary scrolling surface.

Persistent shell regions remain fixed:

- Navigation remains visible.
- Header remains visible.
- Workspace regions own their own scrolling.

Complex workspaces may contain multiple independent scroll regions, such as:

- Structure Tree;
- Canvas;
- Resource Panel;
- Directory table;
- Settings content area.

Each scrollable region must make it clear which content it controls.

## Builder Vocabulary

The following interface terms are provisionally accepted:

| Concept | Canonical term |
|---|---|
| Entire editing environment | Builder Workspace |
| Central composition surface | Canvas |
| Left-hand page or content hierarchy | Structure Tree |
| Panel containing placeable resources | Resource Panel |
| Top command area | Toolbar |
| Fields present across templates | Static Properties |
| Optional content sections above the Canvas | Workspace Tabs |
| Developer-defined drop locations | Regions |

The Resource Panel contains resource categories such as Block Templates, Forms, Library, Documents, and Media.

## Reusable Content Context

Reusable Blocks may be placed in multiple Pages or nested within other Blocks.

When editing a reusable Block, Ricom must make the impact visible before the user acts:

- whether the Block is reusable;
- how many placements use it;
- which Pages or Blocks contain those placements;
- direct navigation to each placement where practical.

Publishing a widely used Block should not require an additional confirmation when the impact is already presented clearly throughout the editing experience.

A contextual return action must take the user back to the Page or Block from which the current Block was opened.

## Draft and Navigation Behaviour

Ricom distinguishes between **unsaved** and **unpublished** work.

In normal editing workflows, meaningful changes are automatically persisted into a draft. Users can therefore navigate freely without fear of losing work.

Ricom should not interrupt navigation with leave-page confirmations merely because a draft contains unpublished changes.

The interface should make draft status and auto-save state visible enough to reinforce trust without becoming visually noisy.

## Destructive Actions

Destructive actions require confirmation.

Confirmation is required because users expect a final opportunity to reconsider an action such as deletion, even where soft deletion or administrative restoration may be technically possible.

Decision dialogs should explain:

- what will happen;
- what is affected;
- whether the action can be restored;
- who can restore it;
- whether restoration is difficult or impossible.

The level of friction should increase with the severity and recoverability of the action.

## Outstanding Shell Decisions

The following remain unresolved:

- exact header contents;
- exact navigation grouping;
- navigation width and collapse behaviour;
- placement and presentation of the site switcher;
- global search;
- notifications model;
- help and support entry points;
- workspace title and orientation model;
- responsive and mobile behaviour.
