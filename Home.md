## Features to be added:
Show participants
 
Show location

Jump to a particular day.

Hide things that happened in the past. (optionally)

People tab; participants in session listings are links

Filter by:
* track
* type
* location
* text search
* featured? (optional feature?)



Check for and incorporate changes to schedule.

Notify me when items I am watching are updated.

Show me a list of things that I have starred on my personal schedule.

Somehow cache schedule etc. on device, can access offline

Quick reference and other info

Google-like search that includes both schedule and QR

Click on location, get to appropriate hotel map

## Why are we proposing to replace KonOpas?

The "Refresh Data" functionality in KonOpas is broken. It depends on applicationCache and the web manifest, features which have been
deprecated and are now being removed from major browsers. 

KonOpas has no notion of session duration, and thus cannot accurately tell the user if sessions conflict, or which sessions are over.

Why a complete re-write, rather than fixing these problems in KonOpas?-- KonOpas does not use any JavaScript framework. Thus it requires
thousands of lines of code to do things that could be done very succinctly in a few lines of code with the use of a modern framework. The
code has poor separation of concerns throughout, and a dearth of comments. Thus, it is, frankly, an unmaintainable mess. We can re-create the functionality we need, starting from scratch, in a fraction of time it would require to master an understanding of the existing codebase.
 