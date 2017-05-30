# GSF.Threading Namespace
 

Contains classes used to define managed threads that can be used for debugging threads by providing automatic tracking, total thread runtime and the ability to run threads in alternate execution contexts.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_ActionExtensions">ActionExtensions</a></td><td>
Defines extension methods for actions.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_CancellationToken">CancellationToken</a></td><td>
Represents a token that can be used to cancel an asynchronous operation.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a></td><td>
Represents a compatible implementation of the <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a> interface that interoperates with the <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> and can be used to cancel an asynchronous operation.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_DedicatedSynchronizedOperation">DedicatedSynchronizedOperation</a></td><td>
A synchronized operation that uses its own dedicated thread.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_EventTimer">EventTimer</a></td><td>
A reoccurring timer that fires on a given interval. This event timer will always fire at the top of the specified interval. If the callback takes too long, the next interval will be skipped.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_InterprocessLock">InterprocessLock</a></td><td>
Defines helper methods related to inter-process locking.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_InterprocessReaderWriterLock">InterprocessReaderWriterLock</a></td><td>
Represents an inter-process reader/writer lock using <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> and <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> native locking mechanisms.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_LoadingAdjustedTimestamp">LoadingAdjustedTimestamp</a></td><td>
This will provide the user with a timestamp based upon system loading. This timestamp will only move forward in time and may advance rapidly when trying to catch up with system time.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_LogicalThread">LogicalThread</a></td><td>
Represents a thread of execution to which actions can be dispatched from other threads.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_LogicalThreadLocal_1">LogicalThreadLocal(T)</a></td><td>
Represents a slot in the thread local memory space of each logical thread.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_LogicalThreadOperation">LogicalThreadOperation</a></td><td>
Synchronized operation that executes on a logical thread.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_LogicalThreadScheduler">LogicalThreadScheduler</a></td><td>
Manages synchronization of actions by dispatching actions to logical threads to be processed synchronously.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_LogicalThreadStatistics">LogicalThreadStatistics</a></td><td>
Represents a set of statistics gathered about the execution time of actions on a logical thread.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_LongSynchronizedOperation">LongSynchronizedOperation</a></td><td>
Represents a long-running synchronized operation that cannot run while it is already in progress.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_ManagedThread">ManagedThread</a></td><td>
Defines a managed thread</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_ManagedThreadPool">ManagedThreadPool</a></td><td>
Defines a managed thread pool</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_ManagedThreads">ManagedThreads</a></td><td>
Maintains a reference to all managed threads</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_MixedSynchronizedOperation">MixedSynchronizedOperation</a></td><td>
Represents an operation that cannot run while it is already in progress.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_RateLimiter">RateLimiter</a></td><td>
A rate limiting system based on tokes.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_ReaderWriterSpinLock">ReaderWriterSpinLock</a></td><td>
Represents a fast, lightweight reader/writer lock that uses spinning to perform locking. No recursive acquires or upgradable locks are allowed (i.e., all entered locks must be exited before entering another lock).</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_ScheduledTask">ScheduledTask</a></td><td>
Represents a way to schedule a task to be executed on a separate thread immediately or after a given time delay.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_SharedTimer">SharedTimer</a></td><td>
Represents a timer class that will group registered timer event callbacks that operate on the same interval in order to optimize thread pool queuing.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_SharedTimerScheduler">SharedTimerScheduler</a></td><td>
Represents a timer manager which is the scheduler of <a href="T_GSF_Threading_SharedTimer">SharedTimer</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_ShortSynchronizedOperation">ShortSynchronizedOperation</a></td><td>
Represents a short-running synchronized operation that cannot run while it is already in progress.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_ShutdownHandler">ShutdownHandler</a></td><td>
This class will monitor the state to the application and raise events when it detects that the application is about to shutdown.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_SingleOccurrenceAction">SingleOccurrenceAction</a></td><td>
A helper class that will properly coordinate any number of <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>s from different threads.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_StateMachine">StateMachine</a></td><td>
Helps facilitate a multithreaded state machine.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a></td><td>
Base class for operations that cannot run while they is already in progress.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_WaitHandleExtensions">WaitHandleExtensions</a></td><td>
Defines extension functions related to manipulation wait handle objects.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_WeakAction">WeakAction</a></td><td>
Provides a weak referenced <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> delegate.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Threading_WeakAction_1">WeakAction(T)</a></td><td>
Provides a weak referenced <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> delegate.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_GSF_Threading_DisposableCallback">DisposableCallback</a></td><td>
A struct that executes a certain action upon disposing. The intended use for this is inside of a using block to assist in the proper release of a lock. Being a struct, it is unsafe make copies of this struct as Dispose may be called multiple times.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a></td><td>
Represents a token that can be used to cancel an asynchronous operation.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Threading_ISynchronizedOperation">ISynchronizedOperation</a></td><td>
Represents an operation that cannot run while it is already in progress.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Threading_AsynchronousExecutionMode">AsynchronousExecutionMode</a></td><td>
Indicates modes of execution for the <a href="T_GSF_Threading_MixedSynchronizedOperation">MixedSynchronizedOperation</a>.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Threading_ScheduledTaskRunningReason">ScheduledTaskRunningReason</a></td><td>
Metadata about why this worker was called.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Threading_ShutdownHandlerOrder">ShutdownHandlerOrder</a></td><td>
The order in which the specified callback should occur when shutting down.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Threading_SynchronizedOperationType">SynchronizedOperationType</a></td><td>
Represents the available types of synchronized operations.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Threading_ThreadingMode">ThreadingMode</a></td><td>
Specifies the threading mode to use for the <a href="T_GSF_Threading_ScheduledTask">ScheduledTask</a></td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Threading_ThreadStatus">ThreadStatus</a></td><td>
Managed Thread States</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Threading_ThreadType">ThreadType</a></td><td>
Managed Thread Types</td></tr></table>&nbsp;
