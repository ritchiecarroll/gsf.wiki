# ImmutableObjectBase(*T*).IsReadOnly Property 
 

Gets/Sets if this class is immutable and thus read only. Once setting to readonly, the class becomes immutable.

**Namespace:**&nbsp;<a href="N_GSF_Immutable">GSF.Immutable</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsReadOnly { get; set; }
```

**VB**<br />
``` VB
Public Property IsReadOnly As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsReadOnly {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract IsReadOnly : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
override IsReadOnly : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_IsReadOnly();
function set_IsReadOnly(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_Immutable_IImmutableObject_IsReadOnly">IImmutableObject.IsReadOnly</a><br />

## See Also


#### Reference
<a href="T_GSF_Immutable_ImmutableObjectBase_1">ImmutableObjectBase(T) Class</a><br /><a href="N_GSF_Immutable">GSF.Immutable Namespace</a><br />