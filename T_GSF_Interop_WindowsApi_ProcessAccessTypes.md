# WindowsApi.ProcessAccessTypes Enumeration
 

Win32 ProcessAccessTypes enumeration.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum ProcessAccessTypes
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration ProcessAccessTypes
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class ProcessAccessTypes
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type ProcessAccessTypes
```

**JavaScript**<br />
``` JavaScript
GSF.Interop.ProcessAccessTypes = function();
GSF.Interop.ProcessAccessTypes.createEnum('GSF.Interop.ProcessAccessTypes', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_TERMINATE">**PROCESS_TERMINATE**</td><td>1</td><td>Enables usage of the process handle in the TerminateProcess function to terminate the process.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_CREATE_THREAD">**PROCESS_CREATE_THREAD**</td><td>2</td><td>Enables usage of the process handle in the CreateRemoteThread function to create a thread in the process.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_SET_SESSIONID">**PROCESS_SET_SESSIONID**</td><td>4</td><td>Sets the session ID.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_VM_OPERATION">**PROCESS_VM_OPERATION**</td><td>8</td><td>Enables usage of the process handle in the VirtualProtectEx and WriteProcessMemory functions to modify the virtual memory of the process.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_VM_READ">**PROCESS_VM_READ**</td><td>16</td><td>Enables usage of the process handle in the ReadProcessMemory function to read from the virtual memory of the process.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_VM_WRITE">**PROCESS_VM_WRITE**</td><td>32</td><td>Enables usage of the process handle in the WriteProcessMemory function to write to the virtual memory of the process.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_DUP_HANDLE">**PROCESS_DUP_HANDLE**</td><td>64</td><td>Enables usage of the process handle as either the source or target process in the DuplicateHandle function to duplicate a handle.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_CREATE_PROCESS">**PROCESS_CREATE_PROCESS**</td><td>128</td><td>Creates a process.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_SET_QUOTA">**PROCESS_SET_QUOTA**</td><td>256</td><td>Sets quota.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_SET_INFORMATION">**PROCESS_SET_INFORMATION**</td><td>512</td><td>Enables usage of the process handle in the SetPriorityClass function to set the priority class of the process.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_QUERY_INFORMATION">**PROCESS_QUERY_INFORMATION**</td><td>1024</td><td>Enables usage of the process handle in the GetExitCodeProcess and GetPriorityClass functions to read information from the process object.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.STANDARD_RIGHTS_REQUIRED">**STANDARD_RIGHTS_REQUIRED**</td><td>983040</td><td>Standard rights required.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.SYNCHRONIZE">**SYNCHRONIZE**</td><td>1048576</td><td>Enables usage of the process handle in any of the wait functions to wait for the process to terminate.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ProcessAccessTypes.PROCESS_ALL_ACCESS">**PROCESS_ALL_ACCESS**</td><td>2033663</td><td>Specifies all possible access flags for the process object.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Interop">GSF.Interop Namespace</a><br />