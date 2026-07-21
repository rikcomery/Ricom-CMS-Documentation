# ADR-005: Destructive Action Decision Dialogs

**Status:** Accepted  
**Date:** 2026-07-21

## Decision

All destructive actions require a decision dialog.

## Rationale

Users commonly expect a final opportunity to reconsider deletion. Technical recoverability does not remove that expectation.

Some entities are soft-deleted and recoverable by a Super Administrator. Some can be restored directly by an end user. Others are difficult or impossible for an end user to restore.

The dialog must make that distinction clear.

## Required Content

A destructive-action dialog should state:

- the exact item being affected;
- what will happen;
- related items or placements affected;
- whether it can be restored;
- who can restore it;
- whether the action is permanent.

## Friction

Higher-impact and less-recoverable actions may require stronger confirmation, including typed-name confirmation for genuinely critical operations.

Routine publishing is not a destructive action and should not receive this treatment merely because it has broad reach.
