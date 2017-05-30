# AdoDataConnection Class
 

Creates a new <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> from any specified or configured ADO.NET data source.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Data.AdoDataConnection<br />
**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class AdoDataConnection : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Class AdoDataConnection
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class AdoDataConnection : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type AdoDataConnection =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Data.AdoDataConnection = function();

Type.createClass(
	'GSF.Data.AdoDataConnection',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The AdoDataConnection type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection__ctor_1">AdoDataConnection(String)</a></td><td>
Creates and opens a new AdoDataConnection based on connection settings in configuration file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection__ctor_2">AdoDataConnection(String, String)</a></td><td>
Creates and opens a new AdoDataConnection from specified *connectionString* and *dataProviderString*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection__ctor">AdoDataConnection(IDbConnection, Type, Boolean)</a></td><td>
Creates a new AdoDataConnection from specified *connection* and *adapterType*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection__ctor_3">AdoDataConnection(String, Type, Type)</a></td><td>
Creates and opens a new AdoDataConnection from specified *connectionString*, *connectionType*, and *adapterType*.</td></tr></table>&nbsp;
<a href="#adodataconnection-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_AdapterType">AdapterType</a></td><td>
Gets the type of data adapter for configured ADO.NET data source.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a></td><td>
Gets an open <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> to configured ADO.NET data source.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_DatabaseType">DatabaseType</a></td><td>
Gets or sets the type of the database underlying the AdoDataConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_DefaultIsloationLevel">DefaultIsloationLevel</a></td><td>
Gets the default <a href="http://msdn2.microsoft.com/en-us/library/xb2zxexk" target="_blank">IsolationLevel</a> for the connected AdoDataConnection database type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_DefaultTimeout">DefaultTimeout</a></td><td>
Gets or sets default timeout for AdoDataConnection data operations.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_IsJetEngine">IsJetEngine</a></td><td>
Gets a value to indicate whether source database is Microsoft Access.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_IsMySQL">IsMySQL</a></td><td>
Gets a value to indicate whether source database is MySQL.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_IsOracle">IsOracle</a></td><td>
Gets a value to indicate whether source database is Oracle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_IsPostgreSQL">IsPostgreSQL</a></td><td>
Gets a value to indicate whether source database is PostgreSQL.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_IsSqlite">IsSqlite</a></td><td>
Gets a value to indicate whether source database is SQLite.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_IsSQLServer">IsSQLServer</a></td><td>
Gets a value to indicate whether source database is Microsoft SQL Server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_AdoDataConnection_UtcNow">UtcNow</a></td><td>
Gets current UTC date-time in an implementation that is proper for the connected AdoDataConnection database type.</td></tr></table>&nbsp;
<a href="#adodataconnection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_Bool">Bool</a></td><td>
Returns proper <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> implementation for connected AdoDataConnection database type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_Dispose">Dispose()</a></td><td>
Releases all the resources used by the AdoDataConnection object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Data_AdoDataConnection_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the AdoDataConnection object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_EscapeIdentifier">EscapeIdentifier</a></td><td>
Escapes an identifier, e.g., a table or field name, using the common delimiter for the connected AdoDataConnection database type or the standard ANSI escaping delimiter, i.e., double-quotes, based on the *useAnsiQuotes* flag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteNonQuery_1">ExecuteNonQuery(String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the number of rows affected.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteNonQuery">ExecuteNonQuery(Int32, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the number of rows affected.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteReader_2">ExecuteReader(String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and builds a <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteReader_1">ExecuteReader(Int32, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and builds a <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteReader">ExecuteReader(CommandBehavior, Int32, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and builds a <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScalar_1">ExecuteScalar(String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the value in the first column of the first row in the result set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScalar">ExecuteScalar(Int32, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the value in the first column of the first row in the result set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScalar_5">ExecuteScalar(Type, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the value in the first column of the first row in the result set as type *returnType*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScalar_2">ExecuteScalar(Type, Int32, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the value in the first column of the first row in the result set as type *returnType*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScalar_4">ExecuteScalar(Type, Object, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the value in the first column of the first row in the result set as type *returnType*, substituting *defaultValue* if <a href="http://msdn2.microsoft.com/en-us/library/3e77ezy5" target="_blank">Value</a> is retrieved.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScalar_3">ExecuteScalar(Type, Object, Int32, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the value in the first column of the first row in the result set as type *returnType*, substituting *defaultValue* if <a href="http://msdn2.microsoft.com/en-us/library/3e77ezy5" target="_blank">Value</a> is retrieved.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScalar__1_1">ExecuteScalar(T)(String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the value in the first column of the first row in the result set as type *T*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScalar__1">ExecuteScalar(T)(Int32, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the value in the first column of the first row in the result set as type *T*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScalar__1_3">ExecuteScalar(T)(T, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the value in the first column of the first row in the result set as type *T*, substituting *defaultValue* if <a href="http://msdn2.microsoft.com/en-us/library/3e77ezy5" target="_blank">Value</a> is retrieved.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScalar__1_2">ExecuteScalar(T)(T, Int32, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the value in the first column of the first row in the result set as type *T*, substituting *defaultValue* if <a href="http://msdn2.microsoft.com/en-us/library/3e77ezy5" target="_blank">Value</a> is retrieved.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScript">ExecuteScript(TextReader)</a></td><td>
Executes the given SQL script using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ExecuteScript_1">ExecuteScript(String)</a></td><td>
Executes the given SQL script using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Data_AdoDataConnection_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the AdoDataConnection object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_Guid_1">Guid(Guid)</a></td><td>
Returns proper <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> implementation for connected AdoDataConnection database type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_Guid">Guid(DataRow, String)</a></td><td>
Retrieves <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> from a <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> field based on database type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_ParameterizedQueryString">ParameterizedQueryString</a></td><td>
Creates a parameterized query string for the underlying database type based on the given format string and parameter names.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_AdoDataConnection_ReloadConfigurationSettings">ReloadConfigurationSettings</a></td><td>
Forces a reload of cached configuration connection settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_RetrieveData_1">RetrieveData(String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the first <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> of result set, if the result set contains at least one table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_RetrieveData">RetrieveData(Int32, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the first <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> of result set, if the result set contains at least one table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_RetrieveDataSet_1">RetrieveDataSet(String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> that may contain multiple tables, depending on the SQL statement.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_RetrieveDataSet">RetrieveDataSet(Int32, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> that may contain multiple tables, depending on the SQL statement.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_RetrieveRow_1">RetrieveRow(String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the first <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> in the result set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_AdoDataConnection_RetrieveRow">RetrieveRow(Int32, String, Object[])</a></td><td>
Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the first <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> in the result set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_AdoDataConnection_ToDataProviderString">ToDataProviderString</a></td><td>
Generates a data provider string for the given connection type and adapter type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#adodataconnection-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#adodataconnection-class">Back to Top</a>

## Remarks
Example connection and data provider strings:
&nbsp;<table><tr><th>Database type</th><th>Example connection string / data provider string</th></tr><tr><td>SQL Server</td><td>ConnectionString = "Data Source=serverName; Initial Catalog=databaseName; User ID=userName; Password=password"<br /> DataProviderString = "AssemblyName={System.Data, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089}; ConnectionType=System.Data.SqlClient.SqlConnection; AdapterType=System.Data.SqlClient.SqlDataAdapter"</td></tr><tr><td>Oracle</td><td>ConnectionString = "Data Source=tnsName; User ID=schemaUserName; Password=schemaPassword"<br /> DataProviderString = "AssemblyName={Oracle.DataAccess, Version=2.112.2.0, Culture=neutral, PublicKeyToken=89b483f429c47342}; ConnectionType=Oracle.DataAccess.Client.OracleConnection; AdapterType=Oracle.DataAccess.Client.OracleDataAdapter"</td></tr><tr><td>MySQL</td><td>ConnectionString = "Server=serverName; Database=databaseName; Uid=root; Pwd=password; allow user variables = true"<br /> DataProviderString = "AssemblyName={MySql.Data, Version=6.3.6.0, Culture=neutral, PublicKeyToken=c5687fc88969c44d}; ConnectionType=MySql.Data.MySqlClient.MySqlConnection; AdapterType=MySql.Data.MySqlClient.MySqlDataAdapter"</td></tr><tr><td>SQLite</td><td>ConnectionString = "Data Source=databaseName.db; Version=3; Foreign Keys=True; FailIfMissing=True"<br /> DataProviderString = "AssemblyName={System.Data.SQLite, Version=1.0.99.0, Culture=neutral, PublicKeyToken=db937bc2d44ff139}; ConnectionType=System.Data.SQLite.SQLiteConnection; AdapterType=System.Data.SQLite.SQLiteDataAdapter"</td></tr><tr><td>SQLite (Mono native driver)</td><td>ConnectionString = "Data Source=./databaseName.db; Version=3; Foreign Keys=True; FailIfMissing=True"<br /> DataProviderString = "AssemblyName={Mono.Data.Sqlite, Version=4.0.0.0, Culture=neutral, PublicKeyToken=0738eb9f132ed756}; ConnectionType=Mono.Data.Sqlite.SqliteConnection; AdapterType=Mono.Data.Sqlite.SqliteDataAdapter"</td></tr><tr><td>Access / OleDB</td><td>ConnectionString = "Provider=Microsoft.Jet.OLEDB.4.0; Data Source=databaseName.mdb"<br /> DataProviderString = "AssemblyName={System.Data, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089}; ConnectionType=System.Data.OleDb.OleDbConnection; AdapterType=System.Data.OleDb.OleDbDataAdapter"</td></tr><tr><td>ODBC Connection</td><td>ConnectionString = "Driver={SQL Server Native Client 10.0}; Server=serverName; Database=databaseName; Uid=userName; Pwd=password"<br /> DataProviderString = "AssemblyName={System.Data, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089}; ConnectionType=System.Data.Odbc.OdbcConnection; AdapterType=System.Data.Odbc.OdbcDataAdapter"</td></tr></table>&nbsp;
Example configuration file that defines connection settings: 
```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="categorizedSettings" type="GSF.Configuration.CategorizedSettingsSection, GSF.Core" />
  </configSections>
  <categorizedSettings>
    <systemSettings>
      <add name="ConnectionString" value="Data Source=localhost\SQLEXPRESS; Initial Catalog=MyDatabase; Integrated Security=SSPI" description="ADO database connection string" encrypted="false" />
      <add name="DataProviderString" value="AssemblyName={System.Data, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089}; ConnectionType=System.Data.SqlClient.SqlConnection; AdapterType=System.Data.SqlClient.SqlDataAdapter" description="ADO database provider string" encrypted="false" />
    </systemSettings>
  </categorizedSettings>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5" />
  </startup>
</configuration>
```


## See Also


#### Reference
<a href="N_GSF_Data">GSF.Data Namespace</a><br />