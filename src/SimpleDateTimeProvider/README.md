# SimpleDateTimeProvider

A tiny abstraction over `DateTime.Now`, `DateTime.Today` and `DateTime.UtcNow`, so your tests decide what time it is instead of the clock on the build server. No dependencies, and it runs anywhere .NET Standard 2.0 does, from .NET Framework 4.6.1 to .NET 10.

## Use it

Ask for `IDateTimeProvider` wherever you'd have reached for `DateTime`:

```csharp
using System;
using SimpleDateTimeProvider;

public class TrialChecker
{
    private readonly IDateTimeProvider dateTimeProvider;

    public TrialChecker(IDateTimeProvider dateTimeProvider)
    {
        this.dateTimeProvider = dateTimeProvider;
    }

    public bool HasEnded(DateTime endsUtc)
    {
        return this.dateTimeProvider.UtcNow >= endsUtc;
    }
}
```

Register the real clock with `services.AddSingleton<IDateTimeProvider, SystemDateTimeProvider>()`, or without a container, `new TrialChecker(new SystemDateTimeProvider())`.

## Test it

Swap in `MockDateTimeProvider`, set the values the test needs, and move the clock on whenever you like:

```csharp
var endsUtc = new DateTime(2024, 2, 29, 0, 0, 0, DateTimeKind.Utc);
var dateTimeProvider = new MockDateTimeProvider { UtcNow = endsUtc.AddSeconds(-1) };
var checker = new TrialChecker(dateTimeProvider);

checker.HasEnded(endsUtc).ShouldBeFalse();

dateTimeProvider.UtcNow = endsUtc;

checker.HasEnded(endsUtc).ShouldBeTrue();
```

Forget to set a value and you get a `MockDateTimeNotSetException` telling you which one, rather than a quiet `01/01/0001`.

## More

The [README on GitHub](https://github.com/stphnwlsh/SimpleDateTimeProvider) has the rest, including how it compares with .NET 8's `TimeProvider`. If it saves you some time, you can [sponsor the work](https://github.com/sponsors/stphnwlsh).
