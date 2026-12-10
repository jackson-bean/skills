---
name: writing-the-present
description: >
  Write docs, code, comments, names, skills, guides, policies and specs as if they had always
  been this way, with no trace of an earlier version. Use when updating, rewriting, reviewing or
  drafting them with an older version in view. Not for commit messages, changelogs, release notes
  or migration guides.
---

# Writing the present

Writing that describes how things are reads as if it has always been that way. It says what the
thing is and how far it reaches. Its reader never saw an earlier version, so nothing in it depends
on one.

## The tell

A sentence that only makes sense to someone who knew the previous version: "no longer", "instead
of", "unlike before", "there is no X", "now" meaning "didn't used to", "new" in a name, a heading
whose only reason to exist is what used to sit under it. History usually leaks out as a negation,
because the writer is holding the old version and defining the new one against it.

For example, in a module system without a dependency container, and an expense process where
managers approve in Ramp:

- Leaks history: "There is no container."
  Describes the present: "`src/app.ts` builds every module by hand."
- Leaks history: "Your manager approves them in Ramp, and accounting no longer reviews individual
  reports."
  Describes the present: "Your manager reviews and approves your expenses in Ramp."

Each leftover costs the reader words and attention, and leaves them a question they can't answer
("what container?").

## How

Write from what's true. Editing the old text until each sentence is true again keeps its order,
emphasis and gaps, so start from the current state and write it fresh, even when much of the old
wording would survive.

Say what something is, including its scope. "Biome does all linting and formatting" covers what a
list of excluded tools would, without naming them.

## Deprecations

Something that still exists but is on its way out gets marked where it lives ("Deprecated: use
`Y`."). That's a fact about its current status, not history. The rest of the page stays about the
present.

## Writing about the change

Commit messages, changelogs, release notes, announcements, migration guides and a summary of
finished work are about the change, so they talk about before and after. Everything else describes
the thing itself.

## The test

Would someone who never saw the old version find anything that only makes sense because of it?
