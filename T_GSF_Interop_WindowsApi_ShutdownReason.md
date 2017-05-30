# WindowsApi.ShutdownReason Enumeration
 

Win32 ShutdownReason enumeration.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum ShutdownReason
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration ShutdownReason
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class ShutdownReason
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type ShutdownReason
```

**JavaScript**<br />
``` JavaScript
GSF.Interop.ShutdownReason = function();
GSF.Interop.ShutdownReason.createEnum('GSF.Interop.ShutdownReason', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MAJOR_OTHER">**SHTDN_REASON_MAJOR_OTHER**</td><td>0</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MAJOR_NONE">**SHTDN_REASON_MAJOR_NONE**</td><td>0</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MAJOR_HARDWARE">**SHTDN_REASON_MAJOR_HARDWARE**</td><td>65536</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MAJOR_OPERATINGSYSTEM">**SHTDN_REASON_MAJOR_OPERATINGSYSTEM**</td><td>131072</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MAJOR_SOFTWARE">**SHTDN_REASON_MAJOR_SOFTWARE**</td><td>196608</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MAJOR_APPLICATION">**SHTDN_REASON_MAJOR_APPLICATION**</td><td>262144</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MAJOR_SYSTEM">**SHTDN_REASON_MAJOR_SYSTEM**</td><td>327680</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MAJOR_POWER">**SHTDN_REASON_MAJOR_POWER**</td><td>393216</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MAJOR_LEGACY_API">**SHTDN_REASON_MAJOR_LEGACY_API**</td><td>458752</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_OTHER">**SHTDN_REASON_MINOR_OTHER**</td><td>0</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_NONE">**SHTDN_REASON_MINOR_NONE**</td><td>255</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_MAINTENANCE">**SHTDN_REASON_MINOR_MAINTENANCE**</td><td>1</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_INSTALLATION">**SHTDN_REASON_MINOR_INSTALLATION**</td><td>2</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_UPGRADE">**SHTDN_REASON_MINOR_UPGRADE**</td><td>3</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_RECONFIG">**SHTDN_REASON_MINOR_RECONFIG**</td><td>4</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_HUNG">**SHTDN_REASON_MINOR_HUNG**</td><td>5</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_UNSTABLE">**SHTDN_REASON_MINOR_UNSTABLE**</td><td>6</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_DISK">**SHTDN_REASON_MINOR_DISK**</td><td>7</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_PROCESSOR">**SHTDN_REASON_MINOR_PROCESSOR**</td><td>8</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_NETWORKCARD">**SHTDN_REASON_MINOR_NETWORKCARD**</td><td>0</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_POWER_SUPPLY">**SHTDN_REASON_MINOR_POWER_SUPPLY**</td><td>10</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_CORDUNPLUGGED">**SHTDN_REASON_MINOR_CORDUNPLUGGED**</td><td>11</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_ENVIRONMENT">**SHTDN_REASON_MINOR_ENVIRONMENT**</td><td>12</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_HARDWARE_DRIVER">**SHTDN_REASON_MINOR_HARDWARE_DRIVER**</td><td>13</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_OTHERDRIVER">**SHTDN_REASON_MINOR_OTHERDRIVER**</td><td>14</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_BLUESCREEN">**SHTDN_REASON_MINOR_BLUESCREEN**</td><td>15</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_SERVICEPACK">**SHTDN_REASON_MINOR_SERVICEPACK**</td><td>16</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_HOTFIX">**SHTDN_REASON_MINOR_HOTFIX**</td><td>17</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_SECURITYFIX">**SHTDN_REASON_MINOR_SECURITYFIX**</td><td>18</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_SECURITY">**SHTDN_REASON_MINOR_SECURITY**</td><td>19</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_NETWORK_CONNECTIVITY">**SHTDN_REASON_MINOR_NETWORK_CONNECTIVITY**</td><td>20</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_WMI">**SHTDN_REASON_MINOR_WMI**</td><td>21</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_SERVICEPACK_UNINSTALL">**SHTDN_REASON_MINOR_SERVICEPACK_UNINSTALL**</td><td>22</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_HOTFIX_UNINSTALL">**SHTDN_REASON_MINOR_HOTFIX_UNINSTALL**</td><td>23</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_SECURITYFIX_UNINSTALL">**SHTDN_REASON_MINOR_SECURITYFIX_UNINSTALL**</td><td>24</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_MMC">**SHTDN_REASON_MINOR_MMC**</td><td>25</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_MINOR_TERMSRV">**SHTDN_REASON_MINOR_TERMSRV**</td><td>32</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_FLAG_USER_DEFINED">**SHTDN_REASON_FLAG_USER_DEFINED**</td><td>1073741824</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_FLAG_PLANNED">**SHTDN_REASON_FLAG_PLANNED**</td><td>2147483648</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_UNKNOWN">**SHTDN_REASON_UNKNOWN**</td><td>255</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_LEGACY_API">**SHTDN_REASON_LEGACY_API**</td><td>2147942400</td><td /></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.ShutdownReason.SHTDN_REASON_VALID_BIT_MASK">**SHTDN_REASON_VALID_BIT_MASK**</td><td>3238002687</td><td /></tr></table>

## See Also


#### Reference
<a href="N_GSF_Interop">GSF.Interop Namespace</a><br />