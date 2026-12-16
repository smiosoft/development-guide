# Review

_A mostly reasonable approach to reviewing C# changes._

Ask these questions of every change, in this order, so the costly findings come first.
Read the whole unit as it will stand, not only the diff.

## Boundaries

1. Which aggregate owns each change, and is the method on it?
2. Do the aggregates' folders still depend one way, counting every type but `Identifier<T>`?
3. Does any property, field or event copy a fact another aggregate or service holds, other than the terms its record was offered or made on and the parties they bind?
4. Does any method need "the world" as an input, rather than the aggregates it reads to decide?

## Design

1. Does each handler read as one main path, with edge cases carried through it?
2. Is any cross-cutting work repeated in handlers that a behaviour or middleware could hold?
3. Is any switch over a kind repeated, and does it decide behaviour or only translate?
4. Is any status question asked in more than one method?
5. If a new kind of anything the change touches were added, which files would change, and does each need to?
6. Where a pattern is proposed, what branch, switch or copy does it remove today?

## Vocabulary

1. Which fact is computed in more than one place, and what is its name?
2. What does each call site have to know?
3. Does every word mean one thing, and match the agreed design's words?
4. Is any type a copy of another context's vocabulary, or a bag of nullables chosen by a kind?

## Behaviour

1. For each derived value, write its lifecycle scenarios from the business's side before reading the code, then check the code against them.
2. Is each change the method's own fact, or a reaction for the application step?
3. Does each method apply one event, once, after building every record?
4. Is the guard order authority, inputs, convergence, then state rules?
5. Does a repeated call converge, and is every success something actually done?
6. Does every root loaded from a snapshot keep its `Revision` through `FromSnapshot`, `ToSnapshot`, its entity, and both its insert and its update?

## Signatures

1. Does each behaviour take `by`, then `at` alone or one parameters record holding every other input?
2. Do sibling methods share one call shape and one answer type?
3. Is every parameter named by its role?

## Reading shape

1. Put each changed method beside its sibling and the code it replaces: is it shorter and plainer?
2. Count the concepts, exits, nesting and locals it adds, and justify each.
3. Does any aggregate root have a non-public method other than `When`?
4. For a method over about 60 lines, which part belongs on a primitive?
5. Does any LINQ chain do more than one step, or any line do more than one thing?
6. Does every input, field, branch and type earn its place?
7. Does an existing mechanism in Common or a sibling already do this?

## Failures

1. Is every refusal coded, and typed only when the caller acts on it?
2. Does every typed message speak to the person, with no ids, enum names or brackets?

## Comments

1. Is every added comment a reason the code cannot hold?

## Tests

1. Does every spec follow the project's structure and ARRANGE/ACT shape?
2. Does every guard have a spec that fails when the guard is removed?
3. Could any spec pass under a weaker rule?

## Handover

A handover carries a Review section: what was checked, what was found, and what changed.
It lists each new or changed member with one line on what it answers.
A finding against an agreed decision needs new evidence, or it is not a finding.
