---
uid: Codebelt.Unitify.PrefixUnitExtensions
---

## Examples

Convert a prefixed unit to its base value, its base unit, or another prefix scale. A `PrefixUnit` is created from a base value (here 1,500 W and 1,610,612,736 bytes) and presented with the chosen prefix, so `Value` holds the prefixed amount. `ToPrefixValue()` returns that prefixed amount and `ToBaseValue()` recovers the base value. `ToMetricPrefixTable()` applies to every unit, while `ToDataPrefixTable()` applies only to the data units bit, byte and bit per second.

```csharp
using System;
using System.Globalization;
using Codebelt.Unitify;

namespace Unitify.Samples;

public class PrefixUnitExtensionsExample
{
    public static void Main()
    {
        // 1,500 watts (base value) presented with the kilo prefix
        var power = new PrefixUnit(Unit.Watt, 1500, DecimalPrefix.Kilo);

        Console.WriteLine($"Power: {power}");                                                            // 1.5 kW
        Console.WriteLine($"Base value: {power.ToBaseValue().ToString(CultureInfo.InvariantCulture)}"); // 1500
        Console.WriteLine($"Prefix value: {power.ToPrefixValue().ToString(CultureInfo.InvariantCulture)}"); // 1.5
        Console.WriteLine($"Base unit: {power.ToBaseUnit()}");                                           // 1,500 W
        Console.WriteLine($"As megawatts: {power.ToMetricPrefixTable().MegaOrDefault()}");               // 0.0015 MW

        // 1,610,612,736 bytes (base value) presented with the gibi prefix
        var download = new PrefixUnit(Unit.Byte, 1610612736, BinaryPrefix.Gibi);

        Console.WriteLine($"Download: {download}");                                                      // 1.5 GiB
        Console.WriteLine($"Best fit: {download.ToPrefixString()}");                                     // 1.5 GiB
        Console.WriteLine($"As mebibytes: {download.ToDataPrefixTable().MebiOrDefault()}");              // 1,536 MiB
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="d787ef09ce494ef804098da8"><a href="~/run-actions/d787ef09ce494ef804098da8/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/d787ef09ce494ef804098da8/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
