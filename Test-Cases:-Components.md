**TC01: Add a component and release with vendor present**

Step | Action | Result
---:|:-----|:----
1 | Sign In with a known user | User successfully signed in and _Home_ page is displayed
2 | Click on _Components_ tab | _Components_ page is displayed
3 | Click _Add Component_ | _New Component_ page is displayed with mandatory fields marked with red star
4 | Fill in a component _Name_ and _Categories_ and click _Add Component_ | The page remain the same and the message _You are editing the original document._ is displayed
5 | Click _Add Release_	| The page changes to _New Release Edit_ page
6 | Fill in a release _Version_ and _CPE ID_ | Values are entered in the fields
7 | Click _Add Release_	| The page remain the same and the message _You are editing the original document._ is displayed
8 | Click _Vendor_ field | _Search Vendor_ dialog is displayed
9 | _Search_ for a Vendor, select it and click _Select_ | Dialog is closed and selected Vendor is added under _Vendor_ field
10 | Click on _Attachments_ link | _Attachments_ page is displayed
11 | Click on _Add Attachment_ | _Upload Attachment_ dialog is displayed
12 | Click _Browse_ and select the attachment | File name is displayed in the dialog
13 | Click _Upload_ button | The file is uploaded and dialog is closed. Also the attached file is listed in the _Attachment_ page
14 | Change the _Attachment type_ to real type, e.g. _Source file_ if it is a source file | Type changed successfully
15 | Click _Update Release_ | _Release updated successfully!_ message is displayed
16 | Click on _Components_ tab | The new component should be added to the components list (e.g. filter by _Keyword Search_)

**TC02: Modify a component and release with vendor present**

Step | Action | Result
---:|:-----|:----
1 | Search for an existing component (e.g. created in TC01) and click _Edit_ | _You are editing the original document_ message is displayed  
2 | Execute steps 5-16 from TC01

**TC03: Add and modify a component and release with all fields filled in**

Step | Action | Result
---:|:-----|:----
1 | Sign In with a known user | User successfully signed in and _Home_ page is displayed
2 | Click on _Components_ tab | _Components_ page is displayed
3 | Click _Add Component_ | _New Component_ page is displayed with mandatory fields marked with red star
4 | Fill in all editable fields under _Basic Information_ | Values are entered in the fields 
5 | Click _Add Component_ | The page remain the same and the message _You are editing the original document._ is displayed
6 | Click _Add Release_	| The page changes to _New Release Edit_ page
7 | Fill in all editable fields under _Release Summary_ and _Release Repository_ | Values are entered in the fields
8 | Click _Add Release_	| The page remain the same and the message _You are editing the original document._ is displayed
9 | Click on _Linked Releases_ link | _Linked Releases_ page displayed successfully
10 | _Click to add Releases_ | _Search Release_ dialog is displayed
11 | Click _Search by name_ and _Select_ a release to be added | Dialog is closed and selected release is displayed under _Linked Releases_ section
12 | Click on _Clearing Details_ link | _Clearing Details_ dialog is displayed
13 | Fill in all editable fields | Values are entered in the fields
14 | Click on _Attachments_ link and upload a file | File attached successfully
15 | Click _Update Release_ | _Release updated successfully!_ message is displayed
16 | Check all fields of the release under _Summary_, _Linked Releases_, _Clearing Details_ and _Attachments_ | Values are filled in correctly
17 | Click _Edit_ button, modify some fields and _Update Release_ | Values are updated successfully

**TC04: Add a new release to an existing component**

**TC05: Delete a component that is first linked to a project and then not, and a project**

**TC06: Add a new attachement to an existing release**

**TC07: Delete an attachement from an existing release**

**TC08: Duplicate an existing release**

**TC09: Search for and create a new vendor for a new release**
