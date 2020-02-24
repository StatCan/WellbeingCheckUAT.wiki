## Version:
 Well-being Check 1.0.8

## System Requirement:
Support iOS and Android  
* iOS version will be available on TestFlight
* Android version will be available on [Github]( https://github.com/StatCan/wellBeingCheck/tree/master/Deployment) 

This for the release of the testers that use android version of the application.
In order to download the file you need to have a GitHub account : 

1.	Uninstall the previous version of Well-being Check 
2.	Please click on the link  Android download 
3.	Click on the download button 
4.	You need to accept the access to the download folder
5.	The file will be saved in the download folder of your phone
6.	Browse to the download folder (My files\download\WellBeingCheck-1-0-8-signed.apk) 
7.	Click on the wellbeing check file to install. 

## Addition:
* Language toggle in setting page
* EQ language linked to Language in setting page 
* Saving the number of Notification
* Saving Waketime and bed time  
* remove back button from setting screen top left
* password validation with regular expression (min 8 characters, at least 1 upper case, at least 2 lower case, at least one special character)
* password information (?) has been added to help users enter strong password 


## Bug fixes: 
[Fixed ](https://github.com/StatCan/wellBeingCheck/issues/72) Entry Flow #72:

[Fixed ](https://github.com/StatCan/wellBeingCheck/issues/73) Settings Menu #73:
 (exclude terms and conditions link)

[Fixed ](https://github.com/StatCan/wellBeingCheck/issues/71) App Home page #71: 

* Statistics Canada banner should not be on home page.
* App icon is missing from upper left corner
* Start button text should be "START YOUR SURVEY"

[Fixed ](https://github.com/StatCan/wellBeingCheck/issues/73)  Contact Us Menu #70

* Name of menu needs to be revised to Contact us
* Statistics Canada banner at top of screen is too large, and also blurry
* Menu should appear on white background, not app homepage background
* App logo missing from top left corner
* Language toggle missing from top right corner
* Content in menu is incorrect (missing email address, website address). Please update to match UX design.
* "Return" option should be present at bottom right of screen, not top left as "back"
* phone, email, and website address should be tap to open (Not included in this release)


[Fixed ](https://github.com/StatCan/wellBeingCheck/issues/69) Information Menu #69:

* name of menu needs to be revised to Information. Icon needs to be updated as well, as noted in homepage issue. (Not included)
* Statistics Canada banner too wide, also blurry
* app logo missing from upper left hand corner
* language toggle missing from upper right corner (Not Included in this release)
* "Return" option should be at bottom right of screen, not top left as currently presented with "back"
* Content should be presented on white background, not app home screen background
* Content is missing. needs to include FAQ and Getting started information. (Not Included in this release)

[Fixed ](https://github.com/StatCan/wellBeingCheck/issues/67) App Flow, second entry #67

* When opening app for second and subsequent times
* splash page should be visible for 3 seconds (not Included in this release)
* Password page shows up second
General:
* Statistics Canada banner is too wide, also blurry
* Canada banner missing from bottom of page - must be included on both splash page and password page (not included)
* App icon should be presented on password page
* Language toggle missing on password page (not Included in this release)

[Fixed ](https://github.com/StatCan/wellBeingCheck/issues/66) Settings menu - customize notifications #66:

Revisions to notification settings currently do not save. 
Once you exit the notification menu and re-enter, they are back to the default.

[Fixed ](https://github.com/StatCan/wellBeingCheck/issues/59) Notification Strategy - not respecting settings #59

Notification settings are set to receive 1 notification between 8:00 and 21:00.
I received 6 notifications at the following times:

14:00
15:00
15:00
16:00
21:00
00:00

[Fixed ](https://github.com/StatCan/wellBeingCheck/issues/29) Return to homepage after submit #29

* Pressing "submit" after completing questionnaire needs to return respondent to home page. 
* Thank you memo to be displayed on homepage for 3 seconds. (Exclude the thank you message)


## Note: 
* Notification are set to 2 days only
* There is no need to add a ticket to UAT for a feature not delivered yet. 

 
 




