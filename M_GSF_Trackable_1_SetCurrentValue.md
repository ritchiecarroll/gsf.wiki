# Trackable(*T*).SetCurrentValue Method 
 

Sets the current value of the property.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SetCurrentValue(
	T value,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> overwrite
)
```

**VB**<br />
``` VB
Public Sub SetCurrentValue ( 
	value As T,
	overwrite As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
void SetCurrentValue(
	T value, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> overwrite
)
```

**F#**<br />
``` F#
member SetCurrentValue : 
        value : 'T * 
        overwrite : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SetCurrentValue(value, overwrite);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_GSF_Trackable_1">*T*</a><br />The new value of the property.</dd><dt>overwrite</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True to track the change; false to overwrite the previous change. Does not overwrite the original value.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Trackable_1">Trackable(T) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />