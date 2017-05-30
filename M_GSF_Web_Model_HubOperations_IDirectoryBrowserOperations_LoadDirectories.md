# IDirectoryBrowserOperations.LoadDirectories Method 
 

Retrieves list of directories from specified *rootFolder*.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model_HubOperations">GSF.Web.Model.HubOperations</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> LoadDirectories(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> rootFolder,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> showHidden
)
```

**VB**<br />
``` VB
Function LoadDirectories ( 
	rootFolder As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	showHidden As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ LoadDirectories(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ rootFolder, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> showHidden
)
```

**F#**<br />
``` F#
abstract LoadDirectories : 
        rootFolder : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        showHidden : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> 

```

**JavaScript**<br />
``` JavaScript
function LoadDirectories(rootFolder, showHidden);
```


#### Parameters
&nbsp;<dl><dt>rootFolder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Folder to load directories from.</dd><dt>showHidden</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` to show hidden directories; otherwise, `false`.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />List of directories from specified *rootFolder*.

## See Also


#### Reference
<a href="T_GSF_Web_Model_HubOperations_IDirectoryBrowserOperations">IDirectoryBrowserOperations Interface</a><br /><a href="N_GSF_Web_Model_HubOperations">GSF.Web.Model.HubOperations Namespace</a><br />