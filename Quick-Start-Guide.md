# Quick Start Guide

OCEAN is an all-in-one data management web application for use
in the Dolphin Acoustics Vertically Integrated Project at the
University of St Andrews. This document contains a basic guide
for use of OCEAN, and assumes knowledge of the data structures
themselves.  A more comprehensive manual is available on the
GitHub Wiki. 

## Accessing Recordings

Recordings that have been assigned to you are found on the **Home** page.
To access the recording click on the hyperlink in the **Recording** column.
The final column shows the status. If the status is **In Progress** the recording is incomplete.
If the status is **Reviewed** you will be unable to edit it. 
Should you need to edit the recording contact the administrative team.

![alt text](Images/current-assignments.png)

## Working With Recordings

> If the status of a recording is **Reviewed** you will be unable to update it or any of its selections.

The order of operations (detailed below) was devised to prevent data loss and make your life as easy as possible.
Please follow it as closely as possible, and prevent to the best of your ability the use of OneDrive or your personal hard drive for long-term storage of data.

1. Download the recording file
2. Process it in Raven or Raven Lite to create a number of selections
3. Upload all selection WAV files by clicking **Add Selections**
4. Upload the selection table CSV, XLSX or TXT file under the **Selection Table** header*
5. Trace all selection files
6. Upload all traced CSV files*

> \* Any processing of CSV files in spreadsheeting software
> such as MS Excel could change data formats causing the file to be rejected from OCEAN.

> When uploading the selection and contour files, the date and time are extracted from the file names.
> If a mismatch is found a warning is shown in orange text. Before clicking **Upload** make sure you understand why
> the mismatch occurred.

When all data is uploaded, you should see **Confirmed** in the **Confirmation** column of the table.
If a button **Confirm No File Upload** is shown for a selection that means that an annotation from the selection table
was indicated as *Y* (yes) or *M* (maybe) but with no accompanying contour file. If the reason for this disrepancy is a change of
mind about the traceability of the selection, you can simply click the confirmation button. 

When you have finished working with a recording (all selection files, contour files and the selection table have been uploaded and confirmed), click **Flag as Complete** at the top.
This button will not appear if the recording was not assigned to you.
You can use the **Notes** box to document any issues or caveats with the data you have/will upload.
Marking a recording as complete send the recording to the database administration team to review.

## Extracting Data

There are multiple options for extracting data from a recording.

**Download Contour Stats** generates a CSV file with contour statistics for all selections in the recording.

**Download Contour Stats for Encounter** generates a CSV file with contour statistics for all recordings in the encounter.

**Download CTR Files** generates a ZIP folder with generated CTR files for all contour files in the recording.

**Download Contour Files** generates a ZIP folder with the uploaded contour files.

**Download Selection Files** generates a ZIP folder with the uploaded selection files.

Selection tables can be exported by clicking **Download TXT** or **Download CSV**.