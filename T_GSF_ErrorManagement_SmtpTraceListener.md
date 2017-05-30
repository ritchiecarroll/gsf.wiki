# SmtpTraceListener Class
 

Represents an e-mail based <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">System.Diagnostics.TraceListener</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.ErrorManagement.SmtpTraceListener<br />
**Namespace:**&nbsp;<a href="N_GSF_ErrorManagement">GSF.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class SmtpTraceListener : <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>
```

**VB**<br />
``` VB
Public Class SmtpTraceListener
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>
```

**C++**<br />
``` C++
public ref class SmtpTraceListener : public <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>
```

**F#**<br />
``` F#
type SmtpTraceListener =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ErrorManagement.SmtpTraceListener = function();

Type.createClass(
	'GSF.ErrorManagement.SmtpTraceListener',
	<a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>);
```

The SmtpTraceListener type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_SmtpTraceListener__ctor">SmtpTraceListener()</a></td><td>
Initializes a new instance of the SmtpTraceListener class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_SmtpTraceListener__ctor_1">SmtpTraceListener(String)</a></td><td>
Initializes a new instance of the SmtpTraceListener class.</td></tr></table>&nbsp;
<a href="#smtptracelistener-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hyftkb3x" target="_blank">Attributes</a></td><td>
Gets the custom trace listener attributes defined in the application configuration file.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sh6fh73h" target="_blank">Filter</a></td><td>
Gets and sets the trace filter for the trace listener.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/f2kbd603" target="_blank">IndentLevel</a></td><td>
Gets or sets the indent level.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/354sb8xk" target="_blank">IndentSize</a></td><td>
Gets or sets the number of spaces in an indent.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms141033" target="_blank">IsThreadSafe</a></td><td>
Gets a value indicating whether the trace listener is thread safe.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fh6tsh4s" target="_blank">Name</a></td><td>
Gets or sets a name for this <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c2ex2a1e" target="_blank">NeedIndent</a></td><td>
Gets or sets a value indicating whether to indent the output.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zze62s09" target="_blank">TraceOutputOptions</a></td><td>
Gets or sets the trace output options.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr></table>&nbsp;
<a href="#smtptracelistener-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ccz8hwx6" target="_blank">Close</a></td><td>
When overridden in a derived class, closes the output stream so it no longer receives tracing or debugging output.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w7hwe4xd" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ty1k57tz" target="_blank">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a> and optionally releases the managed resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/0kyffesz" target="_blank">Fail(String)</a></td><td>
Emits an error message to the listener you create when you implement the <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a> class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/t9h55cex" target="_blank">Fail(String, String)</a></td><td>
Emits an error message and a detailed error message to the listener you create when you implement the <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a> class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5s538a20" target="_blank">Flush</a></td><td>
When overridden in a derived class, flushes the output buffer.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms141027" target="_blank">GetSupportedAttributes</a></td><td>
Gets the custom attributes supported by the trace listener.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6w7c542z" target="_blank">TraceData(TraceEventCache, String, TraceEventType, Int32, Object)</a></td><td>
Writes trace information, a data object and event information to the listener specific output.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/42h9s564" target="_blank">TraceData(TraceEventCache, String, TraceEventType, Int32, Object[])</a></td><td>
Writes trace information, an array of data objects and event information to the listener specific output.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dz2kace8" target="_blank">TraceEvent(TraceEventCache, String, TraceEventType, Int32)</a></td><td>
Writes trace and event information to the listener specific output.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xa710ybd" target="_blank">TraceEvent(TraceEventCache, String, TraceEventType, Int32, String)</a></td><td>
Writes trace information, a message, and event information to the listener specific output.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d193webf" target="_blank">TraceEvent(TraceEventCache, String, TraceEventType, Int32, String, Object[])</a></td><td>
Writes trace information, a formatted array of objects and event information to the listener specific output.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y0ca5td5" target="_blank">TraceTransfer</a></td><td>
Writes trace information, a message, a related activity identity and event information to the listener specific output.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/885f0f1d" target="_blank">Write(Object)</a></td><td>
Writes the value of the object's <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString()</a> method to the listener you create when you implement the <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a> class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_SmtpTraceListener_Write">Write(String)</a></td><td>
Sends an e-mail message containing the specified message.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/fxzs3wwx" target="_blank">TraceListener.Write(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sawdbchb" target="_blank">Write(String, String)</a></td><td>
Writes a category name and a message to the listener you create when you implement the <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a> class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zzbey6hz" target="_blank">Write(Object, String)</a></td><td>
Writes a category name and the value of the object's <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString()</a> method to the listener you create when you implement the <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a> class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3ba0z4s7" target="_blank">WriteIndent</a></td><td>
Writes the indent to the listener you create when you implement this class, and resets the <a href="http://msdn2.microsoft.com/en-us/library/c2ex2a1e" target="_blank">NeedIndent</a> property to false.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/8yy4fcee" target="_blank">WriteLine(Object)</a></td><td>
Writes the value of the object's <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString()</a> method to the listener you create when you implement the <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a> class, followed by a line terminator.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_SmtpTraceListener_WriteLine">WriteLine(String)</a></td><td>
Sends an e-mail message containing the specified message.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/3h418ytb" target="_blank">TraceListener.WriteLine(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/85zkh89a" target="_blank">WriteLine(String, String)</a></td><td>
Writes a category name and a message to the listener you create when you implement the <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a> class, followed by a line terminator.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dxs933dt" target="_blank">WriteLine(Object, String)</a></td><td>
Writes a category name and the value of the object's <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString()</a> method to the listener you create when you implement the <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a> class, followed by a line terminator.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hy72797k" target="_blank">TraceListener</a>.)</td></tr></table>&nbsp;
<a href="#smtptracelistener-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#smtptracelistener-class">Back to Top</a>

## Examples
Below is the config file entry required for enabling e-mail based tracing using SmtpTraceListener: 
```
<configuration>
  <system.diagnostics>
    <trace>
      <listeners>
        <add name="SmtpTraceListener" type="GSF.ErrorManagement.SmtpTraceListener,GSF.Core" initializeData="sender@email.com,recipient@email.com,smtp.email.com"/>
      </listeners>
    </trace>
  </system.diagnostics>
</configuration>
```


## See Also


#### Reference
<a href="N_GSF_ErrorManagement">GSF.ErrorManagement Namespace</a><br />