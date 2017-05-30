# Outage.MergeOverlapping Method 
 

Merges all consecutive groups of overlapping ranges in a collection and returns the resulting collection of outages.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_IO_Outage">Outage</a>> MergeOverlapping(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_IO_Outage">Outage</a>> outages
)
```

**VB**<br />
``` VB
Public Shared Function MergeOverlapping ( 
	outages As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_IO_Outage">Outage</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_IO_Outage">Outage</a>)
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_IO_Outage">Outage</a>^>^ MergeOverlapping(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_IO_Outage">Outage</a>^>^ outages
)
```

**F#**<br />
``` F#
static member MergeOverlapping : 
        outages : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_IO_Outage">Outage</a>> -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_IO_Outage">Outage</a>> 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.Outage.MergeOverlapping = function(outages);
```


#### Parameters
&nbsp;<dl><dt>outages</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_IO_Outage">Outage</a>)<br />The collection of outages.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_IO_Outage">Outage</a>)<br />The collection of merged outages.

## Remarks
This method does not preserve the order of the source collection.

## See Also


#### Reference
<a href="T_GSF_IO_Outage">Outage Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />