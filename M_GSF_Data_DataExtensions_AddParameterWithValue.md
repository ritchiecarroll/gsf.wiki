# DataExtensions.AddParameterWithValue Method 
 

Creates and adds an <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a> to the <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> object with the specified *value*.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void AddParameterWithValue(
	this <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> command,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/7x5e8bsf" target="_blank">ParameterDirection</a> direction = <a href="http://msdn2.microsoft.com/en-us/library/7x5e8bsf" target="_blank">ParameterDirection</a>.Input
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub AddParameterWithValue ( 
	command As <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a>,
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	Optional direction As <a href="http://msdn2.microsoft.com/en-us/library/7x5e8bsf" target="_blank">ParameterDirection</a> = <a href="http://msdn2.microsoft.com/en-us/library/7x5e8bsf" target="_blank">ParameterDirection</a>.Input
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void AddParameterWithValue(
	<a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a>^ command, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ value, 
	<a href="http://msdn2.microsoft.com/en-us/library/7x5e8bsf" target="_blank">ParameterDirection</a> direction = <a href="http://msdn2.microsoft.com/en-us/library/7x5e8bsf" target="_blank">ParameterDirection</a>::Input
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member AddParameterWithValue : 
        command : <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> * 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ?direction : <a href="http://msdn2.microsoft.com/en-us/library/7x5e8bsf" target="_blank">ParameterDirection</a> 
(* Defaults:
        let _direction = defaultArg direction <a href="http://msdn2.microsoft.com/en-us/library/7x5e8bsf" target="_blank">ParameterDirection</a>.Input
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.DataExtensions.AddParameterWithValue = function(command, name, value, direction);
```


#### Parameters
&nbsp;<dl><dt>command</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">System.Data.IDbCommand</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> to which parameter needs to be added.</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a> to be added.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Value of the <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a> to be added.</dd><dt>direction (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7x5e8bsf" target="_blank">System.Data.ParameterDirection</a><br /><a href="http://msdn2.microsoft.com/en-us/library/7x5e8bsf" target="_blank">ParameterDirection</a> for <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a>.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Data_DataExtensions">DataExtensions Class</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />