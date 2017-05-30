# DataContext Class
 

Defines a data context for Razor views.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Web.Model.DataContext<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class DataContext : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Class DataContext
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class DataContext : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type DataContext =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Model.DataContext = function();

Type.createClass(
	'GSF.Web.Model.DataContext',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The DataContext type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext__ctor_1">DataContext(String, IRazorEngine, Action(Exception))</a></td><td>
Creates a new DataContext using the specified *settingsCategory*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext__ctor">DataContext(AdoDataConnection, Boolean, IRazorEngine, Action(Exception))</a></td><td>
Creates a new DataContext.</td></tr></table>&nbsp;
<a href="#datacontext-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_AddCheckBoxFieldTemplate">AddCheckBoxFieldTemplate</a></td><td>
Gets or sets the check box field razor template file name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_AddDateFieldTemplate">AddDateFieldTemplate</a></td><td>
Gets or sets the date field razor template file name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_AddInputFieldTemplate">AddInputFieldTemplate</a></td><td>
Gets or sets the input field razor template file name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_AddSelectFieldTemplate">AddSelectFieldTemplate</a></td><td>
Gets or sets the select field razor template file name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_AddTextAreaFieldTemplate">AddTextAreaFieldTemplate</a></td><td>
Gets or sets the text area field razor template file name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_Connection">Connection</a></td><td>
Gets the <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> for this DataContext, creating a new one if needed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_CustomTableOperationTokens">CustomTableOperationTokens</a></td><td>
Gets dictionary of per-model custom tokens to use with <a href="T_GSF_Data_Model_AmendExpressionAttribute">AmendExpressionAttribute</a> values for <a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T)</a> in this DataContext .</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_DefinedDateFields">DefinedDateFields</a></td><td>
Gets defined date fields, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_FieldValidationParameters">FieldValidationParameters</a></td><td>
Gets validation pattern and error message for rendered fields, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_FieldValueInitializers">FieldValueInitializers</a></td><td>
Gets field value initializers, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_InitialFocusField">InitialFocusField</a></td><td>
Gets field name designated for initial focus.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_RazorEngine">RazorEngine</a></td><td>
Gets reference to <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> used by this DataContext.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_ReadonlyHotLinkFields">ReadonlyHotLinkFields</a></td><td>
Gets any text input fields that should render clickable URLs and e-mail addresses when in view mode.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_DataContext_SecurityProvider">SecurityProvider</a></td><td>
Gets reference to user specific security provider instance.</td></tr></table>&nbsp;
<a href="#datacontext-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddCheckBoxField">AddCheckBoxField(String, String, String, String, String, String, String, String, Boolean)</a></td><td>
Generates template based check box field based on specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddCheckBoxField__1">AddCheckBoxField(TModel)(String, String, String, String, String, String, String, String, Boolean)</a></td><td>
Generates template based check box field based on reflected modeled table field attributes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddDateField">AddDateField(String, Boolean, Int32, String, String, String, String, String, String, String, String, String, Boolean)</a></td><td>
Generates template based input date field based on specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddDateField__1">AddDateField(TModel)(String, String, String, String, String, String, String, String, String, String, Boolean)</a></td><td>
Generates template based input date field based on reflected modeled table field attributes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddFieldValidation">AddFieldValidation</a></td><td>
Adds a new pattern based validation and option error message to a field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddFieldValueInitializer">AddFieldValueInitializer(String, String)</a></td><td>
Adds a new field value initializer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddFieldValueInitializer__1">AddFieldValueInitializer(TModel)(String)</a></td><td>
Adds a new field value initializer based on modeled table field attributes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddInputField">AddInputField(String, Boolean, Int32, String, String, String, String, String, String, String, String, String, Boolean, Boolean)</a></td><td>
Generates template based input text field based on specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddInputField__1">AddInputField(TModel)(String, String, String, String, String, String, String, String, String, String, Boolean, Boolean)</a></td><td>
Generates template based input text field based on reflected modeled table field attributes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddPageDefinedFieldInitialization">AddPageDefinedFieldInitialization</a></td><td>
Adds field initialization, and optional validation, from a page-defined (e.g., loaded from database) parameter definition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddReadOnlyHotLinkField">AddReadOnlyHotLinkField</a></td><td>
Renders a read-only field with enabled hot links for a given text input field when in view mode.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddSelectField__1">AddSelectField(TOption)(String, Boolean, String, String, String, String, String, String, String, String, String, String, String, String, Boolean, RecordRestriction, Boolean, String, Boolean, String, Boolean, String, String)</a></td><td>
Generates template based select field based on specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddSelectField__2">AddSelectField(TModel, TOption)(String, String, String, String, String, String, String, String, String, String, String, String, String, Boolean, RecordRestriction, Boolean, String, Boolean, String, Boolean, String, String)</a></td><td>
Generates template based select field based on reflected modeled table field attributes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddTextAreaField">AddTextAreaField(String, Boolean, Int32, Int32, String, String, String, String, String, String, String, String, Boolean, Boolean)</a></td><td>
Generates template based text area field based on specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_AddTextAreaField__1">AddTextAreaField(TModel)(String, Int32, String, String, String, String, String, String, String, String, Boolean, Boolean)</a></td><td>
Generates template based text area field based on reflected modeled table field attributes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_ConfigureView">ConfigureView(HttpRequestMessage, Object)</a></td><td>
Configures a simple view with common view bag parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_ConfigureView_1">ConfigureView(String, Object)</a></td><td>
Configures a simple view with common view bag parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_ConfigureView_5">ConfigureView(RequestContext, Object)</a></td><td>
Configures a simple view with common view bag parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_ConfigureView_2">ConfigureView(Type, Type, HttpRequestMessage, Object)</a></td><td>
Configures a view establishing user roles based on modeled table *model* and SignalR *hub*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_ConfigureView_3">ConfigureView(Type, Type, String, Object)</a></td><td>
Configures a view establishing user roles based on modeled table *model* and SignalR *hub*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_ConfigureView_4">ConfigureView(Type, Type, RequestContext, Object)</a></td><td>
Configures a view establishing user roles based on modeled table *model* and SignalR *hub*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_ConfigureView__2">ConfigureView(TModel, THub)(HttpRequestMessage, Object)</a></td><td>
Configures a view establishing user roles based on modeled table *TModel* and SignalR *THub*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_ConfigureView__2_1">ConfigureView(TModel, THub)(String, Object)</a></td><td>
Configures a view establishing user roles based on modeled table *TModel* and SignalR *THub*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_ConfigureView__2_2">ConfigureView(TModel, THub)(RequestContext, Object)</a></td><td>
Configures a view establishing user roles based on modeled table *TModel* and SignalR *THub*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_Dispose">Dispose()</a></td><td>
Releases all the resources used by the DataContext object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Model_DataContext_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the DataContext object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_EstablishUserRolesForPage">EstablishUserRolesForPage(Type, RecordOperationsCache, Object)</a></td><td>
Looks up proper user roles for paged based on modeled security in <a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_EstablishUserRolesForPage_1">EstablishUserRolesForPage(Type, Type, Object)</a></td><td>
Looks up proper user roles for paged based on modeled security in <a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_EstablishUserRolesForPage__1">EstablishUserRolesForPage(TModel)(RecordOperationsCache, Object)</a></td><td>
Looks up proper user roles for paged based on modeled security in <a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_EstablishUserRolesForPage__2">EstablishUserRolesForPage(TModel, THub)(Object)</a></td><td>
Looks up proper user roles for paged based on modeled security in <a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_GetIsDeletedFlag">GetIsDeletedFlag(Type)</a></td><td>
Gets the field name targeted to mark a record as deleted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_GetIsDeletedFlag__1">GetIsDeletedFlag(TModel)()</a></td><td>
Gets the field name targeted to mark a record as deleted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_GetPrimaryLabelField">GetPrimaryLabelField(Type)</a></td><td>
Gets the field name targeted as the primary label for the modeled table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_GetPrimaryLabelField__1">GetPrimaryLabelField(TModel)()</a></td><td>
Gets the field name targeted as the primary label for the modeled table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_RenderLookupFunction__1">RenderLookupFunction(TModel)</a></td><td>
Renders client-side Javascript function for looking up single values from a table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_RenderViewModelConfiguration__1">RenderViewModelConfiguration(TModel)(RecordOperationsCache, Object, String, String, String, Object[])</a></td><td>
Renders client-side configuration script for paged view model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_RenderViewModelConfiguration__2">RenderViewModelConfiguration(TModel, THub)(Object, String, String, Object[])</a></td><td>
Renders client-side configuration script for paged view model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_Table">Table(Type)</a></td><td>
Gets the table operations for the specified modeled table type *model*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_Table__1">Table(TModel)()</a></td><td>
Gets the table operations for the specified modeled table *TModel*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_UserIsInGroup">UserIsInGroup(String)</a></td><td>
Determines if user is in a specific group or list of groups (comma separated).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_UserIsInGroup_1">UserIsInGroup(String[])</a></td><td>
Determines if user is in one of the provided of groups.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_UserIsInRole">UserIsInRole(String)</a></td><td>
Determines if user is in a specific role or list of roles (comma separated).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_DataContext_UserIsInRole_1">UserIsInRole(String[])</a></td><td>
Determines if user is in one of the provided of roles.</td></tr></table>&nbsp;
<a href="#datacontext-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Web_Model_DataContext_UrlValidation">UrlValidation</a></td><td>
Defines the regular expression used to validate URLs.</td></tr></table>&nbsp;
<a href="#datacontext-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#datacontext-class">Back to Top</a>

## Remarks
This class is used by views to render HTML form input templates, paged view model configurations, provide access to modeled table operations and general database access.

## See Also


#### Reference
<a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />