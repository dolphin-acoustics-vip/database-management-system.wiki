
## Administration Portal

> [Access level](/Home#user-access-levels) 2 or higher

View, insert, update and delete administrative data. See below more more specific information on individual elements of the *administration portal*.

### Archive Mode

View the program in a historical state. Use the selector to choose a time at which to view the database. Insert, update and delete actions are disabled in archive mode.

> Note: the time of archive mode is dependent on the server, not the client. Regardless of where the app is being accessed from, the time must be entered in GMT (or BST during Summer) rather than your local timezone.

#### Soft Delete

All file deletion in OCEAN is done with soft delete. This entails that the file itself is not deleted, but rather hidden from view in the live application state. When in archive mode, deleted files can be downloaded as if you were viewing the application in a live state. If an unexpected error occurs in archive mode when accessing files this is likely because the filespace was cleaned. See [filespace tool](#filespace-tool) for more information on cleaning the filespace.

### Filespace Tool

> [Access level](/Home#user-access-levels) 1

Manage the filespace to keep it healthy. 

#### Storage

Storage statistics are broken down into **system** and **filespace**. System statistics show the total, used and free space of the server on which OCEAN is hosted. Filespace statistics show the total size of the filespace.

Follow the link *manage trash* to view all files that have been deleted from OCEAN. You have the option to permanently delete these files. Doing this will cause errors when trying to download these deleted files in [archive mode](#archive-mode).

#### Invalid Links

An invalid link is one where the metadata of a file exists in the database but its link to the filespace is wrong (or right but the file was removed from the filespace). To resolve an invalid link follow the information given under the **Resolve** heading of the table. The cause of an invalid link may be:

- A file was renamed or moved on the server without using OCEAN
- The database was manually edited without using OCEAN

*Invalid deleted links* are the same as invalid links, but refer to softly-deleted data that no longer has a valid link to a file.

#### Orphaned Files

An orphaned file is one where there exists a file in the filespace with no corresponding metadata in the database. To resolve an orphaned file, delete it using the link under the **Resolve** heading of the table. This will *permanently* delete the file, so you may wish to download it first onto your system. The cause of an orphaned file may be:

- A file was renamed or moved on the server without using OCEAN
- The database was manually edited without using OCEAN

Oftentimes an *invalid link* will have a corresponding *orphaned file*.

### Logging Tool

> [Access level](/Home#user-access-levels) 1

OCEAN logs all changes to the filespace and any errors that occur. Each log item is associated to the current logged in user. The top 200 lines can be viewed in the browser, or the entire log file downloaded at once with the **Download** link.

### User Management Tool

> [Access level](/Home#user-access-levels) 1

Insert, update or delete users. All fields in the table below can be set when adding a new user (by clicking on **Add New User**) or updating an existing user (by clicking on **View** for a particular user). Below are all the fields that pertain to a user. Note that *login ID* can not be changed after insertion.

|Field|Description|
|---|---|
|Login ID|The login ID for the user (usually an email associated with their single-sign on)|
|Status|Either *Active* or *Inactive* (can be toggled when editing a user)
|Name|The name of the user|
|Expiry|The date after which the user will become deactivated (defaults to one year from the data of creation)|
|Access level|The [access level](/Home.md#user-access-levels) (determines the permissions of the user)|

>Note: *Inactive* users are shown at the bottom of the table with a red background.

#### Adding a New User

Users log in using single-sign on. The *login ID* must match to the ID provided by the single-sign on service. This will usually be the email address associated with the user (including the domain).

For a user to gain access to OCEAN they must be added to the whitelist on the apache server (which requires access to the backend) and be added to the user database through the OCEAN user interface. Failure to complete both of these steps will result in revoked access to OCEAN.

### Data Sources

A [data source]() can be inserted, updated or deleted using the menu provided. 

A filter is provided to limit the data sources visible in the table. To insert a new data source, click **Add New Data Source** above the table. To view or update a data source, click the **View** button for the respective row in the table. To delete a data source, click the **Delete** button for the respective row in the table.

### Recording Platforms

A [recording platform]() can be inserted, updated or deleted using the menu provided.

A filter is provided to limit the recording platforms visible in the table. To insert a new recording platform, click **Add New Recording Platform** above the table. To view or update a recording platform, click the **View** button for the respective row in the table. To delete a recording platform, click the **Delete** button for the respective row in the table.

### Species

A [species](/Data-Pipeline.md#species) can be inserted, updated or deleted using the menu provided.

A filter is provided to limit the species visible in the table. To insert a new species, click **Add New Species** above the table. To view or update a species, click the **Edit** button for the respective row in the table. To delete a species, click the **Delete** button for the respective row in the table.

## Encounters

### Inserting an Encounter

Click on **Add New Encounter** in the _Encounters_ page. 

The page shows a form with entry fields and dropdowns for attributes of an Encounter. Click [here](/Data-Pipeline.md#encounter) for data requirements - if these requirements are not upheld, an error is shown on submission of the form.

### Updating an Encounter

To update an Encounter, navigate to that Encounter via the table on the _Encounters_ page and then click on **Edit Encounter**.

A menu is shown of a form with entry fields and dropdowns, pre-populated with the attributes of the Encounter being edited. Click [here](/Data-Pipeline.md#encounter) for data requirements - if these requirements are not upheld, an error is shown on submission of the form.

### Deleting an Encounter

Click on the **Delete** button for the desired Encounter in the table on the _Encounters_ page. You may need to confirm the deletion if a popup appears.

**Note:** that all Recordings in an Encounter must first be deleted before deleting the Encounter. This is enforced by OCEAN.

## Recordings

### Adding a Recording

Navigate to an _Encounter View_ page for an encounter for which you want to add a recording. There exists a menu allowing for the creating of a recording. All data integrity requirements ([here]()) must be followed - failure to do so it met with an error message.

The recording can also be assigned to a user via a [user dropdown menu](). This is not required and can be done later when editing a recording.

![image](https://github.com/user-attachments/assets/d848f4db-f196-476f-801b-bcb675c9e186)

### Editing a Recording

Administrators have a number of responsibilities with regards to a Recording. These can all be completed in a _Recording View_ page.

#### Reviewing

Change the Recording's status to 'Reviewed' using the **Mark as Complete** button or 'On Hold' with the **Reject** button under the Review section. See [here]() for more information about a recording status, as well as when it should be updated.

![image](https://github.com/user-attachments/assets/25ccfec4-3f1d-4320-9106-24fb1a305f94)

#### Assigning Users

Use the **Search Users** dropdown field to create a new Assignment for a particular User for the Recording (see [Assignments]()). Once a User is assigned their name and login IDs appear in a table below the dropdown. In the table there are two options:
* **Flag as Completed** or **Remove Completed Flag** to toggle the assignment completion status.
* **Unassign User** to remove the Assignment from the User and Recording.

![image](https://github.com/user-attachments/assets/65cfd9d9-d4c5-4cd3-8fc7-84b541f8f367)


#### Recording Summary

See metadata fields of the Recording including the **Start Date**, **Number of selections** (dynamic), and **Number of recordings** (unchangeable), and **Notes**. The start date is unable to be changed, and the notes box can be modified and updated using the **Update Notes** button below.

The following buttons are available for extracting data:
* **Download Contour Stats for Encounter**: download a [Contour Statistics]() file for all Selections and Recordings in the Encounter.
* **Download Contour Stats**: download a [Contour Statistics]() file for all Selections in the Recording.
* **Recalculate Contur Statistics**: re-run data extraction and contour statistic calculations from all uploaded [Contour Files]().
* **Download CTR Files**: download the all [CTR Files]() for the Recording, automatically generated from each [Contour File]() in a compressed folder. 
* **Download Contour Files**: download all [Contour Files]() uploaded to the Recording.
* **Download Selection Files: download all [Selection Files]() uploaded to the Recording.

## Data Hub

The Data Hub is a page on which you can see a number of statistics relating to the overall functionality of OCEAN.

### Filters
Upon the selection of a filter, all statistics on the page are refreshed, and limited only to the selected filters.
* Date range: filter by a historical time period (in days, months, or years) or select a particular date to view data statistics from.
* Select individual species: use the checkbox to limit the results to one or more species.
* User filter: begin typing to search users and limit the statistics to those pertaining to a particular user.

### Selection Statistics
A number of statistics pertaining to selections:

|Statistic|Description|
|---|---|
|Selections uploaded|The number of selection files that have been uploaded|
|Contours uploaded|The number of contour files that have been uploaded|
|Annotation rejection rate|The rate of times the `traced` value of a selection has differed from its `annotation` (e.g. annotation is `Y` and traced `False`. If an annotation is `M`, regardless of the trace being `True` or `False`, it is not counted as a rejection)

#### Traced Contours
A number of statistics pertaining to the status of individual selections, broken down by species. Note that filtering by species (above) will impact this table by only showing species in the table that have been selected.

|Statistic|Description|
|---|---|
|Traced|The number of selections that have been traced (note this refers to whether they have been confirmed or not)|
|Deactivated|The number of selections that have been deactivated|
|Not traced|The number of selections that have been created but not yet traced (note this refers to whether they have not been confirmed yet|

#### Number of Uploaded Selection and Contour File Contributions
A bar graph over time showing Selection File and Contour File uploads for different species (see legend). 

### User Contributions

#### Species Aggregate Traces
A line graph showing the aggregate of traces for a particular species over time. Note that the aggregate count begins at 0 as at the date range selected in the filter. It will not necessarily be indicative of the overall number of traces if the date range is set to begin after the first trace was done.

The date of a trace is assumed to be the date of which the contour file was uploaded.

#### Selection File Contributions By User
A broken down summary of selection file uploads for each user.

#### Contour File Contributions By User
A broken down summary of contour file uploads for each user.

### Recordings and Assignments

#### Recording Statistics
A summary of all recordings broken down by species (rows) and recording status (columns). The `Progress` column is a measure of the number of recordings that have been reviewed in comparison to the total number of recordings for each species.

#### Unassigned Reccordings
All recordings that have been created but not yet assigned to a user. The table is not shown if there are no unassigned recordings. Access the recording by clicking the hyperlink in the `Recording` column.

#### Completed Recrordings
All recordings that have been reviewed and marked as complete by an administrator. The table is not shown if there are no complete recordings for the selected filters. Access the recording by clicking the hyperlink in the `Recording` column.

#### On Hold Recordings
Recordings that have been rejected by an administrator. The table is not shown if there are no complete recordings for the selected filters. Access the recording by clicking the hyperlink in the `Recording` column.

#### Assignment Statistics
A broken down summary by species of all assignments that have been made for recordings. 

|Statistic|Description|
|---|---|
|Assignments|Total number of assignments for a species (total of `Open Assignments` and `Completed Assignments`)|
|Open Assignments|Total number of assignments that have not yet been completed for a species|
|Completed Assignments|Total number of assignments that have been completed for a species (note this does not necessarily refer to whether they have been reviewed by an administrator)|

#### Current Open Assignments
A table of all recordings which are in progress (i.e. they have been assigned however not yet completed nor reviewed by an administrator). Access the recording by clicking the hyperlink in the `Recording` column. Note that the number of recordings in this table should correspond with the total count of the `Open Assignments` table above.


## Health Centre
A page displaying a metric of the health of all data in OCEAN.


### Filters
Upon the selection of a filter, all statistics on the page are refreshed, and limited only to the selected filters.
* Date range: filter by a historical time period (in days, months, or years) or select a particular date to view data statistics from.
* Select individual species: use the checkbox to limit the results to one or more species.
* User filter: begin typing to search users and limit the statistics to those pertaining to a particular user.

### Health Score

The health score is a percentage describing any issues apparent in the database. An aim should be to have as high a health score as possible.

The following impact the health score:
* **No selection file**: when a selection is created but no selection file uploaded.
* **Abandoned selections**: when a selection is created but not confirmed.

A detailed list of all selections with issues (above) is given below the health score. A button is provided for each recording to give easy access to those selections.