# TimeTag.CompareTo Method (TimeTag)
 

Compares this time tag instance to another time tag instance and returns an integer that indicates whether the value of this instance is less than, equal to, or greater than the value of the other time tag.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="T_GSF_Historian_TimeTag">TimeTag</a> other
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	other As <a href="T_GSF_Historian_TimeTag">TimeTag</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ other
) sealed
```

**F#**<br />
``` F#
abstract CompareTo : 
        other : <a href="T_GSF_Historian_TimeTag">TimeTag</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override CompareTo : 
        other : <a href="T_GSF_Historian_TimeTag">TimeTag</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function CompareTo(other);
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_GSF_Historian_TimeTag">GSF.Historian.TimeTag</a><br />A <a href="T_GSF_Historian_TimeTag">TimeTag</a> instance to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A signed number indicating the relative values of this instance and the other value.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## Remarks
Time tags are compared by their value.

## See Also


#### Reference
<a href="T_GSF_Historian_TimeTag">TimeTag Class</a><br /><a href="Overload_GSF_Historian_TimeTag_CompareTo">CompareTo Overload</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />