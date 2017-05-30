# NullableWeakReference.Target Property 
 

Gets the object (the target) referenced by the current NullableWeakReference object. Set will only accept null.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> Target { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property Target As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ Target {
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ get () override;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ value) override;
}
```

**F#**<br />
``` F#
abstract Target : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> with get, set
override Target : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Target();
function set_Target(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />null if the object referenced by the current NullableWeakReference object has been garbage collected or cleared; otherwise, a reference to the object referenced by the current NullableWeakReference object.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>If setting this property to anything other than null</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_NullableWeakReference">NullableWeakReference Class</a><br /><a href="N_GSF">GSF Namespace</a><br />