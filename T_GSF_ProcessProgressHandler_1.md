# ProcessProgressHandler(*TUnit*) Class
 

Defines a delegate handler for a <a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit)</a> instance.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ProcessProgressHandler(TUnit)<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ProcessProgressHandler<TUnit>
where TUnit : struct, new()

```

**VB**<br />
``` VB
Public Class ProcessProgressHandler(Of TUnit As {Structure, New})
```

**C++**<br />
``` C++
generic<typename TUnit>
where TUnit : value class, gcnew()
public ref class ProcessProgressHandler
```

**F#**<br />
``` F#
type ProcessProgressHandler<'TUnit when 'TUnit : struct, new()> =  class end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TUnit</dt><dd>Unit of progress used (long, double, int, etc.)</dd></dl>&nbsp;
The ProcessProgressHandler(TUnit) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ProcessProgressHandler_1__ctor">ProcessProgressHandler(TUnit)(Action(ProcessProgress(TUnit)), String)</a></td><td>
Constructs a new process progress handler for the specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ProcessProgressHandler_1__ctor_1">ProcessProgressHandler(TUnit)(Action(ProcessProgress(TUnit)), String, TUnit)</a></td><td>
Constructs a new process progress handler for the specified parameters.</td></tr></table>&nbsp;
<a href="#processprogresshandler(*tunit*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ProcessProgressHandler_1_Complete">Complete</a></td><td>
Gets or sets current process progress (i.e., number of units completed processing so far) - note that when this property value is assigned, the callback function is automatically called with updated <a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit)</a> instance so consumer can track progress.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ProcessProgressHandler_1_ProcessProgress">ProcessProgress</a></td><td>
Gets instance of <a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit)</a> used to track progress for this handler.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ProcessProgressHandler_1_ProgressHandler">ProgressHandler</a></td><td>
Gets or sets reference to delegate handler used as a callback to report process progress.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ProcessProgressHandler_1_Total">Total</a></td><td>
Gets or sets total number of units to be processed.</td></tr></table>&nbsp;
<a href="#processprogresshandler(*tunit*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ProcessProgressHandler_1_UpdateProgress">UpdateProgress</a></td><td>
Calls callback function with updated <a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit)</a> instance so consumer can track progress.</td></tr></table>&nbsp;
<a href="#processprogresshandler(*tunit*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#processprogresshandler(*tunit*)-class">Back to Top</a>

## Remarks

This handler is used by methods with an <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> delegate parameter (e.g., Action<ProcessProgress<long>>) providing a simple callback mechanism for reporting progress on a long operation.

Examples include: <a href="M_GSF_IO_Compression_CompressionExtensions_Compress_4">Compress(Stream, Stream, CompressionStrength, Action(ProcessProgress(Int64)))</a>, <a href="M_GSF_Security_Cryptography_Cipher_Encrypt_5">Encrypt(Stream, Stream, Byte[], Byte[], CipherStrength, Action(ProcessProgress(Int64)))</a> and <a href="M_GSF_Security_Cryptography_Cipher_Decrypt_5">Decrypt(Stream, Stream, Byte[], Byte[], CipherStrength, Action(ProcessProgress(Int64)))</a>


## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />