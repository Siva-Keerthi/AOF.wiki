# Requirements:

**First Tab**:

Folder and Script view
can create/edit folder/script files
No ability to create/edit script contents
Ability to trigger execution with various options like browser etc
a small sub view showing the last execution results for selected script with browser/platform based results

**Second Tab:**

ability to create/edit test set
Ability to trigger execution with various options like browser etc

**Third Tab:**

Run list -> List of feature set -> list of features with platform/browser specific status -> pup up with detailed results (extent reports?)

**Fourth Tab:**

Platform/Browser based analysis on how many scripts passed/failed in which platform/browser and which are they? (Yet to make details on this)


_UI -> Angular_

_Backend -> Express (Node.js)_

_DB to store scripts results etc -> Mongo_

**Proposed Execution Flow:**
- Script/Test Set triggered in web UI with options like browser etc..
- The details are sent to express service which enters the appropriate details in the DB
- Then express triggers the automation framework binary with all the options as arguments
- The number of automation framework instance triggered is same as the number of scripts in the trigger. In other words, the automation framework should be thread safe and should function without issues when multiple instances are triggered
- The number of maximum instances that can be created should be configuable in express
- Express should create test/testset id appropraitely and pass it to the framework binary
- The framework binary needs to be configured to use a report-helper that will be provided with this tool
- The report helper will have a init method to which the test/testid will be passed along with the server location where the tool is hosted
- report-helper init will mark a test case start 
- report-helper will be having convinience method for reporting script step stats like PASS, FAIL, etc
- These convinence methods notifies the tool of each step status eaither at each step or end of the script
- In the end of the script, the report-helper's endTest method, marks the test case as complete
- All the methods of the report-helper send appropriate information to the express tool which inturn updates the DB accordingly. It also calculates the completion and status of Test Script/Set

_**Need to think if the following can be improved:**_
- **Web UI keeps polling express tool for the status of currently selected test script/set in the 'Third' tab**
- **Express queries DB and sends the appropriate status back to UI**
- **Angular updates UI with the new values from express**