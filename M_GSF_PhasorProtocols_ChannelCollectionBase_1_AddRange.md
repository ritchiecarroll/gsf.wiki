# ChannelCollectionBase(*T*).AddRange Method 
 

Adds the elements of the specified collection to the end of the <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void AddRange(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> collection
)
```

**VB**<br />
``` VB
Public Overridable Sub AddRange ( 
	collection As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
)
```

**C++**<br />
``` C++
public:
virtual void AddRange(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ collection
)
```

**F#**<br />
``` F#
abstract AddRange : 
        collection : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> unit 
override AddRange : 
        collection : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> unit 
```

**JavaScript**<br />
``` JavaScript
function AddRange(collection);
```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">*T*</a>)<br />The collection whose elements should be added to the end of the <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>. The collection itself cannot be null, but it can contain elements that are null, if type T is a reference type.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*collection* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />