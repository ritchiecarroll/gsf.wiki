# GSF.Data.Model Namespace
 

Contains classes and attributes used for model based database access.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_Model_AmendExpressionAttribute">AmendExpressionAttribute</a></td><td>
Defines an attribute that will request amendment of a table name or field list with the specified text.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_Model_FieldNameAttribute">FieldNameAttribute</a></td><td>
Defines an attribute that will allow a custom field name for a modeled table instead of using the property name.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_Model_NonRecordFieldAttribute">NonRecordFieldAttribute</a></td><td>
Defines an attribute that will mark a property to not be serialized as a record field.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_Model_PrimaryKeyAttribute">PrimaryKeyAttribute</a></td><td>
Defines an attribute that will mark a property as a primary key field for a modeled table.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a></td><td>
Marks a method as a specific <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a> for a modeled table.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a></td><td>
Defines a parameterized record restriction that can be applied to queries.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_Model_RootQueryRestrictionAttribute">RootQueryRestrictionAttribute</a></td><td>
Defines an attribute that will mark a modeled table with a record restriction that applies to all query functions for modeled <a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T)</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_Model_SearchableAttribute">SearchableAttribute</a></td><td>
Defines an attribute that will mark a property as a searchable field for a modeled table.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_Model_TableNameAttribute">TableNameAttribute</a></td><td>
Defines an attribute that will allow a custom table name for a modeled table instead of using the class name.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T)</a></td><td>
Defines database operations for a modeled table.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_Model_UseEscapedNameAttribute">UseEscapedNameAttribute</a></td><td>
Defines an attribute that will request use of the escaped name of a modeled identifier, i.e., a table or field name. Typically needed when identifier names are reserved SQL key words.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Data_Model_ITableOperations">ITableOperations</a></td><td>
Defines a common interface for implementations of <a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T)</a>.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Data_Model_AffixPosition">AffixPosition</a></td><td>
Locations for target expression amendment application.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a></td><td>
Record operations for modeled tables.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Data_Model_SearchType">SearchType</a></td><td>
Represents types of searches available for <a href="T_GSF_Data_Model_SearchableAttribute">SearchableAttribute</a>.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Data_Model_StatementTypes">StatementTypes</a></td><td>
Statement types for amendment application.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Data_Model_TargetExpression">TargetExpression</a></td><td>
Target expressions for amendment application.</td></tr></table>&nbsp;
