# Trackable(*T*) Constructor (String, *T*, Boolean)
 

Creates a new instance of the <a href="T_GSF_Trackable_1">Trackable(T)</a> class.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Trackable(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> propertyName,
	T initialValue = null,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> autoTrack = false
)
```

**VB**<br />
``` VB
Public Sub New ( 
	propertyName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional initialValue As T = Nothing,
	Optional autoTrack As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
Trackable(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ propertyName, 
	T initialValue = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> autoTrack = false
)
```

**F#**<br />
``` F#
new : 
        propertyName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?initialValue : 'T * 
        ?autoTrack : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _initialValue = defaultArg initialValue null
        let _autoTrack = defaultArg autoTrack false
*)
-> Trackable
```

**JavaScript**<br />
``` JavaScript
GSF.Trackable = function(propertyName, initialValue, autoTrack);
```


#### Parameters
&nbsp;<dl><dt>propertyName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the property being tracked.</dd><dt>initialValue (Optional)</dt><dd>Type: <a href="T_GSF_Trackable_1">*T*</a><br />The initial value of the property.</dd><dt>autoTrack (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines the behavior of the setter for the <a href="P_GSF_Trackable_1_CurrentValue">CurrentValue</a> property. Set to false to track only the original and current values.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Trackable_1">Trackable(T) Class</a><br /><a href="Overload_GSF_Trackable_1__ctor">Trackable(T) Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />