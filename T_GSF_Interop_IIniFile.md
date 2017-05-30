# IIniFile Interface
 

Represents an interface for common INI functions.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IIniFile
```

**VB**<br />
``` VB
Public Interface IIniFile
```

**C++**<br />
``` C++
public interface class IIniFile
```

**F#**<br />
``` F#
type IIniFile =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.Interop.IIniFile = function();
GSF.Interop.IIniFile.createInterface('GSF.Interop.IIniFile');
```

The IIniFile type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Interop_IIniFile_FileName">FileName</a></td><td>
File name of the INI file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Interop_IIniFile_Item">Item(String, String)</a></td><td>
Gets or sets the value of the specified key.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Interop_IIniFile_Item_1">Item(String, String, String)</a></td><td>
Gets the value of the specified key.</td></tr></table>&nbsp;
<a href="#iinifile-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Interop_IIniFile_GetSectionKeys">GetSectionKeys</a></td><td>
Gets an array of keys from the specified section in the INI file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Interop_IIniFile_GetSectionNames">GetSectionNames</a></td><td>
Gets an array of that section names that exist in the INI file.</td></tr></table>&nbsp;
<a href="#iinifile-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Interop">GSF.Interop Namespace</a><br />