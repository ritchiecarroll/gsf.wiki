# ProcessQueue(*T*).MaximumThreads Property 
 

Gets or sets the maximum number of threads to process simultaneously.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaximumThreads { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property MaximumThreads As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaximumThreads {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
abstract MaximumThreads : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
override MaximumThreads : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_MaximumThreads();
function set_MaximumThreads(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Sets the maximum number of processing threads.

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Maximum number of processing threads.

## Remarks
If MaximumThreads is set to one, item processing will be synchronous (i.e., ThreadingMode = Synchronous)

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />