On occasion, old tests that aren't actually running anymore will be treated as forever running, adding to the count of running tests tallied at the top of the Blazemeter UI.  This total is the only hint they exist, as they usually cannot be found in the UI.  We shall refer to these as "zombie" tests.

These tests can easily be individually killed via API calls, but in some rare cases, there may be a couple hundred or more zombies to kill.  That would be far too daunting of a manual process, so the Zombie Killer will find all zombies for you, then with your permission, automatically kill them all in one full swoop.  

Another concern this script addresses: Due to the migration process, most tests should have a Master ID, in which case the Master ID terminate API will be sufficient to kill them.  A Master ID may have multiple Session IDs associated with it, but in some cases, there may be old pre-migration tests that only have a Session ID.  These "orphans", for lack of a better word, have no Master ID, so they must be terminated by the Session ID API instead.  The Zombie Killer script hunts these orphans down as well.

All of this happens automatically; you only need to tell it which workspace you want it to hunt through.  It will do the rest!

