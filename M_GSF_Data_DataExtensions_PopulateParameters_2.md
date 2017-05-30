# DataExtensions.PopulateParameters Method (OleDbCommand, Object, Object[])
 

Takes the <a href="http://msdn2.microsoft.com/en-us/library/h37f2yxh" target="_blank">OleDbCommand</a> object and populates it with the given parameters.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void PopulateParameters(
	this <a href="http://msdn2.microsoft.com/en-us/library/h37f2yxh" target="_blank">OleDbCommand</a> command,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> parameter1,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] parameters
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub PopulateParameters ( 
	command As <a href="http://msdn2.microsoft.com/en-us/library/h37f2yxh" target="_blank">OleDbCommand</a>,
	parameter1 As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	ParamArray parameters As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void PopulateParameters(
	<a href="http://msdn2.microsoft.com/en-us/library/h37f2yxh" target="_blank">OleDbCommand</a>^ command, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ parameter1, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ parameters
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member PopulateParameters : 
        command : <a href="http://msdn2.microsoft.com/en-us/library/h37f2yxh" target="_blank">OleDbCommand</a> * 
        parameter1 : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        parameters : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.DataExtensions.PopulateParameters = function(command, parameter1, ... parameters);
```


#### Parameters
&nbsp;<dl><dt>command</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/h37f2yxh" target="_blank">System.Data.OleDb.OleDbCommand</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/h37f2yxh" target="_blank">OleDbCommand</a> whose parameters are to be populated.</dd><dt>parameter1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The first parameter value to populate the <a href="http://msdn2.microsoft.com/en-us/library/h37f2yxh" target="_blank">OleDbCommand</a> parameters with.</dd><dt>parameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The remaining parameter values to populate the <a href="http://msdn2.microsoft.com/en-us/library/h37f2yxh" target="_blank">OleDbCommand</a> parameters with.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/h37f2yxh" target="_blank">OleDbCommand</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Data_DataExtensions">DataExtensions Class</a><br /><a href="Overload_GSF_Data_DataExtensions_PopulateParameters">PopulateParameters Overload</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />