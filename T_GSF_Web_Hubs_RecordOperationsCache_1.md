# RecordOperationsCache(*T*) Class
 

Defines class that caches data hub operations for the specified type *T*.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Web_Hubs_RecordOperationsCache">GSF.Web.Hubs.RecordOperationsCache</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Hubs.RecordOperationsCache(T)<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class RecordOperationsCache<T> : <a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache</a>
where T : <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a>

```

**VB**<br />
``` VB
Public Class RecordOperationsCache(Of T As <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a>)
	Inherits <a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache</a>
```

**C++**<br />
``` C++
generic<typename T>
where T : <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a>
public ref class RecordOperationsCache : public <a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache</a>
```

**F#**<br />
``` F#
type RecordOperationsCache<'T when 'T : <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a>> =  
    class
        inherit <a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Specific <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a> type for record operations cache.</dd></dl>&nbsp;
The RecordOperationsCache(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsCache_1__ctor">RecordOperationsCache(T)</a></td><td>
Creates a new RecordOperationsCache(T).</td></tr></table>&nbsp;
<a href="#recordoperationscache(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsCache_GetRecordOperations">GetRecordOperations(Type)</a></td><td>
Gets record operation methods for specified modeled table type.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsCache_GetRecordOperations__1">GetRecordOperations(TModel)()</a></td><td>
Gets record operation methods for specified modeled table.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#recordoperationscache(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#recordoperationscache(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />