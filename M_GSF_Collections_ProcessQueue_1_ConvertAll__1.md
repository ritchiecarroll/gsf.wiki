# ProcessQueue(*T*).ConvertAll(*TOutput*) Method 
 

Converts the elements in the current <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> to another type, and returns a <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> containing the converted elements.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><TOutput> ConvertAll<TOutput>(
	<a href="http://msdn2.microsoft.com/en-us/library/kt456a2y" target="_blank">Converter</a><T, TOutput> converter
)

```

**VB**<br />
``` VB
Public Overridable Function ConvertAll(Of TOutput) ( 
	converter As <a href="http://msdn2.microsoft.com/en-us/library/kt456a2y" target="_blank">Converter</a>(Of T, TOutput)
) As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of TOutput)
```

**C++**<br />
``` C++
public:
generic<typename TOutput>
virtual <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><TOutput>^ ConvertAll(
	<a href="http://msdn2.microsoft.com/en-us/library/kt456a2y" target="_blank">Converter</a><T, TOutput>^ converter
)
```

**F#**<br />
``` F#
abstract ConvertAll : 
        converter : <a href="http://msdn2.microsoft.com/en-us/library/kt456a2y" target="_blank">Converter</a><'T, 'TOutput> -> <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><'TOutput> 
override ConvertAll : 
        converter : <a href="http://msdn2.microsoft.com/en-us/library/kt456a2y" target="_blank">Converter</a><'T, 'TOutput> -> <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><'TOutput> 
```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>converter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kt456a2y" target="_blank">System.Converter</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>, *TOutput*)<br />A Converter delegate that converts each element from one type to another type.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TOutput</dt><dd>The generic type used.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(*TOutput*)<br />A generic list of the target type containing the converted elements from the current <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>converter is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />