# UseEscapedNameAttribute.UseAnsiQuotes Property 
 

Gets or sets flag that determines if double quotes should be used as the identifier delimiter, per SQL-99 standard, regardless of database type. Defaults to `true` except for MySQL.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseAnsiQuotes { get; set; }
```

**VB**<br />
``` VB
Public Property UseAnsiQuotes As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseAnsiQuotes {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member UseAnsiQuotes : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_UseAnsiQuotes();
function set_UseAnsiQuotes(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
If `true`, ANSI standard double-quotes will be used for escaping the identifier; otherwise, the escaping identifier will be based on the connected database type.

## See Also


#### Reference
<a href="T_GSF_Data_Model_UseEscapedNameAttribute">UseEscapedNameAttribute Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />