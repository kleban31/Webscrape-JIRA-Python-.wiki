Below is a description of the different files found in the "Code" section.

* Primary Scripts
  * **ScrapeJIRA_ChromeDrive.py**:  Scrapes JIRA and dumps it into a staging JSON file
  * **ins_JIRAData.py**:  Takes information from the staging JSON file and appends it to the SQLite data file
  * **Variables.xml**:  Contains parameters used in the ScrapeJIRA script
  * **ExecJIRAScraping.bat**:  Batch file that calls the first two python scripts listed on this page
* Auxillary
  * **JIRAData.json**:  Staging JSON file.  Info that was collected is placed on here.  It overwrites whatever was there before.  This is just for staging before the info is moved onto the SQLite data file.
  * **JIRATable.sqlite**:  Final data file that contains appended records from each time the script was run.  This file does not initially exist in the repository, but it will be created the first time the script is run.
  * **SqliteToJSON.py**:  Converts the entire SQLite data file into a large JSON file.  Use in case your reporting systems don't use SQLite.
* **ChromeDriver.exe**:  Program used to open up JIRA site.  I chose to use a browser driver because <br>
   * I needed to capture the HTML created by a dynamically formed webpage
   * It assists with the JIRA login process<

