On occasion, old tests that aren't actually running anymore will be treated as forever running, adding to the count of running tests tallied at the top of the Blazemeter UI. This total is the only hint they exist, as they usually cannot be found in the UI. We shall refer to these as "zombie" tests.

These tests can easily be individually killed via API calls, but in some rare cases, there may be a couple hundred or more zombies to kill. That would be far too daunting of a manual process, so the Zombie Killer will find all zombies for you, then with your permission, automatically kill them all in one full swoop.

Another concern this script addresses: Due to the migration process, most tests should have a Master ID, in which case the Master ID terminate API will be sufficient to kill them. A Master ID may have multiple Session IDs associated with it, but in some cases, there may be old pre-migration tests that only have a Session ID. These "orphans", for lack of a better word, have no Master ID, so they must be terminated by the Session ID API instead. The Zombie Killer accounts for this possibility.

All of this happens automatically; you only need to tell it which workspace you want it to hunt through. It will do the rest!

## Prerequisites:
* This program was written in Python 3, so make sure to install it, instead of trying to run it in Python 2.
* The following libraries must be installed (via `pip`):
    * `requests`
    * `requests-auth`
    * `logging`
    * `time`
    * `re`
    * `os`
    * `json`
    * 'pyqt5'
* In the same directory `zombie_tests.py` resides in, there must be a file named `api-key.json` which includes your Blazemeter API key and secret key.  You may use the sample `api-key.json` file included, in which case, simply enter your keys within the respective quotes " ". 

## How to Use It:
1. Run `GUI.py`.
2. When prompted, enter the ID of the workspace that has zombie tests running in it.
3. The app will check all running tests, then identify which running tests which haven't been updated within the last week's worth of time -- these are clearly zombies.  It will then show you:
   * How many zombies have Master IDs.
   * How many Session IDs are associated with those Master IDs (which will be killed when the masters are killed).
   * How many zombie Session IDs have no Master ID associations.

4. You're now given a total of zombies and prompted to continue or not.  **This is the point of no return**, so make sure you're certain you're ready to kill all tests listed before clicking "yes"!  Click "no" to restart the app from the beginning, or "exit" to quit. 
5. The program will now kill all tests previously listed, displaying each one at a time.
    * It will first kill all zombies with Master IDs via the masters terminate API.
    * It will then kill all zombies which have Session IDs, but no Master IDs, via the sessions terminate API.
6. Some tests may fail to terminate, especially if R&D needs to terminate them from the database.  
7. You're done!  Go back and refresh the Blazemeter UI.  You should now see a much more reasonable active tests count!

## Problems?
* Verify your API keys in `api-key.json`!
* For any kill commands that failed, check the responses captured in the terminal.  These zombies must be killed by R&D.