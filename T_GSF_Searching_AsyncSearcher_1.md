# AsyncSearcher(*TSearch*) Class
 

Uses reflection to search a collection of items for a given search string.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Searching.AsyncSearcher(TSearch)<br />
**Namespace:**&nbsp;<a href="N_GSF_Searching">GSF.Searching</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class AsyncSearcher<TSearch>

```

**VB**<br />
``` VB
Public Class AsyncSearcher(Of TSearch)
```

**C++**<br />
``` C++
generic<typename TSearch>
public ref class AsyncSearcher
```

**F#**<br />
``` F#
type AsyncSearcher<'TSearch> =  class end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TSearch</dt><dd>The type of the objects to be searched.</dd></dl>&nbsp;
The AsyncSearcher(TSearch) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Searching_AsyncSearcher_1__ctor">AsyncSearcher(TSearch)</a></td><td>
Creates a new instance of the AsyncSearcher(TSearch) class.</td></tr></table>&nbsp;
<a href="#asyncsearcher(*tsearch*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Searching_AsyncSearcher_1_IgnoreCase">IgnoreCase</a></td><td>
Gets or sets the flag that determines whether to ignore case when running the search.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Searching_AsyncSearcher_1_SearchCategories">SearchCategories</a></td><td>
Gets the names of the properties to which the search string will be applied.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Searching_AsyncSearcher_1_Searching">Searching</a></td><td>
Gets the flag that indicates whether the AsyncSearcher(TSearch) is in the middle of a search operation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Searching_AsyncSearcher_1_SearchText">SearchText</a></td><td>
Gets or sets the text to be searched for.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Searching_AsyncSearcher_1_UseRegex">UseRegex</a></td><td>
Gets or sets the flag that determines whether to process the search tokens as regular expressions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Searching_AsyncSearcher_1_UseWildcards">UseWildcards</a></td><td>
Gets or sets the flag that determines whether to process `*`, `?`, and `-` characters as wildcards.</td></tr></table>&nbsp;
<a href="#asyncsearcher(*tsearch*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Searching_AsyncSearcher_1_Add">Add</a></td><td>
Adds a collection of items to the search.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Searching_AsyncSearcher_1_Cancel">Cancel</a></td><td>
Cancels currently running searches.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Searching_AsyncSearcher_1_Clear">Clear</a></td><td>
Clears the queue of items to search.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#asyncsearcher(*tsearch*)-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Searching_AsyncSearcher_1_MatchesFound">MatchesFound</a></td><td>
Event triggered when the searcher finds a match.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Searching_AsyncSearcher_1_SearchComplete">SearchComplete</a></td><td>
Event triggered when the searcher has finished searching all the items in its queue.</td></tr></table>&nbsp;
<a href="#asyncsearcher(*tsearch*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#asyncsearcher(*tsearch*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Searching">GSF.Searching Namespace</a><br />