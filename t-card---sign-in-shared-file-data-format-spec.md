This does not refer to the roster, which is a static file / database (at least, within the scope of one search/training/meeting).  This refers to the shared dynamic data that gets written and read from both sign-in and t-card programs (and potentially from other programs in the future).

Q: a lot of the dynamic data is copied from the roster data during sign-in, and is therefore 'duplicate' data, i.e. it would be more efficient to just reference a row in the roster; but, if we want the dynamic data to stand on its own in case of connectivity issues or any other breakdown of the referencing process, it probably makes sense to go ahead and duplicate it into the dynamic data...?

The goal of this shared data file should be to accommodate everything needed for the sign-in sheet and also everything needed for the t-card board.

The columns we might need, not necessarily in order:
* last name (string)
* first name (string)
* ID (string) (SAR# - just the digits, or T# for trainees - or NCSO callsign with the '1' prefix, or other agency callsign)
* agency (string? could be enum)
* medical (string? could be enum)
* resource type (string? could be enum - this would be a function of whether they have their specialty stuff (dog, moto, etc) with them at the time - should probably be determined during sign-in)
* team # / team handle (string?)
* status (working, in transit, etc) (string? could be enum)
* human-readable time signed in
* human-readable time signed out
* epoch seconds of time signed in
* epoch seconds of time signed out
* node where they signed in
* node where they signed out