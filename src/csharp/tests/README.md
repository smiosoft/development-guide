# Tests

_A mostly reasonable approach to C# tests._

1. [Structure](#structure)
2. [Arrange, act, assert](#arrange-act-assert)
3. [What a spec proves](#what-a-spec-proves)

## Structure

### _Mirror the source_

A test project mirrors its source project: the same folders, the same namespaces.
Each type under test has `<Type>Tests.cs`, a partial class holding its substitutes as fields, and one `<Type>Tests.<Method>.cs` per method, nesting `public class <Method> : <Type>Tests`.

```txt
Patrols
|   PatrolTests.cs
|   PatrolTests.Assign.cs
\   PatrolTests.End.cs
```

### _Set test fields in the constructor_

A test class declares its fields without a value, and its constructor sets each one.

DO:

```csharp
public partial class DispatchPatrolCommandHandlerTests
{
    private readonly IPatrolsReadRepository _patrolsReadRepository;

    public DispatchPatrolCommandHandlerTests()
    {
        _patrolsReadRepository = Substitute.For<IPatrolsReadRepository>();
    }
}
```

DON'T:

```csharp
public partial class DispatchPatrolCommandHandlerTests
{
    private readonly IPatrolsReadRepository _patrolsReadRepository = Substitute.For<IPatrolsReadRepository>();
}
```

### _Build data in the test factories_

Test data comes from the `TestHelpers` factories, never from private helpers in a test class.
Each aggregate has a factory of its own, holding its snapshots, parameters and lifecycle helpers.
A factory keeps one way in, and builds its inputs from snapshots.
It calls the system under test only in a lifecycle helper, which walks behaviours and fails loudly when one is refused.
A spec's starting state comes from a snapshot, unless the spec checks a derived value through its lifecycle.
Such a spec arranges through the behaviours it walks, and never discards an outcome one returns.

### _Use the Batman universe for data_

People, places and organisations in test data come from the Batman universe: Bruce Wayne, Alfred Pennyworth, Wayne Enterprises, the Iceberg Lounge.
A search that must match nothing uses `joker`.

### _Keep an empty test project with a placeholder_

A test project with no tests yet holds `<Layer>Tests.cs` with one placeholder test, so the project stays in the build.

```csharp
[Fact]
public void GivenNoDomainTestsYet_WhenTheSuiteRuns_ThenItRunsThisOneTest()
{
    Assert.True(true);
}
```

## Arrange, act, assert

### _End ARRANGE with the system under test_

ARRANGE builds every input, then `var sut` and anything acting on it come last.
The one exception is an input that must contain the system under test itself, which comes after it.

### _Act in one statement on ARRANGE's locals_

ACT is one statement naming only locals and literals; nothing is built inside it.

DO:

```csharp
// ARRANGE
var by = AuthorityTestFactory.ForUser(BRUCE_WAYNE);
var at = DateTimeTestFactory.GetAMondayAsInstant();
var parameters = PatrolTestFactory.GenerateEndParameters(at: at);
var sut = Patrol.FromSnapshot(PatrolTestFactory.GenerateSnapshot(assignedTo: BRUCE_WAYNE));

// ACT
var outcome = sut.End(by, parameters);
```

DON'T:

```csharp
// ACT
var outcome = sut.End(AuthorityTestFactory.ForUser(BRUCE_WAYNE), PatrolTestFactory.GenerateEndParameters(at: DateTimeTestFactory.GetAMondayAsInstant()));
```

### _Run a spec over every value as a theory_

A spec over every value of an enum is a `[Theory]` fed by `[MemberData]` from a factory's `TheoryData`, so ACT calls the method for one value.
The list holds every value the method takes but the zero one, which a spec of its own covers.

```csharp
[Theory]
[MemberData(nameof(PatrolTestFactory.ListDistricts), MemberType = typeof(PatrolTestFactory))]
public void GivenAnyDistrict_WhenInvoked_ThenAssignsAWatchtower(District district)
{
    // ACT
    var watchtower = Watchtowers.For(district);

    // ASSERT
    Assert.NotNull(watchtower);
}
```

### _Name a snapshot beside its aggregate_

```csharp
var patrolSnapshot = PatrolTestFactory.GenerateSnapshot();
var patrol = Patrol.FromSnapshot(patrolSnapshot);
var otherPatrol = Patrol.FromSnapshot(PatrolTestFactory.GenerateSnapshot());
```

### _Assert what happened, not what was captured_

A collaborator's calls are asserted in ASSERT with `Received(1)` or `DidNotReceive()` over `Arg.Is` predicates.
A capture made in ARRANGE is never asserted.
Asserts are not nested, and an expected value is passed as `expected:`.

### _Inject time_

Application specs use `FakeTimeProvider` as a fixture and assert against its time.
Domain specs take their instants from the test factories, and assert timestamps exactly.

## What a spec proves

### _Give each spec one reason to pass_

A spec's inputs leave only the rule it names able to give its answer.
Break the rule in a copy and see the spec fail before claiming it covers the rule.

### _Pin every guard_

Every guard has a spec that fails when the guard is removed.
A refusal's spec asserts its failure code.
A behaviour with wiring checks has a spec that a stranger with mismatched inputs is forbidden.

### _Check a derived value through its lifecycle_

A status, figure or count a caller reads is checked against its whole lifecycle, written from the business's side first: paid, grown, shrunk, released, refunded, booked again, pending, failed and in surplus.
Each scenario no spec pins gets one.
