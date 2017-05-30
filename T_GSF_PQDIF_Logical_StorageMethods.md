# StorageMethods Enumeration
 

Defines flags that determine the how the data is stored in a series instance.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum StorageMethods
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration StorageMethods
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class StorageMethods
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type StorageMethods
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.StorageMethods = function();
GSF.PQDIF.Logical.StorageMethods.createEnum('GSF.PQDIF.Logical.StorageMethods', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PQDIF.Logical.StorageMethods.Values">**Values**</td><td>1</td><td>Straight array of data points.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.StorageMethods.Scaled">**Scaled**</td><td>2</td><td>Data values are scaled.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.StorageMethods.Increment">**Increment**</td><td>4</td><td>Start, count, and increment are stored and the series is recreated from those values.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />