# JsonFaultWebHttpBehavior Class
 

Extends <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a> for JSON error handling.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">System.ServiceModel.Description.WebHttpBehavior</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.ServiceModel.JsonFaultWebHttpBehavior<br />
**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class JsonFaultWebHttpBehavior : <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>
```

**VB**<br />
``` VB
Public Class JsonFaultWebHttpBehavior
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>
```

**C++**<br />
``` C++
public ref class JsonFaultWebHttpBehavior : public <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>
```

**F#**<br />
``` F#
type JsonFaultWebHttpBehavior =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceModel.JsonFaultWebHttpBehavior = function();

Type.createClass(
	'GSF.ServiceModel.JsonFaultWebHttpBehavior',
	<a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>);
```

The JsonFaultWebHttpBehavior type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_JsonFaultWebHttpBehavior__ctor">JsonFaultWebHttpBehavior</a></td><td>
Initializes a new instance of the JsonFaultWebHttpBehavior class</td></tr></table>&nbsp;
<a href="#jsonfaultwebhttpbehavior-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd989080" target="_blank">AutomaticFormatSelectionEnabled</a></td><td>
Gets or sets a value that determines if automatic format selection is enabled.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb550176" target="_blank">DefaultBodyStyle</a></td><td>
Gets and sets the default message body style.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb536031" target="_blank">DefaultOutgoingRequestFormat</a></td><td>
Gets and sets the default outgoing request format.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb515769" target="_blank">DefaultOutgoingResponseFormat</a></td><td>
Gets and sets the default outgoing response format.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ee790134" target="_blank">FaultExceptionEnabled</a></td><td>
Gets or sets the flag that specifies whether a FaultException is generated when an internal server error (HTTP status code: 500) occurs.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd782267" target="_blank">HelpEnabled</a></td><td>
Gets or sets a value that determines if the WCF Help page is enabled.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd782303" target="_blank">JavascriptCallbackParameterName</a></td><td>
Gets or sets the JavaScript callback parameter name.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr></table>&nbsp;
<a href="#jsonfaultwebhttpbehavior-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb550316" target="_blank">AddBindingParameters</a></td><td>
Implements the <a href="http://msdn2.microsoft.com/en-us/library/ms576766" target="_blank">AddBindingParameters(ServiceEndpoint, BindingParameterCollection)</a> method to pass data at runtime to bindings to support custom behavior.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb536398" target="_blank">AddClientErrorInspector</a></td><td>
Adds a client error inspector to the specified service endpoint.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_JsonFaultWebHttpBehavior_AddServerErrorHandlers">AddServerErrorHandlers</a></td><td>
Override this method to change the way errors that occur on the service are handled.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bb515733" target="_blank">WebHttpBehavior.AddServerErrorHandlers(ServiceEndpoint, EndpointDispatcher)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb536235" target="_blank">ApplyClientBehavior</a></td><td>
Implements the <a href="http://msdn2.microsoft.com/en-us/library/ms576767" target="_blank">ApplyClientBehavior(ServiceEndpoint, ClientRuntime)</a> method to support modification or extension of the client across an endpoint.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb536049" target="_blank">ApplyDispatchBehavior</a></td><td>
Implements the <a href="http://msdn2.microsoft.com/en-us/library/ms576768" target="_blank">ApplyDispatchBehavior(ServiceEndpoint, EndpointDispatcher)</a> method to support modification or extension of the client across an endpoint.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb536050" target="_blank">GetOperationSelector</a></td><td>
Creates a new <a href="http://msdn2.microsoft.com/en-us/library/bb536408" target="_blank">WebHttpDispatchOperationSelector</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb515598" target="_blank">GetQueryStringConverter</a></td><td>
Gets the query string converter.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb550323" target="_blank">GetReplyClientFormatter</a></td><td>
Gets the reply formatter on the client for the specified endpoint and service operation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb515998" target="_blank">GetReplyDispatchFormatter</a></td><td>
Gets the reply formatter on the service for the specified endpoint and service operation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb536604" target="_blank">GetRequestClientFormatter</a></td><td>
Gets the request formatter on the client for the specified service operation and endpoint.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb536181" target="_blank">GetRequestDispatchFormatter</a></td><td>
Gets the request formatter on the service for the given service operation and service endpoint.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb550193" target="_blank">Validate</a></td><td>
Confirms that the endpoint meets the requirements for the Web programming model.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cc472684" target="_blank">ValidateBinding</a></td><td>
Ensures the binding is valid for use with the WCF Web Programming Model.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a>.)</td></tr></table>&nbsp;
<a href="#jsonfaultwebhttpbehavior-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#jsonfaultwebhttpbehavior-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />