# ManagedThreads.QueuedThreads Property 
 

Returns a copy of the currently queued and active threads

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Threading_ManagedThread">ManagedThread</a>[] QueuedThreads { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property QueuedThreads As <a href="T_GSF_Threading_ManagedThread">ManagedThread</a>()
	Get
```

**C++**<br />
``` C++
public:
static property array<<a href="T_GSF_Threading_ManagedThread">ManagedThread</a>^>^ QueuedThreads {
	array<<a href="T_GSF_Threading_ManagedThread">ManagedThread</a>^>^ get ();
}
```

**F#**<br />
``` F#
static member QueuedThreads : <a href="T_GSF_Threading_ManagedThread">ManagedThread</a>[] with get

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ManagedThreads.get_QueuedThreads = function();

```


#### Property Value
Type: <a href="T_GSF_Threading_ManagedThread">ManagedThread</a>[]

## See Also


#### Reference
<a href="T_GSF_Threading_ManagedThreads">ManagedThreads Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />