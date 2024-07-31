Certain features are only accessible to Database Administrators and System Administrators. These usually concern the management of data beyond the scope of a general user, or the management of OCEAN itself.

## Encounters

### Adding an Encounter

Click on **Add New Encounter** in the _Encounters_ page. 

![image](https://github.com/user-attachments/assets/2a93a4dd-328a-4b56-a92f-f4d1427fbdb9)

The page shows a form with entry fields and dropdowns for attributes of an Encounter. See [here]() for data requirements - if these requirements are not upheld, an error is shown on submission of the form.

![image](https://github.com/user-attachments/assets/5312605c-5c52-4e23-a548-d4a60e86f41d)

### Editing an Encounter

To edit an Encounter, navigate to that Encounter via the _Encounters_ page and then click on **Edit**.

![image](https://github.com/user-attachments/assets/8d8f9d63-5161-4e9a-b03a-8948f0b4e936)

A menu is shown of a form with entry fields and dropdowns, pre-populated with the attributes of the Encounter being edited. See [here]() for data requirements - if these requirements are not upheld, an error is shown on submission of the form.

![image](https://github.com/user-attachments/assets/93f8d3e2-2f11-468b-af0e-e40b41de7010)

### Deleting an Encounter

Click on the **Delete** button for the desired Encounter in the _Encounters_ page. Upon clicking this button, a confirmation box appears, on which **OK* should be pressed to confirm the deletion.

![image](https://github.com/user-attachments/assets/e63e754f-e658-4634-961c-759c53a223bf)

**Note:** that all Recordings in an Encounter must first be deleted before deleting the Encounter. Failure to do so is met with an error message.

![image](https://github.com/user-attachments/assets/df69120e-68f0-4654-9de6-9b381d528320)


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