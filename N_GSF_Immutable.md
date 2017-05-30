# GSF.Immutable Namespace
 

\[Missing <summary> documentation for "N:GSF.Immutable"\]


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Immutable_ImmutableArray_1">ImmutableArray(T)</a></td><td>
A array that can be modified until <a href="P_GSF_Immutable_ImmutableObjectBase_1_IsReadOnly">IsReadOnly</a> is set to true. Once this occurs, the array itself can no longer be modified. Remember, this does not cause objects contained in this class to be Immutable unless they implement <a href="T_GSF_Immutable_IImmutableObject">IImmutableObject</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Immutable_ImmutableDictionary_2">ImmutableDictionary(TKey, TValue)</a></td><td>
A dictionary that can be modified until <a href="P_GSF_Immutable_ImmutableObjectBase_1_IsReadOnly">IsReadOnly</a> is set to true. Once this occurs, the dictionary itself can no longer be modified. Remember, this does not cause objects contained in this class to be Immutable unless they implement <a href="T_GSF_Immutable_IImmutableObject">IImmutableObject</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Immutable_ImmutableList_1">ImmutableList(T)</a></td><td>
A list that can be modified until <a href="P_GSF_Immutable_ImmutableObjectBase_1_IsReadOnly">IsReadOnly</a> is set to true. Once this occurs, the list itself can no longer be modified. Remember, this does not cause objects contained in this class to be Immutable unless they implement <a href="T_GSF_Immutable_IImmutableObject">IImmutableObject</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Immutable_ImmutableObjectAutoBase_1">ImmutableObjectAutoBase(T)</a></td><td>
Represents an object that can be configured as read only and thus made immutable. This class will automatically clone any field that implements <a href="T_GSF_Immutable_IImmutableObject">IImmutableObject</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Immutable_ImmutableObjectBase_1">ImmutableObjectBase(T)</a></td><td>
Represents an object that can be configured as read only and thus made immutable. The origional contents of this class will not be editable once <a href="P_GSF_Immutable_ImmutableObjectBase_1_IsReadOnly">IsReadOnly</a> is set to true. In order to modify the contest of this object, a clone of the object must be created with <a href="M_GSF_Immutable_ImmutableObjectBase_1_CloneEditable">CloneEditable()</a>.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Immutable_IImmutableObject">IImmutableObject</a></td><td>
Represents an object that can be configured as read only and thus made immutable.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Immutable_IImmutableObject_1">IImmutableObject(T)</a></td><td>
Represents an object that can be configured as read only and thus made immutable. The origional contents of this class will not be editable once <a href="P_GSF_Immutable_IImmutableObject_IsReadOnly">IsReadOnly</a> is set to true. In order to modify the contest of this object, a clone of the object must be created with <a href="M_GSF_Immutable_IImmutableObject_1_CloneEditable">CloneEditable()</a>.</td></tr></table>&nbsp;
