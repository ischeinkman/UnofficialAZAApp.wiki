#Preface
Chapter Packs are bundles of chapter information the app uses to download event information and load contact information. They contain 2 parts: a file called "EventFeed.txt" containing event feed information, and a file called "ContactList.csv" (*NOTE: Old versions called "AlephNameSchYAddMailNum.csv"*). The files can either be stored in a .zip file or folder whose name begins with the string "Chapter Pack". 

#Loading Chapter Packs
For old versions of the app, Chapter Packs can be loaded into the app simply by downloading them. The app should detect the new Pack in the Downloads folder and load it by itself. Loaded Chapter Packs are then removed from the Downloads folder. Note that only one Chapter Pack can be loaded at a time; downloading another Chapter Pack will overwrite any previous data.
Starting with dev builds from 11/28, Chapter Packs must be loaded manually. Go to Settings, click Load Chapter Pack, and select the pack to load from the list. The loaded pack will not be deleted. 

#Creating Chapter Packs

##From Scratch
If your chapter does not currently have a Chapter Pack, you will have to create one from scratch. This involves creating an Event Feed, a Contact List, and correctly bundling them into a Chapter Pack. An example is provided in the repository as a framework [here.](https://github.com/ischeinkman/UnofficialAZAApp/tree/master/Chapter%20Pack%20Example)

###EventFeed.txt
EventFeed.txt currently contains only a url to a correctly formatted plain text Event Feed. Events in the feed are split by <item> and attributes are split by \<br/>. The attributes are ordered: 
<br/>Date\<br/>
<br/>Event Name\<br/>
<br/>Event Description\<br/>
<br/>Event Time\<br/>
<br/>Event Location's Name\<br/>
<br/>What to bring to the event\<br/>
<br/>The planner or planners of the event\<br>
<br/>The location to send to Google Maps when the "Directions" button is pressed (usually an address or coordinate)\<br>

An example event feed is located [here.](https://github.com/ischeinkman/UnofficialAZAApp/blob/master/EventFeedExample)

###ContactList.csv
The contact list is a CSV (Comma Separated Values) file containing contact information. Each attribute is separated by a comma, and each contact is separated by a newline. The attributes are ordered: Name,School,Graduation Year (eg 2016),Address (surrounded by quotes),latitude,longitude,email,phone number. Latitude and Longitude are both optional, but without them automatic rides generation will not work.However, the app can calculate latitude and longitude for you if you load the coordinate-less Chapter Pack and then follow the instructions in "From already loaded data."

##From Already Loaded Data
Creating a new Chapter Pack from already loaded data is quite simple. When debug mode is enabled from the Settings, just go to the Settings page and click "Create Chapter Pack". This will generate a Chapter Pack folder containing the currently set Event Feed as well as all current contacts in the app, including ones you put in yourself through the "Add Contact" page. The resultant folder should appear in Download/Generated, and be called the same name as the previously loaded Chapter Pack (or "Chapter Pack" if there no previous exists) with a time stamp at the end. Just send that new updated folder around (or zip it up for convenience)!

