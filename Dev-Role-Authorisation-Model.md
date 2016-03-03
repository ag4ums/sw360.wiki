# SW360 role authorization model

The following table presents the SW360 Role-Authorisation-Model.

The row specifies which action to take, the column the role of the actor. Cell entries specify which entity type can be acted upon.

`group (department)`, `contributor`, `moderator` and `owner` roles are entity specific, `user`, `clearing admin` and `admin` are roles assigned to a user.

|     | business unit | contributor | moderator | owner | user | clearing admin | admin |
| --- | ------------- | ----------- | --------- | ----- | ---- | -------------- | ----- |
| create | - | - | - | - | PCR | PCRL | PCRL |
| read | P | P | P | P | CRL | PCRL | PCRL |
| edit | - | PCRL? | PCRL | PCRL | - | L | PCRL |
| delete | - | - | PCRL | PCRL | - | L | PCRL |
| edit users | - | - | PCRL | PCRL | - | - | PCRL |
| send to clearing | - | - | P | P | - | - | PCRL |
| edit clearing report | - | - | R | R | - | R? | PCRL |
| download OSS sources | - | - | - | - | R | R | R |
| download internal sources | - | R | R | R | - | - | R |

## legend

| acronym | description |
| ------- | ----------- |
| P | project |
| C | component|
| R | release |
| L | license |
| ? | unsure |
