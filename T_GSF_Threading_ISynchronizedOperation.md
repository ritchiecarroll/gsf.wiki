# ISynchronizedOperation Interface
 

Represents an operation that cannot run while it is already in progress.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface ISynchronizedOperation
```

**VB**<br />
``` VB
Public Interface ISynchronizedOperation
```

**C++**<br />
``` C++
public interface class ISynchronizedOperation
```

**F#**<br />
``` F#
type ISynchronizedOperation =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ISynchronizedOperation = function();
GSF.Threading.ISynchronizedOperation.createInterface('GSF.Threading.ISynchronizedOperation');
```

The ISynchronizedOperation type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ISynchronizedOperation_IsPending">IsPending</a></td><td>
Gets a value to indiate whether the synchronized operation has an additional operation that is pending execution after the currently running action has completed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ISynchronizedOperation_IsRunning">IsRunning</a></td><td>
Gets a value to indicate whether the synchronized operation is currently executing its action.</td></tr></table>&nbsp;
<a href="#isynchronizedoperation-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ISynchronizedOperation_Run">Run</a></td><td>
Executes the action on this thread or marks the operation as pending if the operation is already running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ISynchronizedOperation_RunOnce">RunOnce</a></td><td>
Executes the action on this thread or marks the operation as pending if the operation is already running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ISynchronizedOperation_RunOnceAsync">RunOnceAsync</a></td><td>
Executes the action on another thread or marks the operation as pending if the operation is already running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ISynchronizedOperation_TryRun">TryRun</a></td><td>
Attempts to execute the action on this thread. Does nothing if the operation is already running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ISynchronizedOperation_TryRunOnce">TryRunOnce</a></td><td>
Attempts to execute the action on this thread. Does nothing if the operation is already running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ISynchronizedOperation_TryRunOnceAsync">TryRunOnceAsync</a></td><td>
Attempts to execute the action on another thread. Does nothing if the operation is already running.</td></tr></table>&nbsp;
<a href="#isynchronizedoperation-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />