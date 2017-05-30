# MeasurementKey Methods
 

The <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_CreateOrUpdate">CreateOrUpdate(Guid, String)</a></td><td>
Constructs a new <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> given the specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_CreateOrUpdate_1">CreateOrUpdate(Guid, String, UInt32)</a></td><td>
Constructs a new <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> given the specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_EstablishDefaultCache">EstablishDefaultCache</a></td><td>
Establish default <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> cache.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_LookUpBySignalID">LookUpBySignalID</a></td><td>
Looks up the measurement key associated with the given signal ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_LookUpBySource">LookUpBySource</a></td><td>
Looks up the measurement key associated with the given source and ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_LookUpOrCreate_2">LookUpOrCreate(String)</a></td><td>
Performs a lookup by source and, failing that, attempts to create the key using a newly generated signal ID and the parsed source and ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_LookUpOrCreate">LookUpOrCreate(Guid, String)</a></td><td>
Performs a lookup by signal ID and, failing that, attempts to create the key using the given signal ID and the parsed source, and ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_LookUpOrCreate_3">LookUpOrCreate(String, UInt32)</a></td><td>
Performs a lookup by source and, failing that, attempts to create the key using a newly generated signal ID and the given source and ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_LookUpOrCreate_1">LookUpOrCreate(Guid, String, UInt32)</a></td><td>
Performs a lookup by signal ID and, failing that, attempts to create the key using the given signal ID, source, and ID.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_Parse">Parse</a></td><td>
Converts the string representation of a <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> into its value equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_SetMeasurementMetadata">SetMeasurementMetadata</a></td><td>
Updates the values of the <a href="P_GSF_TimeSeries_MeasurementKey_Metadata">Metadata</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_TryCreateOrUpdate">TryCreateOrUpdate(Guid, String, MeasurementKey)</a></td><td>
Constructs a new <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> given the specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_TryCreateOrUpdate_1">TryCreateOrUpdate(Guid, String, UInt32, MeasurementKey)</a></td><td>
Constructs a new <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> given the specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_MeasurementKey_TryParse">TryParse</a></td><td>
Attempts to convert the string representation of a <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> into its value equivalent.</td></tr></table>&nbsp;
<a href="#measurementkey-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#measurementkey-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />