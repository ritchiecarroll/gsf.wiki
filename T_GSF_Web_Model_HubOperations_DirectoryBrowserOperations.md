# DirectoryBrowserOperations Class
 

Represents hub based operations for the DirectoryBrowserOperations.cshtml view.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Web.Model.HubOperations.DirectoryBrowserOperations<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Model_HubOperations">GSF.Web.Model.HubOperations</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class DirectoryBrowserOperations
```

**VB**<br />
``` VB
Public NotInheritable Class DirectoryBrowserOperations
```

**C++**<br />
``` C++
public ref class DirectoryBrowserOperations abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type DirectoryBrowserOperations =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Model.HubOperations.DirectoryBrowserOperations = function();

Type.createClass(
	'GSF.Web.Model.HubOperations.DirectoryBrowserOperations');
```

The DirectoryBrowserOperations type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_Model_HubOperations_DirectoryBrowserOperations_CombinePath">CombinePath</a></td><td>
Combines the specified *path1* and *path2* strings into a single path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_Model_HubOperations_DirectoryBrowserOperations_CreatePath">CreatePath</a></td><td>
Creates all directories and subdirectories in the specified *path* unless they already exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_Model_HubOperations_DirectoryBrowserOperations_IsLogicalDrive">IsLogicalDrive</a></td><td>
Determines if the specified *path* is a logical drive, e.g., C:\.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_Model_HubOperations_DirectoryBrowserOperations_LoadDirectories">LoadDirectories</a></td><td>
Retrieves list of directories from specified *rootFolder*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_Model_HubOperations_DirectoryBrowserOperations_ResolvePath">ResolvePath</a></td><td>
Resolves the specified *path* to an absolute full path and expands any environmental variables.</td></tr></table>&nbsp;
<a href="#directorybrowseroperations-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Model_HubOperations">GSF.Web.Model.HubOperations Namespace</a><br />