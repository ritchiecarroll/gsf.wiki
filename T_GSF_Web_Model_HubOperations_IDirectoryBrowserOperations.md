# IDirectoryBrowserOperations Interface
 

Defines an interface for <a href="T_GSF_Web_Model_HubOperations_DirectoryBrowserOperations">DirectoryBrowserOperations</a> to make sure all needed methods are implemented in a hub when using the DirectoryBrowserOperations.cshtml view.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model_HubOperations">GSF.Web.Model.HubOperations</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IDirectoryBrowserOperations
```

**VB**<br />
``` VB
Public Interface IDirectoryBrowserOperations
```

**C++**<br />
``` C++
public interface class IDirectoryBrowserOperations
```

**F#**<br />
``` F#
type IDirectoryBrowserOperations =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Model.HubOperations.IDirectoryBrowserOperations = function();
GSF.Web.Model.HubOperations.IDirectoryBrowserOperations.createInterface('GSF.Web.Model.HubOperations.IDirectoryBrowserOperations');
```

The IDirectoryBrowserOperations type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_HubOperations_IDirectoryBrowserOperations_CombinePath">CombinePath</a></td><td>
Combines the specified *path1* and *path2* strings into a single path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_HubOperations_IDirectoryBrowserOperations_CreatePath">CreatePath</a></td><td>
Creates all directories and subdirectories in the specified *path* unless they already exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_HubOperations_IDirectoryBrowserOperations_IsLogicalDrive">IsLogicalDrive</a></td><td>
Determines if the specified *path* is a logical drive, e.g., C:\.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_HubOperations_IDirectoryBrowserOperations_LoadDirectories">LoadDirectories</a></td><td>
Retrieves list of directories from specified *rootFolder*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_HubOperations_IDirectoryBrowserOperations_ResolvePath">ResolvePath</a></td><td>
Resolves the specified *path* to an absolute full path and expands any environmental variables.</td></tr></table>&nbsp;
<a href="#idirectorybrowseroperations-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Model_HubOperations">GSF.Web.Model.HubOperations Namespace</a><br />