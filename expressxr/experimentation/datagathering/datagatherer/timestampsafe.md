# DataGatherer.timestampSafe

Field in [DataGatherer](./expressxr.experimentation.datagathering.datagatherer.md)

## Summary


Format for a safe timestamp with a underscore separating date and time.


```csharp
public static readonly string timestampSafe = DateTimeOffset.Now.ToString("yyyy-MM-dd_HH-mm-ss");
```

