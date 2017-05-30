# EncryptSettingAttribute.PrivateKey Property 
 

Gets or sets optional encryption key that will be used on a setting for added security.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> PrivateKey { get; set; }
```

**VB**<br />
``` VB
Public Property PrivateKey As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ PrivateKey {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
member PrivateKey : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_PrivateKey();
function set_PrivateKey(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
This key is not the actual key used for encryption, it is used for hash lookup of the actual AES key. If this key is not specified, the property name will be used for the hash lookup.

## See Also


#### Reference
<a href="T_GSF_Configuration_EncryptSettingAttribute">EncryptSettingAttribute Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />