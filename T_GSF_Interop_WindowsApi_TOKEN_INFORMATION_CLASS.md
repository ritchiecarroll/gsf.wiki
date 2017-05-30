# WindowsApi.TOKEN_INFORMATION_CLASS Enumeration
 

Win32 TOKEN_INFORMATION_CLASS enumeration.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum TOKEN_INFORMATION_CLASS
```

**VB**<br />
``` VB
Public Enumeration TOKEN_INFORMATION_CLASS
```

**C++**<br />
``` C++
public enum class TOKEN_INFORMATION_CLASS
```

**F#**<br />
``` F#
type TOKEN_INFORMATION_CLASS
```

**JavaScript**<br />
``` JavaScript
GSF.Interop.TOKEN_INFORMATION_CLASS = function();
GSF.Interop.TOKEN_INFORMATION_CLASS.createEnum('GSF.Interop.TOKEN_INFORMATION_CLASS', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenUser">**TokenUser**</td><td>1</td><td>The buffer receives a TOKEN_USER structure that contains the user account of the token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenGroups">**TokenGroups**</td><td>2</td><td>The buffer receives a TOKEN_GROUPS structure that contains the group accounts associated with the token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenPrivileges">**TokenPrivileges**</td><td>3</td><td>The buffer receives a TOKEN_PRIVILEGES structure that contains the privileges of the token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenOwner">**TokenOwner**</td><td>4</td><td>The buffer receives a TOKEN_OWNER structure that contains the default owner security identifier (SID) for newly created objects.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenPrimaryGroup">**TokenPrimaryGroup**</td><td>5</td><td>The buffer receives a TOKEN_PRIMARY_GROUP structure that contains the default primary group SID for newly created objects.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenDefaultDacl">**TokenDefaultDacl**</td><td>6</td><td>The buffer receives a TOKEN_DEFAULT_DACL structure that contains the default DACL for newly created objects.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenSource">**TokenSource**</td><td>7</td><td>The buffer receives a TOKEN_SOURCE structure that contains the source of the token. TOKEN_QUERY_SOURCE access is needed to retrieve this information.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenType">**TokenType**</td><td>8</td><td>The buffer receives a TOKEN_TYPE value that indicates whether the token is a primary or impersonation token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenImpersonationLevel">**TokenImpersonationLevel**</td><td>9</td><td>The buffer receives a SECURITY_IMPERSONATION_LEVEL value that indicates the impersonation level of the token. If the access token is not an impersonation token, the function fails.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenStatistics">**TokenStatistics**</td><td>10</td><td>The buffer receives a TOKEN_STATISTICS structure that contains various token statistics.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenRestrictedSids">**TokenRestrictedSids**</td><td>11</td><td>The buffer receives a TOKEN_GROUPS structure that contains the list of restricting SIDs in a restricted token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenSessionId">**TokenSessionId**</td><td>12</td><td>The buffer receives a DWORD value that indicates the Terminal Services session identifier that is associated with the token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenGroupsAndPrivileges">**TokenGroupsAndPrivileges**</td><td>13</td><td>The buffer receives a TOKEN_GROUPS_AND_PRIVILEGES structure that contains the user SID, the group accounts, the restricted SIDs, and the authentication ID associated with the token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenSessionReference">**TokenSessionReference**</td><td>14</td><td>Reserved.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenSandBoxInert">**TokenSandBoxInert**</td><td>15</td><td>The buffer receives a DWORD value that is nonzero if the token includes the SANDBOX_INERT flag.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenAuditPolicy">**TokenAuditPolicy**</td><td>16</td><td>Reserved.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenOrigin">**TokenOrigin**</td><td>17</td><td>The buffer receives a TOKEN_ORIGIN value.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenElevationType">**TokenElevationType**</td><td>18</td><td>The buffer receives a TOKEN_ELEVATION_TYPE value that specifies the elevation level of the token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenLinkedToken">**TokenLinkedToken**</td><td>19</td><td>The buffer receives a TOKEN_LINKED_TOKEN structure that contains a handle to another token that is linked to this token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenElevation">**TokenElevation**</td><td>20</td><td>The buffer receives a TOKEN_ELEVATION structure that specifies whether the token is elevated.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenHasRestrictions">**TokenHasRestrictions**</td><td>21</td><td>The buffer receives a DWORD value that is nonzero if the token has ever been filtered.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenAccessInformation">**TokenAccessInformation**</td><td>22</td><td>The buffer receives a TOKEN_ACCESS_INFORMATION structure that specifies security information contained in the token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenVirtualizationAllowed">**TokenVirtualizationAllowed**</td><td>23</td><td>The buffer receives a DWORD value that is nonzero if virtualization is allowed for the token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenVirtualizationEnabled">**TokenVirtualizationEnabled**</td><td>24</td><td>The buffer receives a DWORD value that is nonzero if virtualization is enabled for the token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenIntegrityLevel">**TokenIntegrityLevel**</td><td>25</td><td>The buffer receives a TOKEN_MANDATORY_LABEL structure that specifies the token's integrity level.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenUIAccess">**TokenUIAccess**</td><td>26</td><td>The buffer receives a DWORD value that is nonzero if the token has the UIAccess flag set.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenMandatoryPolicy">**TokenMandatoryPolicy**</td><td>27</td><td>The buffer receives a TOKEN_MANDATORY_POLICY structure that specifies the token's mandatory integrity policy.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.TokenLogonSid">**TokenLogonSid**</td><td>28</td><td>The buffer receives the token's logon security identifier (SID).</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS.MaxTokenInfoClass">**MaxTokenInfoClass**</td><td>29</td><td>The maximum value for this enumeration</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Interop">GSF.Interop Namespace</a><br />