Transcription of quick notes on whiteboard, combined with notes from Steve's demo, and clarification, in brackets:

- robust
  - [Steve's demo uses semi-real-time database cloning to any number of nodes]
  - re-sync [after one or more nodes was down then comes back up]

- touch-screen outside [apparently Del already gave thumbs up on this part]

- prevent accidental touch changes
  - [combine with change-tracking below?  PIN?  usability considerations?  this could be active confirmation before, during, or after the touch change, i.e. PIN beforehand; require touching a change tab during the change; require a confirmation press after the change]

- change-tracking / logging
  - [several options on a spectrum - left side = no tracking, right side = individual user tracking with PIN or such - need to figure out the right compromise between ease/quickness-of-use and security]

- ability to make changes from inside or outside the trailer [or basically from any node with access and permission]

- also show team status [assignment map, assignment name, radiolog status] on the UI [in a manner that does not take up extra space]

- QA sign-ins also [i.e. find out how to make sure that all humans that show up to the search are represented in the t-card system - this is a problem with the current paper t-card system too]

- multi-task sign-in of people without t-cards [have two sign-in nodes - one for quick sign-ins of folks whose info is already in the system, and one for folks whose info has to be entered, i.e. mutual aid]

- ability to modify the roster database separately, modularly, and plug-and-play into the t-card system easily and often
  - [Steve's demo already uses a separate roster database]

- notification of changes from other nodes [very prominent display that demands the user's attention, maybe flashing over most of the screen, with a ghosted animation of the actual change, until the user acknowledges once, then a smaller flashing until the user acknowledges again, then back to steady state]

- change log / history - how to display?  [ability to track who / which node made what changes and when - basically a revision control setup with tkdiff of any version, probably using ghosted animations to show the changes

- ability to show other non-T-card info - radio log, large map, etc


Non-t-card-specific notes:
- recommend UPS at least for the server
- investigate printing without network - do the printers have a USB plug-in?
  