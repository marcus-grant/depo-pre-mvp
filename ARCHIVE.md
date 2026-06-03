# depo archive

This repository is the frozen history of the depo project across its
eras. The active, maintained project lives in a separate repository
(`depo`), whose history is a cleaned rewrite of the FastAPI era
preserved here.

This branch (`archive-meta`) is an orphan branch. It shares no history
with any code branch and exists only to hold this document, so it is
never disturbed by imports or rewrites on the history branches.

## Branches

### main
The FastAPI-era history as it originally stood, before the history
rewrite. Tip: `018541c`. This retains the original commit records,
including tooling-related artifacts later removed from the active repo.
This is the canonical "as it happened" record of the FastAPI era.

### django-legacy
The pre-FastAPI era, when depo was a Django project. Root commit:
`a5e42e2`. This predates the FastAPI rewrite entirely and is kept as
the earliest preserved history of the project.

### feature, ref, and test branches
The `ft/*`, `ref/*`, `tst/*`, and `legacy/*` branches are the original
development branches from the FastAPI era, preserved as-is.

## The splits

- Django era (`django-legacy`, root `a5e42e2`) -> rewritten from
  scratch into the FastAPI era.
- FastAPI era (`main`, tip `018541c`) -> history cleaned and rewritten
  into the active `depo` repository. The active repo is independent;
  its history is a rewrite of this one, not a git continuation.

## Intent

The active `depo` repository stays clean and is the place where work
continues. This archive preserves the full original record. A unified,
walkable timeline (Django -> FastAPI -> active) may be assembled here
later via replace/graft refs; that work does not alter the active repo.
