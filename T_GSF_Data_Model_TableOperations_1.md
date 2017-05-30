# TableOperations(*T*) Class
 

Defines database operations for a modeled table.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Data.Model.TableOperations(T)<br />
**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class TableOperations<T> : <a href="T_GSF_Data_Model_ITableOperations">ITableOperations</a>
where T : class, new()

```

**VB**<br />
``` VB
Public Class TableOperations(Of T As {Class, New})
	Implements <a href="T_GSF_Data_Model_ITableOperations">ITableOperations</a>
```

**C++**<br />
``` C++
generic<typename T>
where T : ref class, gcnew()
public ref class TableOperations : <a href="T_GSF_Data_Model_ITableOperations">ITableOperations</a>
```

**F#**<br />
``` F#
type TableOperations<'T when 'T : not struct, new()> =  
    class
        interface <a href="T_GSF_Data_Model_ITableOperations">ITableOperations</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Modeled table.</dd></dl>&nbsp;
The TableOperations(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1__ctor_1">TableOperations(T)(AdoDataConnection, IEnumerable(KeyValuePair(String, String)))</a></td><td>
Creates a new TableOperations(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1__ctor">TableOperations(T)(AdoDataConnection, Action(Exception), IEnumerable(KeyValuePair(String, String)))</a></td><td>
Creates a new TableOperations(T) using provided *exceptionHandler*.</td></tr></table>&nbsp;
<a href="#tableoperations(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_TableOperations_1_Connection">Connection</a></td><td>
Gets <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> instance associated with this TableOperations(T) used for database operations.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_TableOperations_1_ExceptionHandler">ExceptionHandler</a></td><td>
Gets or sets delegate used to handle table operation exceptions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_TableOperations_1_HasPrimaryKeyIdentityField">HasPrimaryKeyIdentityField</a></td><td>
Gets flag that determines if modeled table has a primary key that is an identity field.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_TableOperations_1_PrimaryKeyCache">PrimaryKeyCache</a></td><td>
Gets or sets primary key cache.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_TableOperations_1_RootQueryRestriction">RootQueryRestriction</a></td><td>
Gets or sets root record restriction that applies to query table operations.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_TableOperations_1_TableName">TableName</a></td><td>
Gets the table name defined for the modeled table, includes any escaping as defined in model.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Data_Model_TableOperations_1_TypeRegistry">TypeRegistry</a></td><td>
Gets or sets TypeRegistry instance used for evaluating encountered instances of the <a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase</a> on modeled table properties.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_TableOperations_1_UnescapedTableName">UnescapedTableName</a></td><td>
Gets the table name defined for the modeled table without any escape characters.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_TableOperations_1_UseCaseSensitiveFieldNames">UseCaseSensitiveFieldNames</a></td><td>
Gets or sets flag that determines if field names should be treated as case sensitive. Defaults to `false`.</td></tr></table>&nbsp;
<a href="#tableoperations(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_AddNewOrUpdateRecord">AddNewOrUpdateRecord</a></td><td>
Adds the specified modeled table *record* to the database if the record has not defined any of its primary key values; otherwise, the database will be updated with the specified modeled table *record*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_AddNewRecord">AddNewRecord(DataRow)</a></td><td>
Adds the specified *row* to the database.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_AddNewRecord_1">AddNewRecord(T)</a></td><td>
Adds the specified modeled table *record* to the database.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_ApplyRecordDefaults">ApplyRecordDefaults</a></td><td>
Applies the default values on the specified modeled table *record* where any of the properties are marked with either <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> or <a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_TableOperations_1_ApplyRecordDefaultsFunction">ApplyRecordDefaultsFunction</a></td><td>
Gets a delegate for the <a href="M_GSF_Data_Model_TableOperations_1_ApplyRecordDefaults">ApplyRecordDefaults(T)</a> method for specified type *T*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_ApplyRecordUpdates">ApplyRecordUpdates</a></td><td>
Applies the update values on the specified modeled table *record* where any of the properties are marked with <a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_TableOperations_1_ApplyRecordUpdatesFunction">ApplyRecordUpdatesFunction</a></td><td>
Gets a delegate for the <a href="M_GSF_Data_Model_TableOperations_1_ApplyRecordUpdates">ApplyRecordUpdates(T)</a> method for specified type *T*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_ClearPrimaryKeyCache">ClearPrimaryKeyCache</a></td><td>
Clears the primary key cache for this TableOperations(T) instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_DeleteRecord_1">DeleteRecord(DataRow)</a></td><td>
Deletes the record referenced by the specified *row*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_DeleteRecord_2">DeleteRecord(Object[])</a></td><td>
Deletes the record referenced by the specified *primaryKeys*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_DeleteRecord_3">DeleteRecord(T)</a></td><td>
Deletes the specified modeled table *record* from the database.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_DeleteRecord">DeleteRecord(RecordRestriction)</a></td><td>
Deletes the records referenced by the specified *restriction*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_DeleteRecordWhere">DeleteRecordWhere</a></td><td>
Deletes the records referenced by the specified SQL filter expression and parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_FieldHasAttribute">FieldHasAttribute(String, Type)</a></td><td>
Determines if the specified field has an associated attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_FieldHasAttribute__1">FieldHasAttribute(TAttribute)(String)</a></td><td>
Determines if the specified field has an associated attribute.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_GetFieldNames">GetFieldNames</a></td><td>
Gets the field names for the table; if *escaped* is `true`, also includes any escaping as defined in model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_GetFieldType">GetFieldType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> for the specified field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_GetFieldValue">GetFieldValue</a></td><td>
Gets the value for the specified field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_GetPrimaryKeyCacheSize">GetPrimaryKeyCacheSize</a></td><td>
Calculates the size of the current primary key cache, in number of records.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_GetPrimaryKeyFieldNames">GetPrimaryKeyFieldNames</a></td><td>
Get the primary key field names for the table; if *escaped* is `true`, also includes any escaping as defined in model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_GetPrimaryKeys">GetPrimaryKeys(DataRow)</a></td><td>
Gets the primary key values from the specified *row*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_GetPrimaryKeys_1">GetPrimaryKeys(T)</a></td><td>
Gets the primary key values from the specified *record*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_GetSearchRestriction">GetSearchRestriction</a></td><td>
Generates a <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> based on fields marked with <a href="T_GSF_Data_Model_SearchableAttribute">SearchableAttribute</a> and specified *searchText*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_LoadRecord">LoadRecord(DataRow)</a></td><td>
Creates a new modeled table record queried from the specified *row*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_LoadRecord_1">LoadRecord(Object[])</a></td><td>
Creates a new modeled table record queried from the specified *primaryKeys*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_TableOperations_1_LoadRecordFunction">LoadRecordFunction</a></td><td>
Gets a delegate for the <a href="M_GSF_Data_Model_TableOperations_1_LoadRecord">LoadRecord(DataRow)</a> function for specified type *T*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_NewRecord">NewRecord</a></td><td>
Creates a new modeled record instance, applying any modeled default values as specified by a <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> or <a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a> on the model properties.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_TableOperations_1_NewRecordFunction">NewRecordFunction</a></td><td>
Gets a delegate for the <a href="M_GSF_Data_Model_TableOperations_1_NewRecord">NewRecord()</a> function for specified type *T*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_QueryRecord">QueryRecord(RecordRestriction)</a></td><td>
Queries database and returns a single modeled table record for the specified *restriction*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_QueryRecord_1">QueryRecord(String, RecordRestriction)</a></td><td>
Queries database and returns a single modeled table record for the specified *restriction*, execution of query will apply *orderByExpression*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_QueryRecordCount_1">QueryRecordCount(String)</a></td><td>
Gets the record count for the modeled table based on search parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_QueryRecordCount">QueryRecordCount(RecordRestriction)</a></td><td>
Gets the record count for the specified *restriction* - or - total record count for the modeled table if *restriction* is `null`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_QueryRecordCountWhere">QueryRecordCountWhere</a></td><td>
Gets the record count for the modeled table for the specified SQL filter expression and parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_QueryRecords">QueryRecords(RecordRestriction)</a></td><td>
Queries database and returns modeled table records for the specified *restriction*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_QueryRecords_1">QueryRecords(String, RecordRestriction, Int32)</a></td><td>
Queries database and returns modeled table records for the specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_QueryRecords_2">QueryRecords(String, Boolean, Int32, Int32, RecordRestriction)</a></td><td>
Queries database and returns modeled table records for the specified sorting and paging parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_QueryRecords_3">QueryRecords(String, Boolean, Int32, Int32, String)</a></td><td>
Queries database and returns modeled table records for the specified sorting, paging and search parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_QueryRecordsWhere">QueryRecordsWhere</a></td><td>
Queries database and returns modeled table records for the specified SQL filter expression and parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_QueryRecordWhere">QueryRecordWhere</a></td><td>
Queries database and returns a single modeled table record for the specified SQL filter expression and parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_TryGetFieldAttribute">TryGetFieldAttribute(String, Type, Attribute)</a></td><td>
Attempts to get the specified *attributeType* for a field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_TryGetFieldAttribute__1">TryGetFieldAttribute(TAttribute)(String, TAttribute)</a></td><td>
Attempts to get the specified *attribute* for a field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_UpdateRecord">UpdateRecord(DataRow, RecordRestriction)</a></td><td>
Updates the database with the specified *row*, any model properties marked with <a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a> will be evaluated any applied before the record is provided to the data source.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_UpdateRecord_1">UpdateRecord(T, RecordRestriction)</a></td><td>
Updates the database with the specified modeled table *record*, any model properties marked with <a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a> will be evaluated any applied before the record is provided to the data source.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_UpdateRecordWhere">UpdateRecordWhere(DataRow, String, Object[])</a></td><td>
Updates the database with the specified *row* referenced by the specified SQL filter expression and parameters, any model properties marked with <a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a> will be evaluated any applied before the record is provided to the data source.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_TableOperations_1_UpdateRecordWhere_1">UpdateRecordWhere(T, String, Object[])</a></td><td>
Updates the database with the specified modeled table *record* referenced by the specified SQL filter expression and parameters, any model properties marked with <a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a> will be evaluated any applied before the record is provided to the data source.</td></tr></table>&nbsp;
<a href="#tableoperations(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#tableoperations(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />