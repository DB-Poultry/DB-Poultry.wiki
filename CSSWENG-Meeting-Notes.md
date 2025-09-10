> This is where meeting notes from Daily Scrums are recorded by the Scrum Master. 

***

# Daily Scrum - 06-07-2025 

Sprint 1 leftover items are finished and just being worked on for QA. 

All Sprint 2 items are either in progress or for testing. 

Hopefully our client does not use an Apple Silicon Mac because JavaFX sucks on that department.

Note To Self:
-Begin work on preparing my computer to work on UI 
-Maybe it would be useful in the future to have an in-person visit to DB Poultry, if it is possible and when everyone is available.
-For future scrum meetings I will organize them into a more organized template that will track the notes from each team.

***

# Daily Scrum - 06-9-2025

Devs: 
* Still finalizing the views 
* The views are final, just need to code it. 
* No issues with finalizing the views. Just takes time. 

Design: 
* Working the supplies 
* There is already a partial figma mock-up
* JavaFX not working on M1 is final. Thankfully clients are not using M1 Macs

QA:
* Need to re-test the Create Supply record
* Still working on leftover Sprint 1 backlog items to be tested.

***
# Daily Scrum - 06-11-2025

Devs
* Done with all Sprint 2 backlog items
* Zhean will work on backups first
* If we have the time we can begin working on the reports 

QA 
* Still testing
* Progress is slow due to CSNETWK quiz 

Design 
* Same reports as yesterday
* Some adjustments have been made to the existing UI

***
# Daily Scrum - 06-13-2025

Devs
* Finished supply types
* Now working on supply records
* Working on database backup

Design, QA 
* No progress today to prepare for CSNETWK Midterms 


***
# Daily Scrum - 06-14-2025

Devs 
* Still working on database backup. Needs understanding of how to ship the final product. 
* Database backup is presently on hold until Monday. 
* Will work on the shipping process for the application, Zhean will continue wokring on the database backup.
*  

QA
* Now testing supply types submitted by devs
* Will work on remaining three testing items tonight and tomorrow
* Bugs in the test file. 

Design 
* Will grind this weekend
* Will finish the views for supplies this weekend hopefully
* Will send logo draft to client for approval.

There will be a temporary change to the daily scrum, having it at 1PM for Midterms week. Stephen and Justin have classes at this time, so their respective teams will report on their behalf in the meantime. 


***
# Daily Scrum - 06-16-2025

Devs
* None so far.

QA
* No issues encountered so far from testing, but not yet completed.

Design
* Still working on supplies UI. Working on going back to current history after viewing date/supply history

***
# Daily Scrum - 06-17-2025

Devs
* To be updated

QA
* To be updated

Design
* To be updated. 

***
# Daily Scrum - 06-18-2025

Our Sprint 2 presentation will be tomorrow. Fortunately, the backend and most of the front end is complete and we will be able to present a working prototype to sir tomorrow.

Devs
* Packaging is still in progress, but is "almost done."

QA
* Still testing Model, view, and controller for supplies. All sprint 1 backlog items are completed.

Design
* To be updated. 

***
# Daily Scrum - 06-23-2025

This meeting lasted for like 3 minutes which should be a new record or something.

Devs 
* Justin Ching tested mortality rate reports
* Zhean worked on backups but are still on progress. 

QA
* No reports for today. 

Design 
* No reports for today. Was busy with CSMODEL.

***
# Daily Scrum - 06-25-2025

This is our longest meeting and it was like 90% nonsense

Devs 
* Zhean and Jaztin swapped roles.
* Jaztin will work on backup while Zhean will do resting.
* Zhean has carpal tunnel syndrome despite having a split keyboard for whatever reason
*

QA
* Zhean is now doing QA testing.

Design
* View for Generate Reports is done.

***
# Daily Scrum - 06-26-2025

Devs
* Justin Ching opened a new branch and has begun work on controllers for retrieving. 
* Will work soon on mortality rate controller after working on the retrieve controller. 
* SK will work on mortality rate controller tonight.

QA
* Zhean focused on performance testing. He created a plan for the performance test and is trying to generate sample data for performance testing. 
* He will create 1000 dummy data for every table and measure how long it takes to process each CRUD function. 
* His overall goal is to test 2000-10000 data to see and crashes or failures when processing big datasets. 
* Not much coding yet, focused more on planning.
* Stephen will test code on generating reports on mortality rate tonight. 

Design 
* Working on Figma for the mockup final UI. It uses the same file. 
* Suggestions from SK are being implemented on the update supplies. 
* Users will be able to pick an image for a specific supply. Right now there are only placeholder items. 
* They will begin implementing new design choices in their branch. 

***
# Daily Scrum - 06-27-2025

Note to self: Record tests in a docs like in prog.

Devs
* Justin was out the whole day and will work on Retrieve controller tomorrow.
* SK finished mortality rate controller. SK is working on design now
* Jaztin is working on DB backups. Only starting now due to Arch2 midterms.

QA
* All performance tests are looking "amazing." The app is very fast. Noted a 50K data insertion accomplished in 3 seconds.
* Only remaining performance test are flock details.
* Zhen's carpal tunnel got worse

Design
* Still working on mockup ui and selection image for supplies.
* They will research on making selectipn pop ups.

***
# Daily Scrum - 06-28-2025

Starting next week, we will switch to a lighter scrum schedule to having 1:00PM Meetings on Monday, Wednesday, and Friday only. However, all days will still require reports from the different teams in the form of messages in the Discord. 

Devs
* Justin fixed various errors found during testing. Will work on Retrieve Controller soon.
* Primarily fixed errors where functions in mortality rate where functions that returned certain mortality rate attributes returned null. 
* These were primarily fixed using checkers for null values.
* Justin will work on the Retrieve Controller next.
* Jaztin got the DB Backups working. However, is still subject to testing as the DBs are still empty. However, the backups generated correctly.
* SK just finished making controllers for retrieving supplies. 
* They forgot to work on Undo functions for CRUD. Justin will work on this. 

QA
* Zhean finished testing flock details. "It's all good for me." 
* Zhean will compile documentation for the test results. 
* Also Zhean's carpal tunnel finally healed but he think's he'll get neck-down paralysis soon.

Design
* Keisha is working on grids for the display of supplies. 
* Instead of a drop-down menu for supplies, a grid will be displayed for supply icons.
* The grid will be more difficult than the drop-down but it should be managebale.
* Meg will soon work on adding pop-ups for errors and record creation.
***
# Daily Scrum - 06-30-2025

Devs
* Began work on Undo functions. Right now there is one for Create flock. 
* SK finished work on Retrieve Controller. Now open for testing.
* Jaztin added a function for testing DB Backups primarily for restoring a backup. Otherwise it's still for testing. 

QA
* Zhean is done with testing performance and but still working on documenting the testing.

Design 
* SK managed to get supply icon grid working and is reflecting on the back-end side. However, wants to add functionality for adding icons.
* Meg finished making pop-ups for adding, deleting, retrieving supplies. Also for flock details.
* UI will continue working on mockup UI and "umbumming" everything. 
* Also began using CSS to make everything uniform.

***
# Daily Scrum - 07-01-2025

Devs
* Backups are done and g for testing.
* Undo functions for flock details are done. Will continue working on the other undo functions later.

QA
* Just needs to test the pop-ups and the backups. 
* Zhean finished sending the documentation for performance reports. 
* However, Zhean said some minor things need to be changed next sprint.

Design
* Mock UI is going well, and it has been partially implemented in the code. 

***

# Daily Scrum - 07-04-2025 

Devs
* Undo CRUD functions are finished and good for testing.

QA
* Backup testing is also done. So is pop-up testing

Design
* Plenty of edits, especially with the tables. Worked on making the tables look better. 
* They are currently working on making the UI more computer-like instead of computer-based.

***
# Daily Scrum - 07-04-2025 

Note to self: will make docs for testing tomorrow.

Devs 
* SK will be adding undo controllers.

QA
* Finished testing back end for undo functionality.

Design 
* Divided tasks for final mockup UI. 
* Will coordinate with QA to update user flow.


***
# Daily Scrum - 07-08-2025 

Devs 
* Stephen will test undo in GUI side 

QA 
* Undo finished testing but not in GUI 
* Job made a testing doc but all test functions return fail to me for some reason all tests fail for some reason. 
* Zhean said the tests all passed so while I find a fix for this Jaztin will run his own tests. Will try looping in Zen as well. 
* We can also just logic our way into filling these out since Zhean says they passed but that is not ideal

Design 
* Made slight adjustments. Home pages for different Supply and Flock has been removed and will instead default immediately to Create Flock and Create Supply.
* This should not affect our user flow diagrams as all the options are still visible in this screen, so it's functionally the same as the home screens in our temporary UI just with Create functionality as well.

***
# Daily Scrum - 07-011-2025 

Devs
* New backlog item: revising the database to include new constraints to make it faster
* Zhean made all strings a fixed size
* Database needs to be revised to meet client's new requirement of only accounting for the current count.

QA
*

Design
* In the various grids, the functionality to edit counts will be built into the screen instead of having it lead to a separate screen. 
* Pop-ups should say "ok" instead of close. 
* We are doing away with the grid layout in the supplies. as to make space for fucntionaity to edit supplies and view history.

***
# Daily Scrum - 07-18-2025

* Currently working on implementing revisions based on client's comments (i.e. current counts and stuff)
* Zhean finished performance test revisions
* Also finished supply types revisions
* Date constraint revisions are done.
* Zhean will work on implementing chicken feed types
* SK finished supply type controller 
* UI will work on distributing tasks
* Pop ups are not yet finalized. Try to get them finalized on monday. 

***
# Daily Scrum - 07-22-2025

* All developer backlog items are done
* Notifications still need to be implemented 
* SK did most of the implementing of the UI.
* Mockup is finalized and assignments to be done tonight for implementing the UI

content_create_flock_details.fxml + content_create_new_flock.fxml - Keisha 
content_view_flock.fxml - Meg
content_view_flock_details.fxml - Jaztin

***

# Daily Scrum - 7-24-2025

* Meg, Jaztin, and Keisha is done with her part 
* SK needs to connect the UI to the backend 
* SK is working on the notifications. 
* Meg made progress on the user manual but it is not complete yet. 
* Everyone is encouraged to give feedback on the manual.

***

# Daily Scrum - 7-28-2025

* UI is not totally implemented 
* Meg implemented SRS updates a few days ago. Meg and Jaztin will go over it again
* Manual is 90% done
* Presentation is on August 4 instead of this Thursday. 
* Scrum master will work on testing docs tomorrow.

***

# Daily Scrum - 7-29-2025
* UI is in progress with no progress since last meeting. 
* Meg needs help in detailing the database backup section of the manual. 
* Jaztin will help provide the content for that part. 
* Other than that the manual is almost done. 
* SRS is done and ready for testing. 
* Scrum Master's testing doesn't work and all tests constantly fail.

***

# Daily Scrum - 7-31-2025 

* For testing docs, all the tails (aka tests) keep failing for some reason. 
* Manual is still being done but DB backups have been implemented and approved by Zhean
* SK is now working on the flock UI impelmentation.
* Changes to the user flow need to be made
* New backlog item: UI for backups. Will be implemented in Figma.

*** 

# Daily Scrum - 8-01-2025

* Only remaining backlog items are the finalized + backup UI, Testing Docs, and Manual. 
* User Manual is only missing the backup instructions, which is dependent on the backup UI being finalized. 
* Testing Docs will try to be completed tomorrow. 
* We will meet again on Sunday to prepare for our presentation on monday.

*** 

# Daily Scrum - 8-02-2025

* Our presentation is at 2:30PM on monday
* Testing docs is still work in progress. Currently needs expected outputs and descriptions. 
* Keisha finished backup design. SK just needs to connect it.
* 

