# Builder Workspace Architecture

**Status:** Draft  
**Version:** 0.1  
**Last updated:** 2026-07-22

## Purpose

The Builder is Ricom's primary structured editing environment. It is a content composer, not a free-form page designer.

## Container Model

The Builder edits exactly one container at a time.

Current container types:

- Page
- Block

Both may contain:

- Properties
- Regions

## Editing Loop

1. Select a Page.
2. Edit Page Properties.
3. Drag resources into Regions.
4. Open a placed Block.
5. Edit its Properties and Regions.
6. Return to the parent Block or originating Page.
7. Switch language as required.
8. Publish or submit into a future approval workflow.
9. Select another Page and continue.

## Major Regions

```text
Command Bar
Object Summary
Canvas Tabs
Hierarchy Navigator | Canvas | Resource Panel
```

### Canvas

The Canvas is the heart of the Builder and receives as much space as practical.

Representations:

- Property Editor
- Inline Editor

Changing representation changes the Canvas, not the surrounding Builder.

### Hierarchy Navigator

In Pages, it shows only the site's Page hierarchy.

Responsibilities:

- navigate between Pages
- show the current Page
- create child Pages
- reorder Pages
- delete Pages through a decision dialog
- communicate limited state

With no Page selected, the Canvas instructs the user to choose one.

### Resource Panel

Contains placeable resources:

- Block Templates
- Library
- Forms
- Documents
- Media

Provider navigation remains unresolved. Tabs remain the incumbent until a better approach is proven.

### Canvas Tabs

Canvas Tabs expose template-defined subsets of Properties and Regions. They remain available in Focus Mode.

### Object Summary

Shows high-value information such as:

- name
- template or type
- lifecycle state
- object ID
- reusable status and usage count
- auto-save state where useful

Additional details expand in place.

### Command Bar

Likely groups:

- language and translation
- Canvas representation
- lifecycle action
- Resource Panel visibility
- Focus Mode
- future preview, history, comparison and workflow actions

Exact layout remains unresolved.

## Opening Blocks

Placed Blocks are not opened by clicking the whole card because they are draggable.

Each placed Block provides:

- explicit Open/Edit action
- dedicated drag handle
- overflow menu for secondary actions

The Builder retains an editing path so users can return to the parent Block or originating Page.

## Reusable Blocks

The editor shows:

- reusable status
- number of placements
- access to placement details
- direct navigation to a placement where practical

## Properties and Regions

Properties are form controls such as text, rich text, image picker, document picker, radio group, select or checkbox.

Regions are developer-defined drop zones accepting supported resources.

Properties and Regions appear in the order and tabs defined by the template.

## Auto-save and Lifecycle

Meaningful changes auto-save into a draft.

Saving states:

- Saving
- Saved
- Failed / Retrying

Publication state is separate.

Publishing shows success feedback, changes the primary action to Unpublish and does not navigate away.

Discard Draft returns to the published state.

Historic versions may be copied into a new draft without deleting later history.

## Focus Mode

Focus Mode hides the Application Shell.

Within the Builder:

- Canvas Tabs remain
- Canvas remains
- required Command Bar controls remain
- pinned panels remain
- unpinned panels stay hidden

## Outstanding Decisions

- Command Bar layout
- Object Summary detail
- resource-provider navigation
- panel widths and resizing
- pin and overlay behaviour
- editing-path presentation
- placed Block card layout
- Region states
- hierarchy status indicators
- approval workflow interaction
- final lifecycle terminology
