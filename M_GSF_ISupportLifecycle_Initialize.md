# ISupportLifecycle.Initialize Method 
 

Initializes the state of the object.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
void Initialize()
```

**VB**<br />
``` VB
Sub Initialize
```

**C++**<br />
``` C++
void Initialize()
```

**F#**<br />
``` F#
abstract Initialize : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function Initialize();
```


## Remarks

Typical implementation of Initialize() should allow the object state to be initialized only once. Initialize() should be called automatically from one or more key entry points of the object. For example, if the object is a <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> and it implements the <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a> interface then Initialize() should be called from the <a href="http://msdn2.microsoft.com/en-us/library/fed297fz" target="_blank">EndInit()</a> method so that the object gets initialized automatically when consumed through the IDE designer surface. In addition to this Initialize() should also be called from key or mandatory methods of the object, like 'Start()' or 'Connect()', so that the object gets initialized even when not consumed through the IDE designer surface.


## See Also


#### Reference
<a href="T_GSF_ISupportLifecycle">ISupportLifecycle Interface</a><br /><a href="N_GSF">GSF Namespace</a><br />