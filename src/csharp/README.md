# C\#

_A mostly reasonable approach to C#._

1. [Basic Rules](#basic-rules)
2. [Formatting](#formatting)
3. [Naming](#naming)
4. [Web APIs](#web-apis)
5. [Databases](#databases)

> __TIP:__ Use the [.editorconfig](.editorconfig) file to maintain consistency

## Basic Rules

### _Prefer `var` keyword_

Use `var` to avoid redundant reputation of type names and simplify generic code.

DO:

```csharp
var age = GetAge();
```

DON'T:

```csharp
int age = GetAge();
```

### _Avoid comments_

Use comments sparingly and only when there is unusual behaviour that needs explanation; focus on the why and what of a code block and not the how.

Avoid line-by-line commentary; code should be self-documenting and easy for other developers to understand. Comments simply get in the way of reading code, add an unnecessary overhead during refactoring, and very easily fall out-of-date.

### _Brace every type declaration_

A type declaration always has a brace body, and an empty one is written on two lines.
Constructors are written out below the properties, never as primary constructors.

DO:

```csharp
public sealed record EndPatrolResult
{ }
```

DON'T:

```csharp
public sealed record EndPatrolResult;
public sealed record PatrolStop(string Name);
```

## Formatting

### _Structure_

```csharp
internal class Worker
{
    private readonly IDependency _dependency;
    private int _counter;

    public bool SomeProperty { get; init; }

    public Worker(IDependency dependency)
    {
        _dependency = dependency;
        _counter = 0;
    }

    public void DoSomething()
    {
        _counter++;
        DoSomethingElse();
    }

    private void DoSomethingElse()
    {
        _dependency.SomethingElse();
        Log.Information("Counter is set to {counter}", _counter);
    }
}
```

1. Private fields
1. Public properties
1. Constructors
1. Public methods
1. Private methods

### _Prefer spaces for indentation_

### _Prefer an indent size of 4_

### _Keep a string whole_

Wrap a line past 150 characters at its arguments, and leave a string that runs past the limit on one line.

DO:

```csharp
Log.Error(
    "Batmobile [{batmobile}] was reported [{status}] at revision [{revision}], which contradicts its last patrol; keeping its last patrol and recording the revision.",
    batmobile.Id,
    report.Status,
    report.Revision);
```

DON'T:

```csharp
Log.Error("Batmobile [{batmobile}] was reported [{status}] at revision [{revision}], "
          + "which contradicts its last patrol; keeping its last patrol and recording the revision.",
    batmobile.Id,
    report.Status,
    report.Revision);
```

### _Prefer one class per file_

For simplicity and code navigation only define one class per file.

An exception to this is the expansion into generics.

DO:

```csharp
// Result.cs
namespace Helpers
{
    internal class Result
    { }

    internal class Result<TData> : Result
    { }
}
```

DON'T:

```csharp
// Result.cs
namespace Helpers
{
    internal class Result
    { }

    internal class Result<TData> : Result
    { }

    internal class ResultError
    { }

    internal class Retry
    { }
}
```

### _Avoid unused using directives_

Remove any unused using statements from the top of each file.

### _Prefer using directives to be placed oustide of the namespace_

DO:

```csharp
using System;

namespace Foo
{
    internal class Bar
    { }
}
```

DON'T:

```csharp
namespace Foo
{
    using System;

    internal class Bar
    { }
}
```

### _Prefer to sort using directives first by system then alphabetically_

```csharp
using System;
using System.Threading.Tasks;
using Bar;
using Foo;
using Foo.Baz;
```

### _Avoid using aliases_

Where two types share a name, qualify the one that clashes at the point of use.

DO:

```csharp
using com.batmobile.v1;

namespace Batmobile.Infrastructure.Kafka;

internal static class GadgetMappings
{
    public static Domain.Gadgets.Gadget ToGadget(this Gadget gadget)
    {
        return Domain.Gadgets.Gadget.FromValue(gadget.name);
    }
}
```

DON'T:

```csharp
using com.batmobile.v1;
using DomainGadget = Batmobile.Domain.Gadgets.Gadget;

namespace Batmobile.Infrastructure.Kafka;

internal static class GadgetMappings
{
    public static DomainGadget ToGadget(this Gadget gadget)
    {
        return DomainGadget.FromValue(gadget.name);
    }
}
```

## Naming

### _Casing_

#### _File - Pascal case_

```txt
MyFile.cs
```

#### _Class - Pascal case_

```csharp
public class MyClass {...}
```

#### _Method - Pascal case_

```csharp
public class Foo
{
  public void MyMethod() {...}
}
```

#### _Property - Pascal case_

```csharp
public class Foo
{
  public int MyProperty { get; set; }
}
```

#### _Field - Lower camel case with leading underscore_

```csharp
public class Foo
{
  private int _myField;
}
```

#### _Parameter - Lower camel case_

```csharp
public void Foo(int myParameter) {...}
```

#### _Variable - Lower camel case_

```csharp
public void Foo()
{
  var myVariable = 413;
}
```

#### _Constants - Screaming snake case_

```csharp
public class Foo
{
  private const string MY_CONSTANT = "*screams*";
}
```

### _Avoid Hungarian Notation_

The compiler and IDE can provide type information, prefixing this information is redundant and gets in the way of reading the code.

DO:

```csharp
var username = "batman";
```

DON'T:

```csharp
var strUsername = "batman";
```

### _Name time values by what they are_

A time value's name says which kind of time it holds, and keeps that name from the contract to the database.

| Kind | Name | Example |
| --- | --- | --- |
| A moment | ends in `At` | `CreatedAt`, `StartAt`, `ExpiresAt` |
| The moment an operation takes effect | `At`, beside the `by` who acts | `Confirm(by: authority, at: now)` |
| A revision, a point in a record's history | ends in `Revision` | `PatrolRevision`, `AppliedRevision` |
| A wall-clock value, read in a time zone | the moment's name prefixed with `Local` | `LocalDate`, `LocalStartAt` |
| A time zone | `TimeZone`, an IANA name | `"Europe/London"` |
| A length as a number | ends in `In` and its unit | `GranularityInMinutes` |
| A length as a `Duration` or `TimeSpan` | what it measures, no unit | `Retention` |
| The bounds of an inclusive range | ends in `From` and `To` | `StartFrom`, `LocalDateTo` |
| A strict bound | ends in `After` or `Before` | `EndAfter` |

```csharp
public sealed record PatrolResponse
{
  public required DateTimeOffset StartAt { get; init; }
  public required TimeOnly LocalStartAt { get; init; }
  public required string TimeZone { get; init; }
  public required int LengthInMinutes { get; init; }
}
```

A time value type names its own parts by their role, as the type already says what the time is: a range's `From` and `To`, a zoned moment's `Local` and `Instant`. A shared library keeps the vocabulary of the protocol it wraps, such as an outbox entry's `NotBefore`.

`Local` is not Hungarian notation: a moment and its wall-clock reading are two values that often sit side by side, and the prefix tells them apart where a JSON client sees only strings.

### _Name a factory by what it does_

A factory that reads text into a value is `Parse`, and one that assembles a value from typed parts is `Create`.
Either returns an `Outcome` when its input can be refused, carrying each refusal and its code, as NodaTime's patterns return a `ParseResult`.
A value rebuilt from what we stored is built by `FromValue`, which trusts its input and returns the value itself.
A `Parse` that returns the value itself throws, and belongs only to a type that implements .NET's `IParsable` so a framework can bind it.
A `Try` method never throws: it returns a `bool`, with anything it finds in an `out` parameter.

DO:

```csharp
public static Outcome<PatrolRoute> Parse(string? route)
public static Outcome<PatrolWindow> Create(LocalTime localStartAt, Period length)
public static PatrolRoute FromValue(string route)
```

DON'T:

```csharp
public static Outcome<PatrolWindow> Parse(LocalTime localStartAt, Period length)
public static PatrolRoute TryParse(string? route)
```

### _Prefer to match class name and file name_

For simplicity and code navigation keep the class name and the file name the same.

### _Prefer to match namespace to the folder structure_

For simplicity and code navigation keep the namespace declaration consistent to the folder structure.

## Web APIs

### _Describe an endpoint by what it does_

An endpoint's `SUMMARY` is its short name, passed to `WithSummary`.
Its `DESCRIPTION` is one sentence in the present tense with no subject, passed to `WithDescription`.
The sentence names the operation and its resource in the API's own nouns: `Retrieves` one, `Lists` many, and `Creates`, `Updates` or `Destroys` one.
Any other operation names itself by its own verb, such as `Opens`, `Refunds` or `Archives`, and never by one of those five.
An endpoint under `me` names its user as the authenticated user.
The sentence holds no conditions, fields, defaults or workings, so it stays true until the operation itself changes.

DO:

```csharp
public const string SUMMARY = "Get my patrol summaries";
public const string DESCRIPTION = "Lists the authenticated user's patrols across all cities.";

public const string SUMMARY = "Dispatch my patrol";
public const string DESCRIPTION = "Dispatches one of the authenticated user's patrols.";
```

DON'T:

```csharp
public const string DISPLAY_NAME = "Get my patrol summaries";
public const string DESCRIPTION = "Retrieves the patrols I planned with Alfred, newest first, with their routes and costs.";

public const string SUMMARY = "Dispatch my patrol";
public const string DESCRIPTION = "Updates one of the authenticated user's patrols to dispatched.";
```

### _Describe an API by its responsibility_

An API's document description is one sentence, in the form `<Name> API: <responsibility>.`, and never lists its resources or endpoints.

DO:

```csharp
public const string DESCRIPTION = "Patrols API: plans patrols and records who answered each alert.";
```

DON'T:

```csharp
public const string DESCRIPTION = "Patrols API: my patrols, routes and alerts, and a city's watch rota.";
```

### _Keep parameter models to data_

A parameters or body type holds what the caller sent, and a mapping extension turns it into the application's types.

DO:

```csharp
internal static class GetPatrolsParametersMappings
{
    public static PatrolArea? ToPatrolArea(this GetPatrolsParameters parameters)
    {
        return parameters.District is null ? null : PatrolArea.FromValue(parameters.District);
    }
}
```

DON'T:

```csharp
internal sealed record GetPatrolsParameters
{
    public string? District { get; init; }

    public PatrolArea? GetPatrolArea()
    {
        return District is null ? null : PatrolArea.FromValue(District);
    }
}
```

## Databases

### _Reference a database only when a query needs it_

`Infrastructure.EF` references a database's own package only when one of its queries uses a feature that package provides.
Every other database concern stays in the project named after the database, such as `Infrastructure.EF.Postgres`.

### _Search words through a search table_

Text people search by word has a table of its own, one row per item found, holding its text ready to match.
A read repository joins that table through `Search(searchTerm)`, and never matches words against the item's own columns.

### _Store a normalised column only for a query that reads it_

A column holding a normalised copy of another exists only while a query filters or sorts by it.

### _Give a paged list its own summary_

A paged list returns a `PatrolSummary` holding only what a row needs, never a whole snapshot.
`FetchPagedSummariesAsync` sits beside `FetchSingleAsync` in the same read repository and shares its filter.
It reads the page's rows in one query, which also works out any count or latest status.
A list has its own read repository and filter only when it asks a different question, such as the patrols still ahead.
