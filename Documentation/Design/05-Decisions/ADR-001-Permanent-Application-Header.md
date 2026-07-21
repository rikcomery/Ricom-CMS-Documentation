# ADR-001: Permanent Application Header

**Status:** Accepted  
**Date:** 2026-07-21

## Decision

Ricom will have a permanent application header.

The header will sit above the workspace and to the right of the navigation rather than spanning the full application width.

## Rationale

The header provides a familiar location for global and personal controls such as account management, notifications, help, preferences, and logout.

This familiarity is useful and does not conflict with Ricom’s goal of a distinctive product experience.

Positioning the header above the workspace keeps the navigation visually independent as the permanent structural anchor of the application.

## Constraints

The header must not:

- duplicate primary navigation;
- become a dumping ground for workspace actions;
- dominate the interface;
- consume more vertical space than its function justifies.

## Alternatives Considered

### No permanent header

Rejected because it removes a familiar and predictable location for personal and global controls without providing a clear user benefit.

### Full-width header

Rejected provisionally because it weakens the distinction between the navigation anchor and the active workspace.
