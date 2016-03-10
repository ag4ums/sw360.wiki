## General

The concept of moderation is good for two things:

* to cope with a large number of potential edits on documents. 
* to allow every user to propose edits.

Allowing every user to edit opposed to propose edits would lad to a large number of changes, potentially, not making everyone happy. As such, the changes should be reviewed by an experienced person and can be then approved.

## Application Flow

A user changes a moderated document, which are component, release, project and todo's of licenses (and the white list):

* The user switches in edit mode and applies a change.
* The user submits the change by clicking "Update ..."
* The application checks, if there is sufficient permissions
* For sufficient permissions, see here: https://github.com/siemens/sw360portal/wiki/Dev-Role-Authorisation-Model
* If the permissions do not allow the edit right away, a moderation request is created.

### Technical Description: Creating a Moderation Request

If a moderation requests needs to be created, because the user does not have sufficient permissions:

* The request goes through the stack, for example: project portlet, project handler, project database handler.
* Then the project database handler checks for permissions using `makePermission()` (`DocumentPermission` is the base class, then `ProjectPermissions` is the referring here for projects) and `isActionAllowed()`.
* For moderation requests, we assume that this action is not allowed. Then, the `ProjectModerator` is called (see package `...sw360.datahandler.entitlement`).
* This class (which is part of the project service) creates a thrift client to the moderation service (also on the backend) and creates a moderation request using this client.

Every moderation request is created using the thrift-based API.

### Technical Description: Writing a Moderation Request to the Database

The generation of moderation request is performed by the moderation service. The moderation service handles incoming request in the following way:

* The requests arrives in the `ModerationDatabaseHandler`.
* This handler writes the request to the database.

#### Creation Details in the Service

The handler writes one moderation request per user and document. If a moderation request from the same user for the same document exists, added moderation requests are merged. Or, the request is new either with a new user, new document or both, then the moderation request is created.

Each moderation requests has recipients, the moderators. The moderation database handler selects the moderators depending on the document type, which are usually the creator of the document and the listed moderators for this document. See details in the `ModerationDatabaseHandler` class. At the same location the check for deletion is performed. 

#### What is in the database?

The moderation request is a document in the couchdb. Technically, the moderation requests holds the affected document as field where the values is a nested JSON dictionary.

The following screen shot shows an example for a moderation request for a project.

![Example Moderation Request in Database](https://raw.githubusercontent.com/wiki/siemens/sw360portal/images/036-oss-sw360-20160310-screenshot-moderation-reqeust-document-example.png)


### Evaluating the Moderation Request

On the moderation portlet all moderations will be shown, for which the user is a moderator.
Only open moderation requests can be selected. Approved and declined moderation requests will only be shown.
On selecting the moderation requests both documents (original and the updated out of the moderation request) will be compared in the `merge.jsp` and all differences will be shown to the moderator. This is done via tags such as the `sw360:CompareProject`-tag. while opening the detailed view of the moderation request the logged in moderator will be assigned to this requests so that no other moderator can edit the moderation request.

the following actions are possible:
* accept request: the differences will be accepted and written to the DB via `ProjectService`
* Remove Me from Moderators: the moderation requests is pending again and the logged in moderator will be removed from the moderation list
* decline request: the moderation requests will be set to `REJECTED` and still shown in the list
* Postpone request: the moderation requests will be still assigned to the logged in moderator and state will be still `in progress`
* cancel: the moderation request assignment is removed and and will be still shown in the moderation request list
