# ADR-004: Auto-Saved Drafts and Free Navigation

**Status:** Accepted  
**Date:** 2026-07-21

## Decision

Normal navigation does not require leave-page confirmation.

Meaningful changes are auto-saved into drafts and remain available until published or discarded.

## Rationale

Ricom does not normally have unsaved work. It has unpublished work.

Users may change page, site, language, workspace, or close the application without losing their draft changes.

Interrupting navigation with conventional unsaved-change warnings would contradict the actual persistence model.

## Constraint

The interface must provide trustworthy feedback when auto-save is pending, complete, or failed.

A navigation action may need to wait briefly for an in-flight save to complete, but it should not require the user to confirm leaving.
