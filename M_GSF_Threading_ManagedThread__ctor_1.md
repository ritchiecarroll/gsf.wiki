# ManagedThread Constructor (ParameterizedThreadStart)
 

Initializes a new instance of the ManagedThread class, specifying a delegate that allows an object to be passed to the thread when the thread is started.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ManagedThread(
	<a href="http://msdn2.microsoft.com/en-us/library/xzehzsds" target="_blank">ParameterizedThreadStart</a> callback
)
```

**VB**<br />
``` VB
Public Sub New ( 
	callback As <a href="http://msdn2.microsoft.com/en-us/library/xzehzsds" target="_blank">ParameterizedThreadStart</a>
)
```

**C++**<br />
``` C++
public:
ManagedThread(
	<a href="http://msdn2.microsoft.com/en-us/library/xzehzsds" target="_blank">ParameterizedThreadStart</a>^ callback
)
```

**F#**<br />
``` F#
new : 
        callback : <a href="http://msdn2.microsoft.com/en-us/library/xzehzsds" target="_blank">ParameterizedThreadStart</a> -> ManagedThread
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ManagedThread = function(callback);
```


#### Parameters
&nbsp;<dl><dt>callback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xzehzsds" target="_blank">System.Threading.ParameterizedThreadStart</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/xzehzsds" target="_blank">ParameterizedThreadStart</a> object.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_ManagedThread">ManagedThread Class</a><br /><a href="Overload_GSF_Threading_ManagedThread__ctor">ManagedThread Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />