# AdapterLoader(*T*).ExecuteAdapterOperation Method 
 

Executes an operation on the *adapter* with the given *data*.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void ExecuteAdapterOperation(
	T adapter,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> data
)
```

**VB**<br />
``` VB
Protected Overridable Sub ExecuteAdapterOperation ( 
	adapter As T,
	data As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
protected:
virtual void ExecuteAdapterOperation(
	T adapter, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ data
)
```

**F#**<br />
``` F#
abstract ExecuteAdapterOperation : 
        adapter : 'T * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
override ExecuteAdapterOperation : 
        adapter : 'T * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ExecuteAdapterOperation(adapter, data);
```


#### Parameters
&nbsp;<dl><dt>adapter</dt><dd>Type: <a href="T_GSF_Adapters_AdapterLoader_1">*T*</a><br />Adapter on which an operation is to be executed.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Data to be used when executing an operation.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Always</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T) Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />