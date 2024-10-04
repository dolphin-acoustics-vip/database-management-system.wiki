OCEAN currently has a number of automated tests that prevent faulty code from entering the production environment. Automated tests, however, do not cover all combined aspects, nor the user interface, of OCEAN. This is the manual for OCEAN's system integration testing. It is recommended that all tests are re-done each time major updates are released. Smaller changes can be tested individually in the afflicted area.

|Tester|Test|Description|
|---|---|---|
|Administrator|Insert recording|Create a new recording by uploading a recording file|
|Administrator|Change recording file|In an already created recording, delete and upload a new recording file|
|Administrator|Assign recording|Assign a recording to two users (you may do this whilst creating and/or updating a recording), check the assignments were made|
|Administrator|Unassign recording|Unassign an assigned recording|
|Administrator|Delete a recording|Delete a recording (with a recording file and assignment), verify the file and assignment were removed alongside the recording|
|General|Upload selection files|In a recording with no selections, upload a number of selections, verify the records are created and files uploaded|
|General|Upload selection files (already exist)|In a recording with a number of selections, attempt to upload selection files with selection numbers that already exist|
|General|Upload selection files (regex failure)|Attempt to upload a selection file with no valid filename, check the upload window is invalid, enter a selection number, and then upload once revalidated|
|General|Upload contour files|In a recording with selections, upload a number of contour files, verify all the contour files are uploaded|
|General|Upload contour files (no selection)|Attempt to upload a contour file for a selection that does not exist|
|General|Upload contour files (regex failure)|Attempt to upload a contour file with no valid filename, check the upload window is invalid, enter a selction number, and then upload once revalidated|
|General|Delete contour files|Delete a contour file|
|General|Delete selections|Delete selections using the checkboxes|
|General|Download selection files|Download all selection files in a recording (should download as a zip)|
|General|Download contour files|Download all contour files in a recording (should download as a zip)|
|General|Download ctr files|Download all ctr files in a recording (should download as a zip), ensure only CTR files are downloaded for uploaded contours, verify the CTR files work as required in distination software|
|General|Verify spectogram and contour plots|Check a spectogram and contour plot graph are generated in a selection with both a selection file and contour file|
|General|Verify spectogram plot|Check a spectogram is generated in a selection with only a selection file (no contour file)|


The following success criteria are defined for manual testing. Points (i) to (iii) concern simple uploading and downloading of files. Point (iv) concerns calculations. Points (v) to (vii) concern ensuring synchronisation between the database and filespace despite changing metadata. These success criteria are unpacked in more detail on the Wiki along with a detailed testing instruction plan:
(i)	Insert, extract, and delete a number of recording files.
(ii)	Insert, extract, and delete a large number of selection and contour files.
(iii)	Insert, extract, and delete selection table files (in txt and csv).
(iv)	Extract contour statistics (both for individual recordings and encounters as a whole).
(v)	Alter species metadata and verify all files are successfully moved.
(vi)	Alter recording metadata and verify all files are successfully moved.
(vii)	Alter selection metadata and verify all files are successfully moved.
(viii)	Ensure datahub and health centre reflect all changes made prior.

