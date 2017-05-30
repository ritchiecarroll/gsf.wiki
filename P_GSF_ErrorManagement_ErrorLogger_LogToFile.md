# ErrorLogger.LogToFile Property 
 

Gets or sets a boolean value that indicates whether <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information is to be written to the <a href="P_GSF_ErrorManagement_ErrorLogger_ErrorLog">ErrorLog</a>.

**Namespace:**&nbsp;<a href="N_GSF_ErrorManagement">GSF.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(true)]
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> LogToFile { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(true)>
Public Property LogToFile As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(true)]
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> LogToFile {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(true)>]
member LogToFile : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_LogToFile();
function set_LogToFile(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger Class</a><br /><a href="N_GSF_ErrorManagement">GSF.ErrorManagement Namespace</a><br />