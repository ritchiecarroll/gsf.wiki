# Ticks.CompareTo Method (Int64)
 

Compares this instance to a specified <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> and returns an indication of their relative values.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> value
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> value
) sealed
```

**F#**<br />
``` F#
abstract CompareTo : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override CompareTo : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function CompareTo(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A signed number indicating the relative values of this instance and value. Returns less than zero if this instance is less than value, zero if this instance is equal to value, or greater than zero if this instance is greater than value.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="Overload_GSF_Ticks_CompareTo">CompareTo Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />