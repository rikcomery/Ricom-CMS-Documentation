# ADR-002: Persistent Site Context

**Status:** Accepted  
**Date:** 2026-07-21

## Decision

Ricom will always maintain an active site context.

The active site remains visible throughout the application, including tenant-scoped workspaces where the site does not filter the underlying resource list.

## Rationale

Every user is assigned access to at least one site when created, so an orphaned user without site context does not exist.

The active site is a fundamental part of the user’s orientation within Ricom. Removing it on tenant-scoped screens would create unnecessary context loss.

## Behaviour

When the user switches site:

- Ricom remains in the equivalent workspace wherever practical;
- site-scoped content reloads for the new site;
- invalid selections are cleared;
- the switch is confirmed unobtrusively;
- no leave-page warning is shown, because changes are auto-saved into drafts.

## Risk

On tenant-scoped screens, displaying an active site may falsely imply that the content is filtered to that site.

The UI must clearly communicate workspace scope without removing the active site context.
