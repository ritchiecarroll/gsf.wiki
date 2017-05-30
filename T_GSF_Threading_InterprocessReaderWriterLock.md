# InterprocessReaderWriterLock Class
 

Represents an inter-process reader/writer lock using <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> and <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> native locking mechanisms.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.InterprocessReaderWriterLock<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class InterprocessReaderWriterLock : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Class InterprocessReaderWriterLock
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class InterprocessReaderWriterLock : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type InterprocessReaderWriterLock =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.InterprocessReaderWriterLock = function();

Type.createClass(
	'GSF.Threading.InterprocessReaderWriterLock',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The InterprocessReaderWriterLock type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_InterprocessReaderWriterLock__ctor">InterprocessReaderWriterLock(String)</a></td><td>
Creates a new instance of the InterprocessReaderWriterLock associated with the specified *name* that identifies a source object needing concurrency locking.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_InterprocessReaderWriterLock__ctor_1">InterprocessReaderWriterLock(String, Int32)</a></td><td>
Creates a new instance of the InterprocessReaderWriterLock associated with the specified *name* that identifies a source object needing concurrency locking.</td></tr></table>&nbsp;
<a href="#interprocessreaderwriterlock-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_InterprocessReaderWriterLock_MaximumConcurrentLocks">MaximumConcurrentLocks</a></td><td>
Gets the maximum concurrent reader locks allowed.</td></tr></table>&nbsp;
<a href="#interprocessreaderwriterlock-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_InterprocessReaderWriterLock_Dispose">Dispose()</a></td><td>
Releases all the resources used by the InterprocessReaderWriterLock object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Threading_InterprocessReaderWriterLock_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the InterprocessReaderWriterLock object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_InterprocessReaderWriterLock_EnterReadLock">EnterReadLock</a></td><td>
Tries to enter the lock in read mode.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_InterprocessReaderWriterLock_EnterWriteLock">EnterWriteLock</a></td><td>
Tries to enter the lock in write mode.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_InterprocessReaderWriterLock_ExitReadLock">ExitReadLock</a></td><td>
Exits read mode and returns the prior read lock count.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_InterprocessReaderWriterLock_ExitWriteLock">ExitWriteLock</a></td><td>
Exits write mode.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Threading_InterprocessReaderWriterLock_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the InterprocessReaderWriterLock object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_InterprocessReaderWriterLock_TryEnterReadLock">TryEnterReadLock</a></td><td>
Tries to enter the lock in read mode, with an optional time-out.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_InterprocessReaderWriterLock_TryEnterWriteLock">TryEnterWriteLock</a></td><td>
Tries to enter the lock in write mode, with an optional time-out.</td></tr></table>&nbsp;
<a href="#interprocessreaderwriterlock-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Threading_InterprocessReaderWriterLock_DefaultMaximumConcurrentLocks">DefaultMaximumConcurrentLocks</a></td><td>
Default maximum concurrent locks allowed for InterprocessReaderWriterLock.</td></tr></table>&nbsp;
<a href="#interprocessreaderwriterlock-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#interprocessreaderwriterlock-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />