# IDirectoryBrowserOperations.IsLogicalDrive Method 
 

Determines if the specified *path* is a logical drive, e.g., C:\.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model_HubOperations">GSF.Web.Model.HubOperations</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsLogicalDrive(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> path
)
```

**VB**<br />
``` VB
Function IsLogicalDrive ( 
	path As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsLogicalDrive(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ path
)
```

**F#**<br />
``` F#
abstract IsLogicalDrive : 
        path : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function IsLogicalDrive(path);
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Path to test.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the specified *path* is a logical drive; otherwise, `false`.

## See Also


#### Reference
<a href="T_GSF_Web_Model_HubOperations_IDirectoryBrowserOperations">IDirectoryBrowserOperations Interface</a><br /><a href="N_GSF_Web_Model_HubOperations">GSF.Web.Model.HubOperations Namespace</a><br />