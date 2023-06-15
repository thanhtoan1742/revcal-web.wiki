revcal web client aims to implement 2 features of the revcal application:
- A calendar interface for planning (similar to google calendar).
- A calendar interface for reviewing.

### Terminology
- Block of time: self explained. A block of time has a starting point and
a ending point.
- Event: a block of time filled with a plan or an activity. TODO: change
this terminology to 'activity'.
- Free time: a block of time that is not filled with any event.
 

## Planning
The core idea of planning is to let user have a place where they can put all events
down. User can see their schedule quickly and easily. When an event starts, user 
should be notified.

Planning lets user:
- Put down todos, events, plan or anything that occupies a block of time a head.
    - Feature: let user chooses a block of time, adds description to that block. 
    The description includes title, and body. More fields might be added in the
    future.
    - Feature: notify user when the the event starts.

The UI of calendar lets user *easily* check their schedule.

## Reviewing
Reviewing lets user review a past event, block of time to rate the how they spent
their time. The goal of reviewing past event is to help user figure out what went
right or wrong in how they used their time. The review let user attack a score to
an event on multiple aspects. For now, 2 main aspects are happiness and efficiency.
- Feature: select a past event and rate the event.
   - Event are rated on multiple aspect, each aspect has their own score, and note.
- Feature(low priority): color code event base on score.

## Marking
There are many blocks of time in a user schedule that is not occupied by any event.
These block are free time. How free time is spent should also be rated for reviewing.
- Feature: Select a block of free time in the past and add description, ratings of
how the block are used. The block is first turn from free time to an event






