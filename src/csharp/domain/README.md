# Domain

_A mostly reasonable approach to domain code._

1. [Boundaries](#boundaries)
2. [Aggregates](#aggregates)
3. [Behaviours](#behaviours)
4. [Values](#values)
5. [Vocabulary](#vocabulary)
6. [Outcomes and failures](#outcomes-and-failures)
7. [Reading shape](#reading-shape)

## Boundaries

### _Give each aggregate one folder_

The domain project holds one folder per aggregate, flat.
A value concept shared by several aggregates sits under `X/<Concept>`.
An aggregate that is retiring moves to `Legacy/<Aggregate>`.
Add a folder level only when it names a boundary the repository has.

```txt
Domain
+---Patrols
|   +---Events
|   \---Primitives
+---Alerts
+---X
|   \---Shares
\---Legacy
    \---Patrols
```

### _Keep a type about one aggregate in its folder_

State, events, parameters and primitives about one aggregate live in that aggregate's folder.
A type that gathers two or more aggregates for an operation is a context: `Domain/X/<Name>Contexts` when the domain consumes it, `Application/Resources/<Name>Contexts` when only handlers do.
A context holds data and the scope it was loaded for, never behaviour.

### _Refer to another aggregate by its identity_

An aggregate holds another aggregate's `Identifier<T>`, never the aggregate itself.
Consistency across aggregates is the application layer's to coordinate.

### _Run dependencies between aggregates one way_

A type in one aggregate's folder never names a type from a folder that names it back, apart from its `Identifier<T>`.
When one aggregate creates another, only one of them names the other: the creator names the created type, or the created type's factory takes its parent.

DO:

```csharp
// Patrols names Alerts; Alerts holds only Identifier<Patrol>
public static Outcome<Alert> Raise(Authority by, RaiseAlertParameters parameters)
```

DON'T:

```csharp
// Patrols names Alerts, and Alerts names Patrols back
public Outcome<Alert> RaiseAlert(Authority by, Alert? openAlert, RaiseAlertPatrolParameters parameters)
public static Outcome<Alert> RaiseForPatrol(Authority by, Patrol patrol, RaiseAlertParameters parameters)
```

### _Give each fact one owner_

A property never copies a fact another aggregate or service holds; another service's facts arrive as projections.
A record keeps, as its own facts, the terms it was offered or made on and the parties they bind, fixed when it is made.
An event carries facts its producer owns, including the terms of a record it makes, never another aggregate's verdict or a conclusion the reader can derive.

DO:

```csharp
var provider = patrol.GetProvider(stop);
```

DON'T:

```csharp
stop.Provider = patrol.Provider;
```

## Aggregates

### _Enact one fact, and the parts it owns_

A root method changes the fact it is named for and the parts it owns, such as creating its own child.
A reaction or policy that a use case could order, skip or do later is its own method, called by the application step.
A method that needs "the world", such as a repository, a clock or an injected service, as an input has the wrong boundary.
Aggregates a behaviour reads to decide are its inputs.

### _Name a behaviour by the change to itself_

DO:

```csharp
stop.ChangeRange(by, parameters);
```

DON'T:

```csharp
stop.FollowAlert(by, alert);
```

### _Apply one event, once_

A method applies one event type, named for what happened.
It builds every record it changes first, then calls `Apply` once.
Branches choose the record, never which `Apply` runs.
One event may carry several records.

DO:

```csharp
var stop = TryGetStop(parameters.StopId, out var held)
        ? held with { VisitedAt = parameters.At }
        : PatrolStop.For(parameters);
return Apply(new PatrolStopVisited()
{
    OccurredAt = parameters.At,
    PatrolId = Id,
    Stop = stop,
});
```

DON'T:

```csharp
if (TryGetStop(parameters.StopId, out var held))
{
    return Apply(new PatrolStopRevisited() { ... });
}
return Apply(new PatrolStopVisited() { ... });
```

### _Let `When` only set_

`When` applies the payload's state.
It never builds child records, calls helpers or decides business rules.
A condition that only governs audit fields may stay, with a one-line comment.

### _Give an event the fields of what happened_

An event's fields are what `When` sets or what the change happened with.
Old and new pairs belong only on events whose subject is the change (`…Changed`, `…Rescheduled`).
An event carries no field kept for an application step to read.

### _Keep stored children in the root's own collections_

An aggregate stores its children with an identity in private `SortedDictionary` fields keyed by that identity, exposed as read-only collections.
`When` sets each record its event carries, by identity, and replaces a collection only when the event carries the whole of it.
A child with no identity, which no act or read addresses on its own, is a value: keep values in a private `List<T>`, or a `HashSet<T>` where order and repeats mean nothing, and replace the whole collection from the event that carries it.
A wrapper type around a collection is an input to a behaviour, never stored state.

DO:

```csharp
private readonly SortedDictionary<Identifier<PatrolStop>, PatrolStop> _stops = [];
public IReadOnlyCollection<PatrolStop> Stops { get => _stops.Values; }

private readonly List<PatrolWindow> _windows = [];
public IReadOnlyList<PatrolWindow> Windows { get => _windows; }
```

DON'T:

```csharp
public PatrolStops Stops { get; private set; } = PatrolStops.NONE;
```

### _Let a part carry its own moves_

A part's transitions are small public methods on the part (a stop is visited, a session resolves), so a root method reads as a short sequence of named moves.

### _Split a root by method, and nothing else_

An aggregate root is one partial file per public method (`Patrol.Assign.cs`).
A method's file holds that method only.
An aggregate root's only non-public method is `When`.
The one exception is a behaviour that only another aggregate may call, which is `internal`.
Logic used by one method stays inline in it; logic shared by several is public behaviour on the type that owns the concept.

### _Keep the revision through every load and save_

A root loaded from a snapshot keeps its `Revision`.
Its snapshot holds a required `Revision`, `FromSnapshot` and `ToSnapshot` carry it, and its entity stores it in a required column written on insert and update.
The domain test project's `DomainTests.Roots` fails for a root whose snapshot does not require it.
A root built by `FromProjection` keeps no revision of its own.

DO:

```csharp
public sealed record PatrolSnapshot
{
    public required Guid ETag { get; init; }
    public required Revision Revision { get; init; }
    public required Identifier<Patrol> Id { get; init; }
}
```

DON'T:

```csharp
public sealed record PatrolSnapshot
{
    public required Guid ETag { get; init; }
    public required Identifier<Patrol> Id { get; init; }
}
```

## Behaviours

### _Authorise first, in the behaviour's own terms_

`by.AuthoriseWith(...)` is the first decision a behaviour makes; only locals naming its inputs come before it.
Every behaviour declares its own rule, even when a parent has checked.
A calculation over inputs the caller already holds takes no `by`.

DO:

```csharp
var authorisation = by.AuthoriseWith(policy =>
{
    policy.RequireSubject(AssignedTo, justification: "a patrol is ended by the person it is assigned to");
});
if (authorisation.HasFailed)
{
    return Outcome.Fail(authorisation.Failures);
}
```

### _Guard in a fixed order_

A behaviour checks, in order: authority, its inputs (each valid, then related to each other), convergence, then its state rules.
A check of an input against the aggregate's own state is a state rule.

### _Converge when already done_

A behaviour asked for the state it is already in succeeds with no event.
It refuses anything else it cannot do, and never succeeds for something not done.
A repeated or redelivered call creates nothing new.
Creation is keyed by the caller's or provider's id, or by a parent's pointer or a natural key under a unique index, either saved in the same unit of work as the record.

### _Lift a rule only through an input that names it_

A caller steps past a rule only with an input naming that rule, which the behaviour authorises.
Methods are never named for an actor.

DO:

```csharp
public required bool StepPastCurfew { get; init; }
```

DON'T:

```csharp
patrol.AssignAsCommissioner(by, parameters);
```

### _Take `by`, then `at` alone or one parameters record_

A behaviour takes `Authority by`, then either `Instant at` when the moment is its only input, or one `<Verb><Aggregate>Parameters` record holding every other input, `At` first.
The record holds any aggregate or collection the behaviour reads, each named by its role.
Each behaviour owns its record, a sealed record with `required` members, even when one maps into another (`EnsurePatrolParameters` is mapped into `AddPatrolParameters` inside `Ensure`).
Every event the behaviour raises sets `OccurredAt` from that moment.

DO:

```csharp
public Outcome<PatrolChanges> RecordSighting(Authority by, RecordSightingPatrolParameters parameters)
public Outcome Archive(Authority by, Instant at)

public sealed record RecordSightingPatrolParameters
{
    public required Instant At { get; init; }
    public required Alert Alert { get; init; }
    public required string Location { get; init; }
}
```

DON'T:

```csharp
public Outcome<PatrolChanges> RecordSighting(Authority by, Alert alert, RecordSightingPatrolParameters parameters)
public Outcome Archive(Authority by, ArchivePatrolParameters parameters)
```

### _Give a calculation its state first_

A calculation takes the state it reads but does not own first, then the inputs of its question.

```csharp
calendar.GetBookableSlots(entries, scheduleContext, items, range, granularity);
```

### _Keep sibling call shapes alike_

Sibling methods take their inputs in the same style and answer through the same type.
A move that can be refused returns `Outcome`, even when one caller filters first.

### _Never read a clock_

The domain takes the moment as `At`.
The handler reads its clock once per operation and passes that value to every call.
A time a message carries as a fact (`SettledAt`) stays in the payload.

## Values

### _Build a refusable value through its factory_

A value that can be refused is built by `Create` or `Parse`, which returns an `Outcome` with each refusal coded; see [Name a factory by what it does](../README.md#name-a-factory-by-what-it-does).

```csharp
public static Outcome<PatrolWindow> Create(Duration minimumNotice, Duration howFarAhead)
```

### _Let a policy answer its question_

A policy is a value that decides; callers ask it and never read its fields.
A static class named `<Concept>Policies` holds a concept's constants, such as its limits and defaults, and nothing else.

DO:

```csharp
if (!curfew.Admits(startAt, parameters.At))
```

DON'T:

```csharp
if (startAt - parameters.At < curfew.MinimumNotice)
```

### _Compute in `Get` methods_

A computation is a `Get*()` method, never an expression-bodied property.
A question asked before acting is `Can*` or `Has*`.
A lookup that may find nothing is `Try*`, returning a `bool` with the result in an `out` parameter.

### _Put work on one item on that item_

Work that reads only one item is that item's public, tested behaviour, not a private method of the root.

### _Keep a value in one file_

A value keeps its private methods in its own file, below the public ones that use them.
Only aggregate roots are split into partial files.

### _Let each kind define itself_

When a factory has one method per kind, each method builds its whole object, null fields stated.
A parameterised assembler shared by the kinds is not used.

### _Prefer one total rule to flavours of it_

When an operation seems to need two variants, find the one rule that holds for every case.

DO:

```csharp
public ZonedRange Rederive(string tzdbVersion)
```

DON'T:

```csharp
public ZonedRange RederiveKeepingLocalEnd(string tzdbVersion)
public Outcome<ZonedRange> RederiveKeepingDuration(string tzdbVersion)
```

### _Name the empty values_

A value's unset, zero or empty instance is a `static readonly` field in screaming snake case.

```csharp
public static readonly PatrolWindow UNSET = new() { ... };
```

### _Order an enum from its foundation_

`UNSET` comes first, then `UNKNOWN`, then the specific values.
`UNSET` means we failed to establish it, `UNKNOWN` means nobody knows, and `null` means it does not apply.

## Vocabulary

### _Use one word per concept_

A concept has one word across the domain, the database and the docs.
A word another aggregate uses for something else is not reused, and a word another layer owns is not taken (`Request` belongs to commands and HTTP).
A concept another service publishes keeps that service's name in our code, `Request` included.

### _Name a user by the record's verb_

A user who plays a part on a record is named by the record's verb: `AssignedTo`, `IntendedFor`, `OwnedBy`.
`UserId` is only for a record that exists once per user.

### _Trust an identifier_

The domain never guards against an empty identifier, as an empty id is still an id.
Whether a user or aggregate exists is the application's question.

### _Name a parameter by its role_

DO:

```csharp
GetFreeTime(IReadOnlyCollection<Patrol> overlappingPatrols, Ranged<Instant> range)
```

DON'T:

```csharp
GetFreeTime(IReadOnlyCollection<Patrol> patrols, Ranged<Instant> range)
```

### _Model a varying concept, not a flag_

A concept that varies gets its own model once the core is settled, never a flag on another record.

## Outcomes and failures

### _Answer an expected outcome without failing_

When a caller would converge, the behaviour succeeds with no event.
When a caller must decide before acting, the domain offers a question (`CanEnd`, `HasEnded`).

### _Code every refusal_

Every refusal carries a stable failure code, published as a constant in `<Aggregate>FailureCodes` in snake case.
A broken precondition between the inputs is not a refusal; it is a plain failure.
A caller that must tell refusals apart matches a code, never a category alone.

```csharp
public static class PatrolFailureCodes
{
    public const string PATROL_ENDED = "patrol_ended";
}
```

### _Type a failure only when the caller acts on it_

Validation, not found, forbidden and conflict are typed.
Everything else, such as our own broken precondition, is a plain `Outcome.Fail("…")`.

### _Write a failure message for its reader_

A typed failure's message tells the person what is wrong with their request, using values they chose or can see, never ids or enum names.
A plain failure's message keeps the ids a developer needs.
Square brackets around values belong in log templates only.

DO:

```csharp
return Outcome.Fail($"Patrol {Id} has no stop {parameters.StopId}.");
Log.Warning("Patrol [{patrol}] skipped stop [{stop}].", Id, stop.Id);
```

DON'T:

```csharp
return Outcome.Fail($"Patrol [{Id}] has no stop [{parameters.StopId}].");
```

### _Return outcomes, never chain them_

A step that can fail returns `Outcome` or `Outcome<T>`.
A step with more work after it is checked with an early return.
A method's last step returns its outcome as it stands: `return Apply(...)`, or `Match` when the method returns what it made.
No step that can fail runs inside another step's lambda, and exceptions are not thrown for a caller's input.

DO:

```csharp
var applied = patrol.Apply(new PatrolStarted() { ... });
return applied.Match(
    onSuccess: () => Outcome.Ok(patrol),
    onFailures: Outcome.Fail<Patrol>);
```

DON'T:

```csharp
var applied = patrol.Apply(new PatrolStarted() { ... });
if (applied.HasFailed)
{
    return Outcome.Fail<Patrol>(applied.Failures);
}

return Outcome.Ok(patrol);
```

## Reading shape

### _Reshape the model when the logic grows hard_

Every edge case is handled.
When handling one needs stacked conditions, extracted flags or helpers to traverse, the model is missing a concept: name it and reshape so the case falls out plainly.

### _Name a fact read in more than one place_

A fact the code works out in more than one place has one name, on the type that owns its data.
A root method reads as a short sequence of named calls.

### _Use LINQ for one step_

LINQ projects or filters in one step.
A walk that decides, skips or carries state is a `foreach` with named locals.

DO:

```csharp
var stops = new List<PatrolStop>();
foreach (var stated in parameters.Stops)
{
    if (stated.Units <= 0)
    {
        continue;
    }
    var stop = TryGetStop(stated.Id, out var held)
            ? held.Restate(stated)
            : PatrolStop.For(stated);
    stops.Add(stop);
}
```

DON'T:

```csharp
var stops = parameters.Stops.Where(stated => stated.Units > 0).Select(stated => TryGetStop(stated.Id, out var held) ? held.Restate(stated) : null).OfType<PatrolStop>().ToList();
```

### _Choose into a named local, then call once_

When branches differ only in a value, a ternary chooses the value into a named local and the shared call happens once.
`continue` and early returns are for a path that does something else.

### _Choose in one expression, never null then assign_

DO:

```csharp
var visit = TryGetStop(stopId, out var held) ? held.Visit(parameters.At) : null;
if (visit is { HasFailed: true })
{
    return Outcome.Fail(visit.Failures);
}
```

DON'T:

```csharp
Outcome<PatrolStop>? visit = null;
if (TryGetStop(stopId, out var held))
{
    visit = held.Visit(parameters.At);
}
```

### _Let the work answer the question_

A pre-check stored in a flag and used far below usually means the work itself can decide.

### _Keep guards flat_

Each guard reads alone, top to bottom, with the locals above them.
A repeated condition in a run of guards is not nested to tidy it.

### _Guard the whole invalid range_

DO:

```csharp
if (stops.Count <= 0)
```

DON'T:

```csharp
if (stops.Count == 0)
```

### _Name the value before returning it_

A method assigns its result to a named local before `return`, so it can be inspected while debugging.
An outcome from `Apply` or `Match` is returned as it stands.
A nullable says "none yet", never a sentinel such as `Instant.MaxValue`.

### _Comment only what the code cannot say_

A domain move carries no comment: the guard, the failure message and the spec name hold the rule.
A comment stays only for a reason the code cannot hold, such as why a move that looks wrong is right.
