# ITableOperations Interface
 

Defines a common interface for implementations of <a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface ITableOperations
```

**VB**<br />
``` VB
Public Interface ITableOperations
```

**C++**<br />
``` C++
public interface class ITableOperations
```

**F#**<br />
``` F#
type ITableOperations =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.Data.Model.ITableOperations = function();
GSF.Data.Model.ITableOperations.createInterface('GSF.Data.Model.ITableOperations');
```

The ITableOperations type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_ITableOperations_ExceptionHandler">ExceptionHandler</a></td><td>
Gets or sets delegate used to handle table operation exceptions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_ITableOperations_HasPrimaryKeyIdentityField">HasPrimaryKeyIdentityField</a></td><td>
Gets flag that determines if modeled table has a primary key that is an identity field.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_ITableOperations_PrimaryKeyCache">PrimaryKeyCache</a></td><td>
Gets or sets primary key cache.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_ITableOperations_RootQueryRestriction">RootQueryRestriction</a></td><td>
Gets or sets root record restriction that applies to query table operations.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_ITableOperations_TableName">TableName</a></td><td>
Gets the table name defined for the modeled table, includes any escaping as defined in model.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_ITableOperations_UnescapedTableName">UnescapedTableName</a></td><td>
Gets the table name defined for the modeled table without any escape characters.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_ITableOperations_UseCaseSensitiveFieldNames">UseCaseSensitiveFieldNames</a></td><td>
Gets or sets flag that determines if field names should be treated as case sensitive. Defaults to `false`.</td></tr></table>&nbsp;
<a href="#itableoperations-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_AddNewOrUpdateRecord">AddNewOrUpdateRecord</a></td><td>
Adds the specified modeled table *record* to the database if the record has not defined any of its primary key values; otherwise, the database will be updated with the specified modeled table *record*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_AddNewRecord">AddNewRecord(DataRow)</a></td><td>
Adds the specified *row* to the database.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_AddNewRecord_1">AddNewRecord(Object)</a></td><td>
Adds the specified modeled table *record* to the database.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_ApplyRecordDefaults">ApplyRecordDefaults</a></td><td>
Applies the default values on the specified modeled table *record* where any of the properties are marked with either <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> or <a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_ApplyRecordUpdates">ApplyRecordUpdates</a></td><td>
Applies the update values on the specified modeled table *record* where any of the properties are marked with <a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_ClearPrimaryKeyCache">ClearPrimaryKeyCache</a></td><td>
Clears the primary key cache for this ITableOperations instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_DeleteRecord_1">DeleteRecord(DataRow)</a></td><td>
Deletes the record referenced by the specified *row*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_DeleteRecord_2">DeleteRecord(Object)</a></td><td>
Deletes the specified modeled table *record* from the database.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_DeleteRecord_3">DeleteRecord(Object[])</a></td><td>
Deletes the record referenced by the specified *primaryKeys*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_DeleteRecord">DeleteRecord(RecordRestriction)</a></td><td>
Deletes the records referenced by the specified *restriction*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_DeleteRecordWhere">DeleteRecordWhere</a></td><td>
Deletes the records referenced by the specified SQL filter expression and parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_FieldHasAttribute__1">FieldHasAttribute(TAttribute)</a></td><td>
Determines if the specified field has an associated attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_GetFieldNames">GetFieldNames</a></td><td>
Gets the field names for the table; if *escaped* is `true`, also includes any escaping as defined in model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_GetFieldType">GetFieldType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> for the specified field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_GetFieldValue">GetFieldValue</a></td><td>
Gets the value for the specified field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_GetPrimaryKeyCacheSize">GetPrimaryKeyCacheSize</a></td><td>
Calculates the size of the current primary key cache.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_GetPrimaryKeyFieldNames">GetPrimaryKeyFieldNames</a></td><td>
Get the primary key field names for the table; if *escaped* is `true`, also includes any escaping as defined in model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_GetPrimaryKeys">GetPrimaryKeys(DataRow)</a></td><td>
Gets the primary key values from the specified *row*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_GetPrimaryKeys_1">GetPrimaryKeys(Object)</a></td><td>
Gets the primary key values from the specified *record*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_GetSearchRestriction">GetSearchRestriction</a></td><td>
Generates a <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> based on fields marked with <a href="T_GSF_Data_Model_SearchableAttribute">SearchableAttribute</a> and specified *searchText*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_LoadRecord">LoadRecord(DataRow)</a></td><td>
Creates a new modeled table record queried from the specified *row*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_LoadRecord_1">LoadRecord(Object[])</a></td><td>
Creates a new modeled table record queried from the specified *primaryKeys*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_NewRecord">NewRecord</a></td><td>
Creates a new modeled record instance, applying any modeled default values as specified by a <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> or <a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a> on the model properties.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_QueryRecord">QueryRecord(RecordRestriction)</a></td><td>
Queries database and returns a single modeled table record for the specified *restriction*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_QueryRecord_1">QueryRecord(String, RecordRestriction)</a></td><td>
Queries database and returns a single modeled table record for the specified *restriction*, execution of query will apply *orderByExpression*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_QueryRecordCount_1">QueryRecordCount(String)</a></td><td>
Gets the record count for the modeled table based on search parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_QueryRecordCount">QueryRecordCount(RecordRestriction)</a></td><td>
Gets the record count for the specified *restriction* - or - total record count for the modeled table if *restriction* is `null`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_QueryRecordCountWhere">QueryRecordCountWhere</a></td><td>
Gets the record count for the modeled table for the specified SQL filter expression and parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_QueryRecords">QueryRecords(RecordRestriction)</a></td><td>
Queries database and returns modeled table records for the specified *restriction*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_QueryRecords_1">QueryRecords(String, RecordRestriction, Int32)</a></td><td>
Queries database and returns modeled table records for the specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_QueryRecords_2">QueryRecords(String, Boolean, Int32, Int32, RecordRestriction)</a></td><td>
Queries database and returns modeled table records for the specified sorting and paging parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_QueryRecords_3">QueryRecords(String, Boolean, Int32, Int32, String)</a></td><td>
Queries database and returns modeled table records for the specified sorting, paging and search parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_QueryRecordsWhere">QueryRecordsWhere</a></td><td>
Queries database and returns modeled table records for the specified SQL filter expression and parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_QueryRecordWhere">QueryRecordWhere</a></td><td>
Queries database and returns a single modeled table record for the specified SQL filter expression and parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_TryGetFieldAttribute__1">TryGetFieldAttribute(TAttribute)</a></td><td>
Attempts to get the specified *attribute* for a field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_UpdateRecord">UpdateRecord(DataRow, RecordRestriction)</a></td><td>
Updates the database with the specified *row*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_UpdateRecord_1">UpdateRecord(Object, RecordRestriction)</a></td><td>
Updates the database with the specified modeled table *record*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_UpdateRecordWhere">UpdateRecordWhere(DataRow, String, Object[])</a></td><td>
Updates the database with the specified *row* referenced by the specified SQL filter expression and parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_ITableOperations_UpdateRecordWhere_1">UpdateRecordWhere(Object, String, Object[])</a></td><td>
Updates the database with the specified modeled table *record* referenced by the specified SQL filter expression and parameters.</td></tr></table>&nbsp;
<a href="#itableoperations-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />