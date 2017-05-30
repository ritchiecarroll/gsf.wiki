# IsamDataFileBase(*T*) Class
 

An abstract class that defines the read/write capabilities for ISAM (Indexed Sequential Access Method) file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.IsamDataFileBase(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Files_IntercomFile">GSF.Historian.Files.IntercomFile</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Files_MetadataFile">GSF.Historian.Files.MetadataFile</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Files_StateFile">GSF.Historian.Files.StateFile</a><br />
**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class IsamDataFileBase<T> : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
where T : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>

```

**VB**<br />
``` VB
Public MustInherit Class IsamDataFileBase(Of T As <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>)
	Implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
generic<typename T>
where T : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
public ref class IsamDataFileBase abstract : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type IsamDataFileBase<'T when 'T : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>> =  
    class
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the records the file contains. This <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> must implement the <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> interface.</dd></dl>&nbsp;
The IsamDataFileBase(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1__ctor">IsamDataFileBase(T)</a></td><td>
Initializes a new instance of the IsamDataFileBase(T) class.</td></tr></table>&nbsp;
<a href="#isamdatafilebase(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_AutoSaveInterval">AutoSaveInterval</a></td><td>
Gets or sets the interval in milliseconds at which the records loaded in memory are to be persisted to disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the file is currently enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_FileAccessMode">FileAccessMode</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> value to use when opening the file.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_FileData">FileData</a></td><td>
Gets the underlying <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> of the file.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_FileDataLock">FileDataLock</a></td><td>
Gets the locking object for the <a href="P_GSF_IO_IsamDataFileBase_1_FileData">FileData</a> stream.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_FileName">FileName</a></td><td>
Gets or sets the name of the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_IsCorrupt">IsCorrupt</a></td><td>
Gets a boolean value that indicates whether the file data on disk is corrupt.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_IsOpen">IsOpen</a></td><td>
Gets a boolean value that indicates whether the file is open.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_LoadOnOpen">LoadOnOpen</a></td><td>
Gets or sets a boolean value that indicates whether records are to be loaded automatically in memory when the file is opened.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_LoadWaitHandle">LoadWaitHandle</a></td><td>
Gets wait handle for loading data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_MemoryUsage">MemoryUsage</a></td><td>
Gets the approximate memory consumption (in KB) of the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_Name">Name</a></td><td>
Gets the unique identifier of the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the file settings are to be saved to the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_RecordsInMemory">RecordsInMemory</a></td><td>
Gets the number of file records loaded in memory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_RecordsOnDisk">RecordsOnDisk</a></td><td>
Gets the number of file records on the disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_ReloadOnModify">ReloadOnModify</a></td><td>
Gets or sets a boolean value that indicates whether records loaded in memory are to be re-loaded when the file is modified on disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_SaveOnClose">SaveOnClose</a></td><td>
Gets or sets a boolean value that indicates whether records loaded in memory are to be persisted to disk when the file is closed.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_SaveWaitHandle">SaveWaitHandle</a></td><td>
Gets wait handle for saving data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the file settings are to be saved to the config file if the <a href="P_GSF_IO_IsamDataFileBase_1_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_Status">Status</a></td><td>
Gets the descriptive status of the file.</td></tr></table>&nbsp;
<a href="#isamdatafilebase(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Close">Close</a></td><td>
Closes the file.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_CreateNewRecord">CreateNewRecord</a></td><td>
When overridden in a derived class, returns a new empty record.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Dispose">Dispose()</a></td><td>
Releases all the resources used by the file.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the file and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the file is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_GetRecordSize">GetRecordSize</a></td><td>
When overridden in a derived class, gets the size of a record (in bytes).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Initialize">Initialize</a></td><td>
Initializes the file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Load">Load</a></td><td>
Loads records from disk into memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_LoadSettings">LoadSettings</a></td><td>
Loads saved settings of the file from the config file if the <a href="P_GSF_IO_IsamDataFileBase_1_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_OnDataLoaded">OnDataLoaded</a></td><td>
Raises the <a href="E_GSF_IO_IsamDataFileBase_1_DataLoaded">DataLoaded</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_OnDataLoading">OnDataLoading</a></td><td>
Raises the <a href="E_GSF_IO_IsamDataFileBase_1_DataLoading">DataLoading</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_OnDataSaved">OnDataSaved</a></td><td>
Raises the <a href="E_GSF_IO_IsamDataFileBase_1_DataSaved">DataSaved</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_OnDataSaving">OnDataSaving</a></td><td>
Raises the <a href="E_GSF_IO_IsamDataFileBase_1_DataSaving">DataSaving</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_OnFileModified">OnFileModified</a></td><td>
Raises the <a href="E_GSF_IO_IsamDataFileBase_1_FileModified">FileModified</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Open">Open</a></td><td>
Opens the file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Read">Read()</a></td><td>
Reads file records from disk if records were not loaded in memory otherwise returns the records in memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Read_1">Read(Int32)</a></td><td>
Reads specified file record from disk if records were not loaded in memory otherwise returns the record in memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Save">Save</a></td><td>
Saves records loaded in memory to disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_SaveSettings">SaveSettings</a></td><td>
Saves settings of the file to the config file if the <a href="P_GSF_IO_IsamDataFileBase_1_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Write">Write(IEnumerable(T))</a></td><td>
Writes specified records to disk if records were not loaded in memory otherwise updates the records in memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Write_1">Write(Int32, T)</a></td><td>
Writes specified record to disk if records were not loaded in memory otherwise updates the record in memory.</td></tr></table>&nbsp;
<a href="#isamdatafilebase(*t*)-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_DataLoaded">DataLoaded</a></td><td>
Occurs when data has been read from disk into memory.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_DataLoading">DataLoading</a></td><td>
Occurs when data is being read from disk into memory.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_DataSaved">DataSaved</a></td><td>
Occurs when data has been saved from memory onto disk.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_DataSaving">DataSaving</a></td><td>
Occurs when data is being saved from memory onto disk.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_Disposed">Disposed</a></td><td>
Occurs when the class has been disposed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_FileModified">FileModified</a></td><td>
Occurs when file data on the disk is modified.</td></tr></table>&nbsp;
<a href="#isamdatafilebase(*t*)-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_IsamDataFileBase_1_DefaultAutoSaveInterval">DefaultAutoSaveInterval</a></td><td>
Specifies the default value for the <a href="P_GSF_IO_IsamDataFileBase_1_AutoSaveInterval">AutoSaveInterval</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_IsamDataFileBase_1_DefaultFileAccessMode">DefaultFileAccessMode</a></td><td>
Specifies the default value for the <a href="P_GSF_IO_IsamDataFileBase_1_FileAccessMode">FileAccessMode</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_IsamDataFileBase_1_DefaultFileName">DefaultFileName</a></td><td>
Specifies the default value for the <a href="P_GSF_IO_IsamDataFileBase_1_FileName">FileName</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_IsamDataFileBase_1_DefaultLoadOnOpen">DefaultLoadOnOpen</a></td><td>
Specifies the default value for the <a href="P_GSF_IO_IsamDataFileBase_1_LoadOnOpen">LoadOnOpen</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_IsamDataFileBase_1_DefaultPersistSettings">DefaultPersistSettings</a></td><td>
Specifies the default value for the <a href="P_GSF_IO_IsamDataFileBase_1_PersistSettings">PersistSettings</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_IsamDataFileBase_1_DefaultReloadOnModify">DefaultReloadOnModify</a></td><td>
Specifies the default value for the <a href="P_GSF_IO_IsamDataFileBase_1_ReloadOnModify">ReloadOnModify</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_IsamDataFileBase_1_DefaultSaveOnClose">DefaultSaveOnClose</a></td><td>
Specifies the default value for the <a href="P_GSF_IO_IsamDataFileBase_1_SaveOnClose">SaveOnClose</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_IsamDataFileBase_1_DefaultSettingsCategory">DefaultSettingsCategory</a></td><td>
Specifies the default value for the <a href="P_GSF_IO_IsamDataFileBase_1_SettingsCategory">SettingsCategory</a> property.</td></tr></table>&nbsp;
<a href="#isamdatafilebase(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#isamdatafilebase(*t*)-class">Back to Top</a>

## Remarks

This ISAM implementation keeps all the records in memory, so it may not be suitable for very large files. Since data is stored in memory using a list, the maximum number of possible supported records will be 2,147,483,647 (i.e., Int32.MaxValue).

See <a href="http://en.wikipedia.org/wiki/ISAM" target="_blank">http://en.wikipedia.org/wiki/ISAM</a> for more information on ISAM files.


## Examples
This example shows a sample implementation of IsamDataFileBase(T): 
```
using System;
using System.Text;
using GSF;
using GSF.IO;
using GSF.Parsing;

class Program
{
    static void Main(string[] args)
    {
        // Create a few test records.
        TestIsamFileRecord r1 = new TestIsamFileRecord(1);
        r1.Name = "TestRecord1";
        r1.Value = double.MinValue;
        r1.Description = "Test record with minimum double value";
        TestIsamFileRecord r2 = new TestIsamFileRecord(2);
        r2.Name = "TestRecord2";
        r2.Value = double.MaxValue;
        r2.Description = "Test record with maximum double value";

        // Open ISAM file.
        TestIsamFile testFile = new TestIsamFile();
        testFile.FileName = "TestIsamFile.dat";
        testFile.Open();

        // Write test records.
        testFile.Write(r1.Index, r1);
        testFile.Write(r2.Index, r2);

        // Read test records.
        Console.WriteLine(testFile.Read(1));
        Console.WriteLine(testFile.Read(2));

        // Close ISAM file.
        testFile.Close();

        Console.ReadLine();
    }
}

class TestIsamFile : IsamDataFileBase<TestIsamFileRecord>
{
    /// 
    /// Size of a single file record.
    /// 
    protected override int GetRecordSize()
    {
        return TestIsamFileRecord.RecordLength;
    }

    /// 
    /// Creates a new empty file record.
    /// 
    protected override TestIsamFileRecord CreateNewRecord(int id)
    {
        return new TestIsamFileRecord(id);
    }
}

class TestIsamFileRecord : ISupportBinaryImage
{
    private int m_index;
    private string m_name;                  // 20  * 1 =  20
    private double m_value;                 // 1   * 8 =   8
    private string m_description;           // 100 * 1 = 100

    public const int RecordLength = 128;    // Total   = 128

    public TestIsamFileRecord(int recordIndex)
    {
        m_index = recordIndex;

        Name = string.Empty;
        Value = double.NaN;
        Description = string.Empty;
    }

    /// 
    /// 1-based index of the record.
    /// 
    public int Index
    {
        get { return m_index; }
    }

    /// 
    /// Name of the record.
    /// 
    public string Name
    {
        get { return m_name; }
        set { m_name = value.TruncateRight(20).PadRight(20); }
    }

    /// 
    /// Value of the record.
    /// 
    public double Value
    {
        get { return m_value; }
        set { m_value = value; }
    }

    /// 
    /// Description of the record.
    /// 
    public string Description
    {
        get { return m_description; }
        set { m_description = value.TruncateRight(100).PadRight(100); }
    }

    /// 
    /// Serialized record length.
    /// 
    public int BinaryLength
    {
        get { return RecordLength; }
    }

    /// 
    /// Serialized record data.
    /// 
    public byte[] BinaryImage
    {
        get
        {
            // Serialize TestIsamFileRecord into byte array.
            byte[] image = new byte[RecordLength];
            Buffer.BlockCopy(Encoding.ASCII.GetBytes(Name), 0, image, 0, 20);
            Buffer.BlockCopy(BitConverter.GetBytes(Value), 0, image, 20, 8);
            Buffer.BlockCopy(Encoding.ASCII.GetBytes(Description), 0, image, 28, 100);

            return image;
        }
    }

    /// 
    /// Deserializes the record.
    /// 
    public int Initialize(byte[] binaryImage, int startIndex, int length)
    {
        if (length >= RecordLength)
        {
            // Deserialize byte array into TestIsamFileRecord.
            Name = Encoding.ASCII.GetString(binaryImage, startIndex, 20);
            Value = BitConverter.ToDouble(binaryImage, startIndex + 20);
            Description = Encoding.ASCII.GetString(binaryImage, startIndex + 28, 100);
        }
        else
            throw new InvalidOperationException("Invalid record size, not enough data to deserialize record"); 

        return RecordLength;
    }

    /// 
    /// String representation of the record.
    /// 
    public override string ToString()
    {
        return string.Format("Name: {0}, Value: {1}, Description: {2}", Name, Value, Description);
    }
}
```


## See Also


#### Reference
<a href="N_GSF_IO">GSF.IO Namespace</a><br />