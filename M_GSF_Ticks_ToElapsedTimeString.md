# Ticks.ToElapsedTimeString Method 
 

Converts the <a href="T_GSF_Ticks">Ticks</a> value into a textual representation of years, days, hours, minutes and seconds.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToElapsedTimeString()
```

**VB**<br />
``` VB
Public Function ToElapsedTimeString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToElapsedTimeString()
```

**F#**<br />
``` F#
member ToElapsedTimeString : unit -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function ToElapsedTimeString();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of the value of this instance, consisting of the number of years, days, hours, minutes and seconds represented by this value.

## Remarks
Note that this ToElapsedTimeString overload will not display fractional seconds. To allow display of fractional seconds, or completely remove second resolution from the textual representation, use the <a href="M_GSF_Ticks_ToElapsedTimeString_1">ToElapsedTimeString(Int32, Double)</a> overload instead.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="Overload_GSF_Ticks_ToElapsedTimeString">ToElapsedTimeString Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />