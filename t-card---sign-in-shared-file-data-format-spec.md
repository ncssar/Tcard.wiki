This does not refer to the roster, which is a static file / database (at least, within the scope of one search/training/meeting).  This refers to the shared dynamic data that gets written and read from both sign-in and t-card programs (and potentially from other programs in the future) during the scope of a search activity.

Q: a lot of the dynamic data is copied from the roster data during sign-in, and is therefore 'duplicate' data, i.e. would it be more efficient to just reference a row in the roster; but, if we want the dynamic data to stand on its own in case of connectivity issues or any other breakdown of the referencing process, it probably makes sense to go ahead and duplicate it into the dynamic data...?

The goal of this shared data file should be to accommodate everything needed for the sign-in sheet and also everything needed for the t-card board.

The ordered list of columns/cells of the shared interface file (CSV format) are:
1) ID (string) (SAR# - just the digits, or T# for trainees - or Sheriff's callsign with the '#-letter-# format, or other agency callsign)
2) name as last, first (string)
3) agency (string or enum)
4) resource type (list of comma separated items, string or enum) The list contains those specialty items (dog, moto, etc) with them at the search - will be determined during sign-in.  The list also contains capabilities of the searcher (EMT - medical, LD - leader)
5) signed-in date/time (string) human-readable 
6) signed-out date/time (string) human-readable, Set to 0 prior to being signed-out
7) total time at event (string - hours) Set to 0 prior to being signed-out
8) epoch seconds of time signed-in (float) (representing the human-readable version)
*) epoch seconds of time signed-out (float) (representing the human-readable version)
10) cell-phone number for the searcher (string)
11) status or the searcher at this event (SIGNED-IN, ON-TCARD, RM-TCARD, SIGNED-OUT) (string or enum)

Procedure:
Lines are added to the bottom of the file for each user sign-in. No re-ordering of lines will occur in the file.
A new sign-in for the previously entered member will create a new line at the bottom of the file only after the previous session has been signed-out.