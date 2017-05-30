# ICommonHeader(*TTypeIdentifier*) Interface
 

Defines the common header of a frame image for a set of parsed types, consisting at least of a type ID.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface ICommonHeader<TTypeIdentifier>

```

**VB**<br />
``` VB
Public Interface ICommonHeader(Of TTypeIdentifier)
```

**C++**<br />
``` C++
generic<typename TTypeIdentifier>
public interface class ICommonHeader
```

**F#**<br />
``` F#
type ICommonHeader<'TTypeIdentifier> =  interface end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TTypeIdentifier</dt><dd>Type of identifier used to distinguish output types.</dd></dl>&nbsp;
The ICommonHeader(TTypeIdentifier) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ICommonHeader_1_State">State</a></td><td>
Gets or sets any additional state information that might be needed for parsing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ICommonHeader_1_TypeID">TypeID</a></td><td>
Gets or sets the identifier used for identifying the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> to be parsed.</td></tr></table>&nbsp;
<a href="#icommonheader(*ttypeidentifier*)-interface">Back to Top</a>

## Remarks
Header implementations can extend this interface as necessary to accomodate protocol specific header images.

## See Also


#### Reference
<a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />