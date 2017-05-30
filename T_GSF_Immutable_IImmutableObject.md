# IImmutableObject Interface
 

Represents an object that can be configured as read only and thus made immutable.

**Namespace:**&nbsp;<a href="N_GSF_Immutable">GSF.Immutable</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IImmutableObject : <a href="http://msdn2.microsoft.com/en-us/library/hdf3zaf2" target="_blank">ICloneable</a>
```

**VB**<br />
``` VB
Public Interface IImmutableObject
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/hdf3zaf2" target="_blank">ICloneable</a>
```

**C++**<br />
``` C++
public interface class IImmutableObject : <a href="http://msdn2.microsoft.com/en-us/library/hdf3zaf2" target="_blank">ICloneable</a>
```

**F#**<br />
``` F#
type IImmutableObject =  
    interface
        interface <a href="http://msdn2.microsoft.com/en-us/library/hdf3zaf2" target="_blank">ICloneable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Immutable.IImmutableObject = function();
GSF.Immutable.IImmutableObject.createInterface('GSF.Immutable.IImmutableObject');
```

The IImmutableObject type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Immutable_IImmutableObject_IsReadOnly">IsReadOnly</a></td><td>
Get/Sets if a class is readonly. Once it has been set as readonly, it is immutable and must be cloned to me modified.</td></tr></table>&nbsp;
<a href="#iimmutableobject-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9a2kzf4y" target="_blank">Clone</a></td><td>
Creates a new object that is a copy of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hdf3zaf2" target="_blank">ICloneable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Immutable_IImmutableObject_CloneEditable">CloneEditable</a></td><td>
Makes a clone of this object and allows it to be edited.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Immutable_IImmutableObject_CloneReadonly">CloneReadonly</a></td><td>
Makes a readonly clone of this object. Returns the same object if it is already marked as readonly.</td></tr></table>&nbsp;
<a href="#iimmutableobject-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Immutable">GSF.Immutable Namespace</a><br />