# Timesheet data formats

__WARNING: early draft!__

A few basic formats seem to be:
* a "timesheet" is an exhaustive description of the hours worked by
  * a given (list of) worker(s)
  * within a given date range
  * for one or more specific projects
* a timesheet entry can denote any of the following (we will need a "union" data format):
  * "duration": one of possibly several amounts of time spent by a given worker on a given date on a given project
  * "period": one of possibly several periods of time (with start and end time) by a given worker on a given date on a given project
  * "periods": one entry could represent a main start time, a main end time, and several break start/end times, this boiling down to multiple periods, interleaved with breaks
  * "period with breaks total" not sure if we need this one but it sounds possible that someone would log "I worked 9:00 to 17:00 and took a total of 45 minutes of breaks throughout the day"

# Our personal systems
## Angus
* Date
* Task
* Time Spent

## Victor
* Date
* Hours
* Project
* Task

## Michiel
* Date
* Project
* Hours (one total number for that day, usually rounded to whole hours, sometimes to half hours)
* Comment
