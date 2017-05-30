# Time.CompareTo Method (TimeSpan)
 

Compares this instance to a specified <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> and returns an indication of their relative values.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> value
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> value
) sealed
```

**F#**<br />
``` F#
abstract CompareTo : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override CompareTo : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function CompareTo(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A signed number indicating the relative values of this instance and value. Returns less than zero if this instance is less than value, zero if this instance is equal to value, or greater than zero if this instance is greater than value.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## See Also


#### Reference
<a href="T_GSF_Units_Time">Time Structure</a><br /><a href="Overload_GSF_Units_Time_CompareTo">CompareTo Overload</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />