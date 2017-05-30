# Time.ToString Method 
 

Converts the <a href="T_GSF_Units_Time">Time</a> value into a textual representation of years, days, hours, minutes and seconds.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToString()
```

**VB**<br />
``` VB
Public Overrides Function ToString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToString() override
```

**F#**<br />
``` F#
abstract ToString : unit -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
override ToString : unit -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function ToString();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of the value of this instance, consisting of the number of years, days, hours, minutes and seconds represented by this value.

## Remarks
Note that this ToString overload will not display fractional seconds. To allow display of fractional seconds, or completely remove second resolution from the textual representation, use the <a href="M_GSF_Units_Time_ToString_2">ToString(Int32, Double)</a> overload instead.

## See Also


#### Reference
<a href="T_GSF_Units_Time">Time Structure</a><br /><a href="Overload_GSF_Units_Time_ToString">ToString Overload</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />