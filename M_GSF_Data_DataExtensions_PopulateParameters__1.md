# DataExtensions.PopulateParameters(*TDbCommand*) Method (*TDbCommand*, Action(*TDbCommand*), Object[])
 

Takes the <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> object and populates it with the given parameters.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void PopulateParameters<TDbCommand>(
	this TDbCommand command,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><TDbCommand> deriveParameters,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] values
)
where TDbCommand : <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub PopulateParameters(Of TDbCommand As <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a>) ( 
	command As TDbCommand,
	deriveParameters As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of TDbCommand),
	values As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TDbCommand>
where TDbCommand : <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a>
static void PopulateParameters(
	TDbCommand command, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><TDbCommand>^ deriveParameters, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ values
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member PopulateParameters : 
        command : 'TDbCommand * 
        deriveParameters : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><'TDbCommand> * 
        values : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> unit  when 'TDbCommand : <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>command</dt><dd>Type: *TDbCommand*<br />The <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> whose parameters are to be populated.</dd><dt>deriveParameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(*TDbCommand*)<br />The DeriveParameters() implementation of the *command* to use to populate parameters.</dd><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The parameter values to populate the <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> parameters with.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TDbCommand</dt><dd>Then <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> type to be used.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Number of <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a> arguments in <a href="http://msdn2.microsoft.com/en-us/library/1ya4ssfc" target="_blank">CommandText</a> of this *command*, identified by '@', do not match number of supplied parameter *values* -or- You have supplied more *values* than parameters listed for the stored procedure.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Data_DataExtensions">DataExtensions Class</a><br /><a href="Overload_GSF_Data_DataExtensions_PopulateParameters">PopulateParameters Overload</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />