# Trackable(*T*) Constructor (String, Boolean)
 

Creates a new instance of the <a href="T_GSF_Trackable_1">Trackable(T)</a> class.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Trackable(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> propertyName,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> autoTrack
)
```

**VB**<br />
``` VB
Public Sub New ( 
	propertyName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	autoTrack As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
Trackable(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ propertyName, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> autoTrack
)
```

**F#**<br />
``` F#
new : 
        propertyName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        autoTrack : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> Trackable
```

**JavaScript**<br />
``` JavaScript
GSF.Trackable = function(propertyName, autoTrack);
```


#### Parameters
&nbsp;<dl><dt>propertyName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the property being tracked.</dd><dt>autoTrack</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines the behavior of the setter for the <a href="P_GSF_Trackable_1_CurrentValue">CurrentValue</a> property. Set to false to track only the original and current values.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Trackable_1">Trackable(T) Class</a><br /><a href="Overload_GSF_Trackable_1__ctor">Trackable(T) Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />