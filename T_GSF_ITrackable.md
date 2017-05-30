# ITrackable Interface
 

Represents the change history for a property.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface ITrackable : <a href="http://msdn2.microsoft.com/en-us/library/yxf162xd" target="_blank">IChangeTracking</a>
```

**VB**<br />
``` VB
Public Interface ITrackable
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/yxf162xd" target="_blank">IChangeTracking</a>
```

**C++**<br />
``` C++
public interface class ITrackable : <a href="http://msdn2.microsoft.com/en-us/library/yxf162xd" target="_blank">IChangeTracking</a>
```

**F#**<br />
``` F#
type ITrackable =  
    interface
        interface <a href="http://msdn2.microsoft.com/en-us/library/yxf162xd" target="_blank">IChangeTracking</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ITrackable = function();
GSF.ITrackable.createInterface('GSF.ITrackable');
```

The ITrackable type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ITrackable_CurrentValue">CurrentValue</a></td><td>
Gets the current value after all changes have been applied to the property.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dc40k4t8" target="_blank">IsChanged</a></td><td>
Gets the object's changed status.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/yxf162xd" target="_blank">IChangeTracking</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ITrackable_OriginalValue">OriginalValue</a></td><td>
Gets the original value before the first change was made to the property.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ITrackable_PropertyName">PropertyName</a></td><td>
Gets the name of the property being tracked.</td></tr></table>&nbsp;
<a href="#itrackable-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6bkzb2ty" target="_blank">AcceptChanges</a></td><td>
Resets the object’s state to unchanged by accepting the modifications.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/yxf162xd" target="_blank">IChangeTracking</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ITrackable_Reset">Reset</a></td><td>
Erases all change history and sets the original value back to its initial value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ITrackable_Revert">Revert</a></td><td>
Erases all change history and reverts to the original value before any changes were made.</td></tr></table>&nbsp;
<a href="#itrackable-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />