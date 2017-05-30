# GSF.Data Namespace
 

Contains extension functions used to simplify and standardize database access.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a></td><td>
Creates a new <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> from any specified or configured ADO.NET data source.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_DataExtensions">DataExtensions</a></td><td>
Defines extension functions related to database and SQL interaction.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_DataRowExtensions">DataRowExtensions</a></td><td>
Static extension methods for <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> that will automatically type cast fields to the desired value. This is superior to DataSetExtensions.dll because if the field type does not exactly match in that case, a cast exception occurs.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_DataSetEqualityComparer">DataSetEqualityComparer</a></td><td>
Equality comparer for <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> objects.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Data_DataSetExtensions">DataSetExtensions</a></td><td>
Defines extension functions related to <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> instances.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Data_DatabaseType">DatabaseType</a></td><td>
Specifies the database type underlying an <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a>.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Data_DataType">DataType</a></td><td>
Data types available to a <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> object.</td></tr></table>&nbsp;
