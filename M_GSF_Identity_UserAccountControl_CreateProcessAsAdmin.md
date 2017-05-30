# UserAccountControl.CreateProcessAsAdmin Method 
 

Creates a process under the elevated token, regardless of UAC settings or the manifest associated with that process.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a> CreateProcessAsAdmin(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fileName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> arguments = ""
)
```

**VB**<br />
``` VB
Public Shared Function CreateProcessAsAdmin ( 
	fileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional arguments As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = ""
) As <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a>^ CreateProcessAsAdmin(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fileName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ arguments = L""
)
```

**F#**<br />
``` F#
static member CreateProcessAsAdmin : 
        fileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?arguments : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _arguments = defaultArg arguments ""
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserAccountControl.CreateProcessAsAdmin = function(fileName, arguments);
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the executable file.</dd><dt>arguments (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The command-line arguments to pass to the process.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a> object representing the newly created process.

## See Also


#### Reference
<a href="T_GSF_Identity_UserAccountControl">UserAccountControl Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />