# ADR-003: Fixed Shell and Independent Scrolling

**Status:** Accepted  
**Date:** 2026-07-21

## Decision

The application shell remains fixed within the browser viewport.

Navigation and header remain visible. Workspace regions manage their own scrolling.

## Rationale

Users should never need to scroll back to the top of a page merely to navigate elsewhere.

Ricom is a workspace application rather than a collection of conventional web pages. Independent scrolling supports that model and keeps global controls stable.

## Behaviour

- The browser window is not the primary scrolling surface.
- Navigation remains visible.
- Header remains visible.
- The active workspace owns its scroll.
- Complex workspaces may contain independently scrolling Structure Trees, Canvases, Resource Panels, or data regions.

## Constraint

Nested scroll regions must be used deliberately. Each region must make it obvious what will move when the user scrolls.
