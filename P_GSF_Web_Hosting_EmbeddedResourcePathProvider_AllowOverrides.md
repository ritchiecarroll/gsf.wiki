# EmbeddedResourcePathProvider.AllowOverrides Property 
 

Gets a value indicating if embedded files can be overridden.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AllowOverrides { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property AllowOverrides As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AllowOverrides {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
abstract AllowOverrides : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override AllowOverrides : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_AllowOverrides();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` (`True` in Visual Basic) if embedded files can be overridden by other files (e.g., if filesystem files override embedded files); `false` (`False` in Visual Basic) if not. Defaults to `false` (`False` in Visual Basic).

## Remarks

This property uses the <a href="http://msdn2.microsoft.com/en-us/library/ms134274" target="_blank">AppSettings</a> key <a href="F_GSF_Web_Hosting_EmbeddedResourcePathProvider_ConfigKeyAllowOverrides">ConfigKeyAllowOverrides</a> to determine if overrides are allowed. If the key is present, it is parsed to a <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> and that value is returned. If the key is not present or if any error occurs during the parsing, `false` (`False` in Visual Basic) is returned.


## See Also


#### Reference
<a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">EmbeddedResourcePathProvider Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">GSF.Web.Hosting.EmbeddedResourcePathProvider</a><br />