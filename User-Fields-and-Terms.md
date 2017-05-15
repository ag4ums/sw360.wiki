## Enumerations

### General SW360 Thrift

#### Software Mainline States

| Value  | Description.  |
|---|---|
| OPEN   | Not decided so far  |
| MAINLINE   | Organisation or person thinks that use of this software is recommended, which included multiple versions.  |
| SPECIFIC   | The software is not recommended in general, but for special use case or for this particular version it is acceptable.  | 
| PHASE_OUT   | The software has issues, please consider removing it soon, if in use.   |
| DENIED   | Software which is not allowed for use. For example, software that does not have licensing. |

#### Moderation States

| Value  | Description  |
|---|---|
| PENDING | Not opened so far.  |
| APPROVED | A person who has received the moderation request (which could be creator of the document, a clearing admin, a moderator, etc.) has approved the moderation request. It could be deleted then. |
| REJECTED | A person who has received the moderation request (which could be creator of the document, a clearing admin, a moderator, etc.) has rejected the moderation request.  | 
| INPROGRESS | A person who has received the moderation request (which could be creator of the document, a clearing admin, a moderator, etc.) has opened / viewed the moderation request, but did not decide. |

#### Visibility 

| Value  | Description  |
|---|---|
| PRIVATE | Only visible by creator (and admin which applies to all visibility levels). |
| ME_AND_MODERATORS | Visible by creator and moderators. |
| BUISNESSUNIT_AND_MODERATORS | All users of the same group and the moderators. | 
| EVERYONE | Every user who is logged into the system. |

#### Verification State

| Value  | Description  |
|---|---|
| NOT_CHECKED | ? |
| CHECKED  | ? |
| INCORRECT  | t.b.d. | 

#### Software Mainline States

| Value  | Description.  |
|---|---|
| OPEN   | Not decided so far  |
| MAINLINE   | Organisation or person thinks that use of this software is recommended, which included multiple versions.  |
| SPECIFIC   | The software is not recommended in general, but for special use case or for this particular version it is acceptable.  | 
| PHASE_OUT   | The software has issues, please consider removing it soon, if in use.   |
| DENIED   | Software which is not allowed for use. For example, software that does not have licensing. |

### Attachments

#### AttachmentType

| Value  | Description.  |
|---|---|
| DOCUMENT |   |
| SOURCE |   |
| DESIGN  |   |
| REQUIREMENT  |   |
| CLEARING_REPORT  |   |
| COMPONENT_LICENSE_INFO_XML  |   |
| COMPONENT_LICENSE_INFO_COMBINED  |   |
| SCAN_RESULT_REPORT  |   |
| SCAN_RESULT_REPORT_XML  |   |
| SOURCE_SELF  |   |
| BINARY  |   |
| BINARY_SELF  |   |
| DECISION_REPORT  |   |
| LEGAL_EVALUATION  |   |
| LICENSE_AGREEMENT  |   |
| SCREENSHOT  |   |
| OTHER  |   |
