Note: The event calendar does not implement all of [RFC 5545](https://tools.ietf.org/html/rfc5545). It attempts to provide enough event functionality to work with standard calendaring programs like Google Calendar, Apple Calendar and Microsoft Outlook. 

### Table of Contents

1. [Event property summary] (#event-property-summary)
1. [jCal example] (#jcal-example)
1. [iCal example] (#ical-example)
1. [Full property definitions] (#full-property-definitions)
  1. [uid](#uid)
  1. [recurrence-id](#recurrence-id)
  1. [created](#created)
  1. [last-modified](#last-modified)
  1. [dtstamp](#dtstamp)
  1. [sequence](#sequence)
  1. [freq](#freq)
  1. [interval](#interval)
  1. [dtstart](#dtstart)
  1. [dtend](#dtstart)
  1. [byday](#byday)
  1. [bymonthday](#bymonthday)
  1. [bymonth](#bymonth)   
  1. [bysetpos](#bysetpos)   
  1. [count](#count) 
  1. [until](#until)
  1. [exdate](#exdate)
  1. [summary](#summary)
  1. [description](#description)
1. [Determining if an event has an occurrence on a given date] (#determining-if-an-event-has-an-occurrence-on-a-given-date)
1. [List event occurrences for a given date] (#list-event-occurrences-for-a-given-date)
1. [Load an event] (#load-an-event)
1. [New Event] (#new-event)
1. [Update an event] (#update-an-event)
  1. [Non-repeating event] (#non-repeating-event)
  1. [Repeating event] (#repeating-event)
    1. [This instance only] (#this-instance-only)
    1. [This and future] (#this-and-future)
    1. [All occurrences] (#all-occurrences)
1. [Updating A Repeating Event Test Scenarios] (#updating-a-repeating-event-test-scenarios)
1. [Design Decisions] (#design-decisions)


### Event Property Summary
| Prop                            | Type                | Required                   | Constraints                                           | Example
| ------------------------------- | ------------------- | ---------------------------| ----------------------------------------------------- | ------------------- 
| [uid](#uid)                     | string              | Required                   | A UUID with "@domain" appended to it                  | "c8f7f2fd-4216-4e3b-8e38-c17190472651@domain.com"
| [recurrence-id](#recurrence-id) | date-time           | Required for instance only | Must include tzid                                     | ICAL representation: RECURRENCE-ID;TZID=America/Los_Angeles:20141102T090000
| [created](#created)             | date-time           | Required                   | An ISO UTC date-time string                           | "2014-11-01T17:00:00Z"
| [last-modified](#last-modified) | date-time           | Required                   | An ISO UTC date-time string                           | "2014-11-01T17:00:00Z"
| [dtstamp](#dtstamp)             | date-time           | Required                   | An ISO UTC date-time string                           | "2014-11-01T17:00:00Z"
| [sequence](#sequence)           | integer             | Required                   | >= 0                                                  | 0                   
| [freq](#freq)                   | string              | Optional                   | One of: daily,weekly,monthly,yearly                   | "daily"             
| [interval](#interval)           | integer             | Optional                   | >= 1                                                  | 2                   
| [dtstart](#dtstart)             | date-time           | Required                   | Must include tzid                                     | ICAL representation: DTSTART;TZID=America/Los_Angeles:20141101T090000
| [dtend](#dtstart)               | date-time           | Required                   | Must include tzid, must be > dtstart                  | ICAL representation: DTEND;TZID=America/Los_Angeles:20141101T100000
| [byday](#byday)                 | array of strings    | Optional                   | Pos or neg INT with 2-char day code                   | ["mo", "2tu"]       
| [bymonthday](#bymonthday)       | array of integers   | Optional                   | For each element x, 1 <= x <= 31                      | [1,15]              
| [bymonth](#bymonth)             | array of integers   | Optional                   | For each element x, 1 <= x <= 12                      | [1,6]               
| [bysetpos](#bysetpos)           | integer             | Optional                   | -1 or an integer between 1 and 4 (inclusive)          | 1                   
| [count](#count)                 | integer             | Optional                   | >= 1, until not present                               | 2                   
| [until](#until)                 | string              | Optional                   | An ISO date-time string, > dtStart, count not present | "2014-11-01T17:00:00Z"
| [exdate](#exdate)               | date-time           | Optional                   | Must include tzid.                                    | ICAL representation: EXDATE;TZID=America/Los_Angeles:20141102T090000
| [summary](#summary)             | string              | Optional                   | "My summary"                                          |
| [description](#description)     | string              | Optional                   | "Longer text goes in the description field"           |

### jCal Example

    {
      "_id" : "5899182e1e1157919349134db9005873",
      "_rev" : "1-2bc7c31235b0091946e066b217147aff",
      "type" : "event",
      "vevents" : [
        [ "vevent",
          [
            ["uid", {}, "text", "c8f7f2fd-4216-4e3b-8e38-c17190472651@domain.com"],
            ["sequence", {}, "integer", 0],
            ["created", {}, "date-time", "2014-11-01T08:00:00Z"],
            ["last-modified", {}, "date-time", "2014-11-01T17:00:00Z"],
            ["dtstamp", {}, "date-time", "2014-11-01T17:00:01Z"],
            ["dtstart",
              {"tzid" : "America/Los_Angeles"},
              "date-time",
              "2014-11-01T09:00:00"
            ],
            ["dtend",
              {"tzid" : "America/Los_Angeles"},
              "date-time",
              "2014-11-01T10:00:00"
            ],
            ["summary", {}, "text", "Event summary"],
            ["description", {}, "text", "A longer description"],
            ["rrule",
              {},
              "recur",
              {"freq": "DAILY", "count" : 5}
            ],
            ["exdate",
              {"tzid" : "America/Los_Angeles"},
              "date-time",
              "2014-11-04T09:00:00"
            ],
            ["exdate",
              {"tzid" : "America/Los_Angeles"},
              "date-time",
              "2014-11-05T09:00:00"
            ]
          ],
          []
        ],
        [ "vevent",
          [
            ["uid", {}, "text", "c8f7f2fd-4216-4e3b-8e38-c17190472651@domain.com"],
            ["sequence", {}, "integer", 0],
            ["created", {}, "date-time", "2014-11-01T09:30:00Z"],
            ["last-modified", {}, "date-time", "2014-11-01T09:30:00Z"],
            ["dtstamp", {}, "date-time", "2014-11-10T09:30:00Z"],
            ["recurrence-id",
              {"tzid" : "America/Los_Angeles"},
              "date-time",
              "2014-11-02T09:00:00"
            ],
            ["dtstart",
              {"tzid" : "America/Los_Angeles"},
              "date-time",
              "2014-11-02T11:00:00"
            ],
            ["dtend",
              {"tzid" : "America/Los_Angeles"},
              "date-time",
              "2014-11-02T12:00:00"
            ],
            ["summary", {}, "text", "Exception event"],
            ["description", {}, "text", "Exception description"]
          ],
          []
        ]
      ]
    }

### iCal Example

    BEGIN:VCALENDAR
    PRODID:-//Scripted Motion//EventCalendar//EN
    VERSION:2.0
    CALSCALE:GREGORIAN
    BEGIN:VEVENT
    UID:c8f7f2fd-4216-4e3b-8e38-c17190472651@domain.com
    SEQUENCE:0
    CREATED:20141101T080000Z
    LAST-MODIFIED:20141101T170000Z
    DTSTART;TZID=America/Los_Angeles:20141101T090000
    DTEND;TZID=America/Los_Angeles:20141101T100000
    RRULE:FREQ=DAILY;COUNT=5
    EXDATE;TZID=America/Los_Angeles:20141104T090000,20141105T090000
    SUMMARY:Event summary
    DESCRIPTION:A longer description
    DTSTAMP:20150124T155214Z
    END:VEVENT
    BEGIN:VEVENT
    UID:c8f7f2fd-4216-4e3b-8e38-c17190472651@domain.com
    SEQUENCE:0
    CREATED:20141101T093000Z
    LAST-MODIFIED:20141101T093000Z
    RECURRENCE-ID;TZID=America/Los_Angeles:20141102T090000
    DTSTART;TZID=America/Los_Angeles:20141102T110000
    SUMMARY:Exception event
    DTSTAMP:20150124T155214Z
    END:VEVENT
    END:VCALENDAR

### Full Property Definitions

#### UID
Description: A persistent, globally unique identifier for the event.

Type: String

Constraints: Required field. Must be a UUID with "@domain" appended to it.

Example: c8f7f2fd-4216-4e3b-8e38-c17190472651@domain.com


#### RECURRENCE-ID
Description: This property is used in conjunction with the "UID" and "SEQUENCE" properties to identify a specific instance of a recurring event. The property value is the original "DTSTART" generated by the main event's rrule. Recurrence-id is never modified even if the dtstart for the instance is changed.

Type: date-time

Constraints: Must include a timezone identifier.

Example:

ICAL representation: RECURRENCE-ID;TZID=America/Los_Angeles:20141102T090000.

JCAL Representation:

```
[ "recurrence-id",
  {"tzid" : "America/Los_Angeles"},
  "date-time",
  "2014-11-02T09:00:00"
]
```

#### CREATED
Description: The date-time when the event was initially created.

Type: date-time

Constraints: Required field. Must be an ISO date-time string.

Example: "2014-11-01T17:00:00Z"


#### LAST-MODIFIED
Description: The date-time when the event was last modified.

Type: date-time

Constraints: Required field. Must be an ISO date-time string.

Example: "2014-11-01T17:00:00Z"


#### DTSTAMP
Description: We don't specify a METHOD right now, so dtstamp is equivalent to last-modified.

Type: date-time

Constraints: Required field. Must be an ISO date-time string.

Example: "2014-11-01T17:00:00Z"


#### SEQUENCE
Description: Sequence is a version number for the event. It should be incremented whenever the date, time, or duration of one or more instances change. The sequence value should not be incremented when the only properties that are changed are those not having to do with date, time, or duration. Increment sequence whenever any of the following properties are modified:

* dtstart

* freq

* interval

* count

* until

* byday

* bymonth

* bymonthday

* bysetpos

Type: Integer

Constraints: Required field. Value must be >= 0

Example: 0


#### FREQ
Description: The unit of time used to determine how often the event repeats.

Type: String

Constraints: One of the following strings: daily, weekly, monthly, yearly

daily: The event repeats every [interval] days  
weekly: The event repeats every [interval] weeks   
monthly: The event repeats every [interval] months   
yearly: The event repeats every [interval] years   

Example: daily


#### DTSTART
Description: The start of the event. If the event repeats, dtstart is the start of the first occurrence.

Type: date-time

Constraints: Must include a timezone identifier.

Example:

ICAL representation: DTSTART;TZID=America/Los_Angeles:20141102T090000.

JCAL Representation:

```
[ "dtstart",
  {"tzid" : "America/Los_Angeles"},
  "date-time",
  "2014-11-02T09:00:00"
]
```

#### DTEND
Description: The end of the event. If the event repeats, dtend is the end of the first occurrence.

Type: date-time

Constraints: Must include a timezone identifier.

Example:

ICAL representation: DTEND;TZID=America/Los_Angeles:20141102T100000.

JCAL Representation:

```
[ "dtend",
  {"tzid" : "America/Los_Angeles"},
  "date-time",
  "2014-11-02T10:00:00"
]
```


#### INTERVAL
Description: A multiplier for freq. The event will repeat every interval * freq.

Type: An integer

Constraints: >= 1

Example: 2 (with a freq of daily, becomes every other day)


#### BYDAY
Description: The day(s) of the week on which the event should repeat. The value consists of an optional occurrence number (1-4, -1) followed by a mandatory 2-character day code. If no occurrence number is given, the event repeats every week on the given day. 

Type: An array of strings.

Constraints: Each element consists of an optional integer in the range 1-4 (inclusive) or -1 followed by a mandatory 2-digit character code

Occurrence Number: 1, 2, 3, 4, -1  
Character Codes: su, mo, tu, we, th, fr, sa

Examples: [su], [2su, 2we]


#### BYMONTHDAY
Description: The day(s) of the month on which an event repeats.

Type: An array of integers.

Constraints: Each integer must be in the range 1-31 (inclusive)

Example: [1,15]


#### BYMONTH
Description: The month(s) in which an event repeats.

Type: An array of integers

Constraints: Each element must be an integer in the range 1-12 (inclusive)

Examples: [3], [6,7,8]


#### BYSETPOS 

Description: Specifies the instances of a multi-BYDAY occurrence to use each INTERVAL. It must be used in conjunction with a BYDAY rule.

Type: Integer

Constraints: Must be -1 or an integer between 1 and 4 (inclusive). -1 means the last occurrence. 1,2,3,4 mean the first, second, third or fourth occurrence.

Example: 3

BYSETPOS RRULE Examples: <br> 
The 3rd instance of Tuesday, Wednesday or Thursday, in each month for the next 3 months starting from 9/4/97.

DTSTART;TZID=US-Eastern:19970904T090000
RRULE:FREQ=MONTHLY;COUNT=3;BYDAY=TU,WE,TH;BYSETPOS=3

=> September 4 1997, October 7 1997, November 6 1997

Here BYSETPOS gives the third instance of a TU, WE or TH in each month for the next three months.

The first week of Sept 1997 contains TU 9/2, WE 9/3 and TH 9/4. TH 9/4 is the third instance of TU, WE, or TH in the month of Sept 1997.

The first week of October 1997 starts WE 10/1. It contains WE 10/1 and TH 10/2. To get to the third instance of a TU, WE or TH, we have to go the second week of October for TU 10/7.

The first week of November 1997 does not contain a TU, WE or TH. It starts on SA. Consequently, we move to the second week which contains TU 11/4, WE 11/5 and TH 11/6. TH 11/6 is the third instance of a TU, WE or TH.


#### COUNT
Description: The number of times to repeat

Type: An integer

Constraints: 
* It must not be specified with the UNTIL recurrence part  
* If neither UNTIL nor COUNT is specified, the recurrence MUST be treated as infinitely recurring.  

Example: 3


#### UNTIL
Description: The date-time of the last occurrence

Type: ISO-8601 date-time string

Constraints:
* The timezone must be UTC
* It must occur after the DTSTART property  
* It must not be specified with the COUNT recurrence part  
* If neither UNTIL nor COUNT is specified, the recurrence MUST be treated as infinitely recurring.  

Example: "2015-04-30T09:00Z"


#### EXDATE
Description: An array of date/time exceptions for a repeating event.

Type: Array of date-times

Constraints:  

Example: 

ICAL representation: EXDATE;TZID=America/Los_Angeles:20141104T090000,20141105T090000

JCAL Representation:

```
[ "exdate",
  {"tzid" : "America/Los_Angeles"},
  "date-time",
  "2014-11-04T09:00:00",
  "2014-11-05T09:00:00"
]
```


#### SUMMARY
Description: A short summary or subject for the event.

Type: String

Constraints: 


#### DESCRIPTION
Description: A more complete description of the event than that provided by the "SUMMARY" property.

Type: String

Constraints:


### RRULE Notes

#### Multiple BYxxx rules

If multiple BYxxx rule parts are specified, then after evaluating the specified FREQ and INTERVAL rule parts, the BYxxx rule parts are applied to the current set of evaluated occurrences in the following order: BYMONTH, BYWEEKNO, BYYEARDAY, BYMONTHDAY, BYDAY, BYHOUR, BYMINUTE, BYSECOND and BYSETPOS; then COUNT and UNTIL are evaluated. Here is an example of evaluating multiple BYxxx rule parts. 

    DTSTART;TZID=US-Eastern:19970105T083000RRULE:FREQ=YEARLY;INTERVAL=2;BYMONTH=1;BYDAY=SU;BYHOUR=8,9;BYMINUTE=30 

   First, the "INTERVAL=2" would be applied to "FREQ=YEARLY" to arrive at "every other year". Then, "BYMONTH=1" would be applied to arrive at "every January, every other year". Then, "BYDAY=SU" would be applied to arrive at "every Sunday in January, every other year". Then, "BYHOUR=8,9" would be applied to arrive at "every Sunday in January at 8 AM and 9 AM, every other year". Then, "BYMINUTE=30" would be applied to arrive at "every Sunday in January at 8:30 AM and 9:30 AM, every other year". Then, lacking information from RRULE, the second is derived from DTSTART, to end up in "every Sunday in January at 8:30:00 AM and 9:30:00 AM, every other year". Similarly, if the BYMINUTE, BYHOUR, BYDAY, BYMONTHDAY or BYMONTH rule part were missing, the appropriate minute, hour, day or month would have been retrieved from the "DTSTART" property.

##### Worked examples

**Multiple Byxxx rules Scenario 1**

Expect: Event occurs the 1st Sunday of Feb and Apr at 0100 hrs for 4 times

DTSTART:20150501T010000;DTEND:20150501T020000;RRULE:FREQ=YEARLY;BYMONTH=2,4;BYDAY=1SU;COUNT=4

| Property      | Value             
| ------------- | ------------------
| dtstart       | "2015-05-01T01:00"
| dtend         | "2015-05-01T02:00"
| freq          | "yearly"
| interval      | 1
| bymonth       | [2,4]
| byday         | "1su"
| count         | 4

Order of evaluation: FREQ & INTERVAL, BYMONTH, BYDAY, COUNT

| Property        | Application                                               
| --------------- | -----------------------------------------------
| Freq & interval | Occurs every year
| bymonth         | Occurs every year in feb and apr
| byday           | Occurs every year in feb and apr on the 1st sun
| count           | Limit of 4 occurrences
| from dtstart    | Starts at 0100
| from dtend      | Ends at 0200

Actual: matches expected

**Multiple Byxxx rules Scenario 2**

Expect: Event occurs the first weekend day in Feb and Apr at 0100 hrs for 4 times

| Property      | Value                  
| ------------- | ------------------
| dtstart       | "2015-05-01T01:00"
| dtend         | "2015-05-01T02:00"
| freq          | "yearly"
| interval      | 1
| bymonth       | [2,4]
| byday         | ["sa", "su"]
| bysetpos      | 1
| count         | 4

Order of evaluation: FREQ & INTERVAL, BYMONTH, BYDAY, BYSETPOS, COUNT

| Property        | Application                                               
| --------------- | -----------------------------------------------
| Freq & interval | Occurs every year
| bymonth         | Occurs every year in feb and apr
| byday           | Occurs every year in feb and apr on sat and sun
| bysetpos        | Only occurs on the 1st occurrence every year
| count           | Limit of 4 occurrences
| from dtstart    | Starts at 0100
| from dtend      | Ends at 0200

Actual: Not what was expected. Using bysetpos this way screws it up. bysetpos limits the occurrences to the 1st instance only of the instances generated by the rrule when bysetpos is applied.

As of now, I don't know a good way to represent an event that occurs yearly in multiple months on a specific occurrence of a set of days like weekdays or weekend days. Consequently, for now this combination of properties should generate an error that says something like:

     1 month limit when choosing a yearly frequency with a specific occurrence of a multi-day set

### Determining if an event has an occurrence on a given date

  * rrule must be set

  * Expand the rrule and see if there is an occurrence date that matches the given date. Do not take the time portion of the date-time into account.

  * If there is an occurrence with a matching date, return the occurrence date-time

  * Otherwise return false


### List event occurrences for a given date

  * Create an empty list

  * Fetch events that contain an rrule property from the database

  * Loop through the events

    * Determine if the event has an occurrence on the given date. If it does, add it to the list

  * Return the list


### Load an event

Events that are not instances of a repeating event are loaded by UID
  
  * Pass UID to load function
  * Find matching database document
  * Return the jcal representation of the event

Instances of a repeating event are loaded by UID and recurrence-id

  * Pass UID and recurrence-id to load function
  * System loads all related events by UID
  * Loop through the events and locate the instance with the corresponding recurrence-id
  * Return the instance or a not found error if not found


### New Event
* Instantiate a new event object with default values
* Overwrite default values with passed in values
* Validate
* Save to database
* Return the jcal representation of the new event


### Update an event


#### Non-repeating event

* Load the event by UID
* Apply changes to the event
* Validate
* Save to database
* Return the jcal representation of the event


#### Repeating event

A calendar component normally only holds one event, but in the case of a recurring event it can hold a master event and an arbitrary number of exception events.

The master event is the first event in the series. It holds the repeat settings and will not have a stored recurrence-id.

An exception event is the 2+ event in the series. It will not contain repeat settings and it will have a recurrence-id.

rrule properties should be treated as a single property during an update. This is because all of the properties are considered when calculating the rrule. If the UI doesn't send a property the update is ambiguous. The server has to decide if the absence of a property means the property should be removed and the rrule recalculated or if the existing property should be left as is in the rrule. 

To solve this, the UI will send a changeset but consider RRULE as a single property.

  1. If the UI sets freq to "", all RRULE properties must be removed from the event. No other RRULE properties should be sent by the UI but even if they are they must be ignored by the server.

  1. If freq is not "" and freq or any other RRULE property is changed, all RRULE properties must be sent by the UI even if only a single property has changed.

  1. If dtstart,dtend,summary and/or description are changed the UI can just send the changed property/properties.


Changes to a repeating event are applied based on which fields have been changed and how the user responds to a UI prompt.


Fields that can be changed through the UI:


Num | Field        | Type             
--- | ------------ | -----------
1   | dtstart      | non-repeat
2   | dtend        | non-repeat
3   | summary      | non-repeat
4   | description  | non-repeat
5   | freq         | repeat
6   | interval     | repeat
7   | count        | repeat
8   | until        | repeat
9   | byday        | repeat
10  | bymonth      | repeat
11  | bymonthday   | repeat
12  | bysetpos     | repeat

The UI needs to compute the change set and issue a prompt based on what fields have changed. Available prompt options are, 

* "This instance"

* "This and future"

* "All occurrences"

#### Algorithm for calculating difference set and UI prompt

* Determine which fields have changed

* If the diff set contains freq and freq is "", remove all other RRULE properties.

* Otherwise, if the diff set contains an RRULE property, include all RRULE properties that have a value even if they have not changed.

* Include all other properties only if they have changed.

* Set the initial prompts to "This instance only", "This and future", and "All occurrences".

* If the changes only include RRULE properties, remove "This instance only".

* If the changes include a change to the date portion of "dtstart", remove "All occurrences".


##### This instance only

The only time "this instance only" should not be available is when the changes only include repeat settings. Repeat settings cannot be applied to a single instance. If the changes include repeat settings IN ADDITION TO non-repeat settings, ignore them.

* Load the event by UID
* If there is already an exception event for the instance
  * Apply the new values to the existing exception event
  * Update sequence if the date, time or duration of the occurrence has changed.
* Otherwise
  * Create a new exception event using the new values
* Validate
* Save to the DB
* Return the exception event

  Exception Event Example: 

*  ```
    [ "vevent",
      [
        ["uid", {}, "text", "c8f7f2fd-4216-4e3b-8e38-c17190472651@domain.com"],
        ["sequence", {}, "integer", 0],
        ["created", {}, "date-time", "2014-11-01T17:00:00Z"],
        ["last-modified", {}, "date-time", "2014-11-01T18:30:00Z"],
        ["dtstamp", {}, "date-time", "2014-11-01T18:30:00Z"],
        ["recurrence-id",
          {"tzid" : "America/Los_Angeles"},
          "date-time",
          "2014-11-02T09:00:00"
        ],
        ["dtstart",
          {"tzid" : "America/Los_Angeles"},
          "date-time",
          "2014-11-02T11:00:00"
        ],
        ["summary", {}, "text", "Exception event summary"]
      ],
      []
    ]
  ```

##### This and future.

This prompt should always be available.

1. Determine the occurrence number. 

  * Get the first occurrence date generated by the rrule.

  * If the changes contain a recurrence-id compare the recurrence-id with the first occurrence date. If the dates coincide, we are on the first occurrence. If not, we are on the 2+ occurrence.

  * If there is no recurrence-id, compare the dtstart from the changeset with the first occurrence date. If the dates coincide, we are on the first occurrence. If not, we are on the 2+ occurrence.

1. 1st occurrence

  * Apply changes to the main event

  * Increment sequence if the changes include dtstart or a repeat property.

  * Loop through exceptions

    * Remove exception if there isn't an occurrence date that matches its recurrence-id (repeat setting may have changed)

    * Apply changes to the exception event

    * Compute changeset from the main event. If the exception now matches the main event, remove the exception

    * Note that the recurrence-id of any kept exceptions does not need to be updated because the only way an exception is kept is if its recurrence-id matches an occurrence date already.


1. 2+ occurrence:

  * Load the old event from the DB

  * Add until 23:59:59 the day before the instance to the recur rule of the old event so it doesn't repeat anymore.

  * Increment the sequence number of the old event

  * Create a new event using the passed in values

    * Note: Google appends _R+date to the old event's UID to generate the new event's UID instead of creating a brand new one. I assume this is to maintain an association between the events?

  * Loop through FUTURE exception events:

    * If the new event no longer has any repeat properties or freq == "", remove the exception event.

    * Otherwise

      * Remove exception if there isn't an occurrence date in the new set that matches the exception's recurrence-id

      * Apply changes to the exception event

      * Compute changeset from the new event. If they now match, remove the exception

      * Note that the recurrence-id of any kept exceptions does not need to be updated because the only way an exception is kept is if its recurrence-id matches a new occurrence date already.


##### All occurrences

The only time this prompt should not be available is when the changes include the date portion of dtstart. You cannot change all occurrences to the same date, so if the date portion of dtstart is changed, the user should only be able to choose "this instance" or "this and future". This applies even if other properties are changed as well.

"this and future" makes a little more sense because the result would be changing the instance and moving future instances forward in time. Past instances would be unaffected.

* Apply changes to the main event

  * If dtstart is changed, update the hours only. Leave the date portion of the main event's dtstart alone.

* loop through exception events:

  * Remove exception if there isn't an occurrence date that matches its recurrence-id

  * Apply non-repeat property changes to the exception event

  * Compute changeset from the new event. If they now match, remove the exception


#### Updating A Repeating Event Test Scenarios

##### Test
Test updating a non-repeating property of "all occurrences" when an exception exists. Changed properties should be overwritten in the main event and in the exception. Non-changed properties in the exception should be preserved.

* Create event
  * start on a monday
  * repeat daily
  * count = 5

* Change summary and description of wednesday's event
* Apply to this instance only

* Edit 1st occurrence
  * Change summary

* Apply to all occurrences

* Results
  * Main event updated
  * Summary of exception is updated
  * Description of exception is not changed


##### Test
Test updating the frequency and non-repeating properties of "all occurrences" of an event with an exception when the exception falls on one of the new occurrence dates. The exception should be preserved. Changed properties should be overwritten. Non-changed properties in the exception should be preserved.

* Create event
  * start on a monday
  * repeat daily
  * count = 5

* Change summary and description of wednesday's event
* Apply to this instance only

* Edit last occurrence
  * Change summary
  * Change frequency to every mon, wed and fri

* Apply to all occurrences

* Results
  * Main event updated
  * Exception preserved
  * Summary of exception is updated
  * Description of exception is not changed


##### Test
Test updating the hours and frequency of "all occurrences" of an event with two exceptions. One of the exceptions hours match the new hours, the other one does not. The exception with matching hours should be preserved. The exception without matching hours should be removed.

* Create event
  * start on a monday
  * repeat daily
  * count = 5

* Change summary of wednesday's event
* Apply to this instance only

* Change summary and hours of friday's event
* Apply to this instance only

* Edit first occurrence
  * Change hours to whatever you set friday's exceptions to
  * Change frequency to every mon, wed and fri

* Apply to all occurrences

* Results
  * Main event updated
  * Wednesday exception removed
  * Friday exception preserved


##### Test
Test updating a non-repeating property of "this and future" occurrences on the first occurrence of an event with an exception. The main event should be updated. Changed properties should be overwritten in the exception. Non-changed properties in the exception should be preserved. A new event should not be created.

* Create event
  * start on a monday
  * repeat daily
  * count = 5

* Change summary and description of wednesday's event
* Apply to this instance only

* Edit 1st occurrence
  * Change summary

* Apply to this and future

* Results
  * Main event updated
  * Summary of exception is updated
  * Description of exception is not changed
  * A new event should not be created


##### Test
Test updating non-repeat settings and the frequency of "this and future" occurrences on the 2+ occurence of an event with two exceptions. The first exception should fall on one of the new occurrence days. The second exception should not. Changed properties in the kept exception should be overwritten. Non-changed properties in the kept exception should be preserved. The second exception should be removed. A new event should be created. The old event should be set not to repeat anymore.

* Create event
  * start on a monday
  * repeat daily
  * count = 5

* Change summary of thursday's event
* Apply to this instance only

* Change summary and description of friday's event
* Apply to this instance only

* Edit wednesday's event
  * Change summary
  * Change frequency to Monday, Wednesday and Friday

* Apply to this and future

* Results
  * A new event should be created
  * An "until" date should be added to the old event so it no longer repeats.
  * Thursday's exception should be removed.
  * The summary of friday's exception should be updated
  * The description of friday's exception should not changed

##### Test
Test updating a non-repeating property of "this and future" occurrences on the first occurrence of an event where the first occurence is also an exception. The main event and the exception should both be updated.

* Create event
  * start on a monday
  * repeat daily
  * count = 5

* Change start time and summary of the first occurrence
* Apply to this instance only

* Change the description of the first occurrence
* Apply to this and future

* Results
  * A new event should not be created
  * The exception on the first occurrence should be preserved but its description should be overwritten.

##### Google Calendar Updating An Event Notes

* Once an event exception has been created, all future changes to non-repeat properties are saved to the exception without any prompts. Additionally, Google Calendar marks the event as being "changed from the series" and you cannot edit the repeat settings through the event any more.

* If an exception event exists, repeat settings are updated, and the user chooses to apply the changes to "all occurrences" the exception event will be removed because the recurrence-id of the exception event will no longer match an occurrence date. One exception is if the hours are not changed and the new occurrence set contains the same date as the date in the recurrence-id of the exception. In that scenario, the recurrence-id of the exception will match the new rule so it will be kept. A new event is not created. This applies no matter which event in the series the changes is made on as long as "all occurrences" is selected.

* Editing the repeat settings of the 1st occurrence and choosing "this and future" does not create a new event. It updates it the same as if you had chosen "all occurrences".

* Editing the repeat settings of the 2+ occurrence and choosing "this and future" adds an until date-time that is the end of the day before the selected date and creates a new event with a new UID starting on the selected date-time. The sequence property of the new repeating event is initialized to 1.

### Deleting An Event

#### Delete this instance only

* Add an exdate for the instance

* Remove exception event if one exists

#### Delete this and future 

* Add until 23:59:59 the day before the instance we want to delete

* Remove all future exception events

#### Delete all events in the series

* Delete the database document

### Design Decisions

#### Always show UI Prompt

* When editing an exception event, changes to dtstart, dtend, summary and description are normally applied directly to the exception event without prompting the user. Changes to repeat properties are ignored. The user has to edit a non-exception occurrence in order to modify repeat settings or apply changes that affect other occurrences. This is not a big deal when, for example, editing an event that repeats every day for a week, but what about an event that repeats annually? The user would have to find a non-exception event by going paging through the years in the calendar view to find one. This is even harder to deal with when editing an event outside of the calendar view e.g. a workorder in Intellasset. the user would have to find a related workorder in order to make changes to the repeat settings or to properties affecting other occurrences.

* The solution is to always display the UI prompt asking the user where to apply changes even when editing an exception.

### Old Stuff

**Q: What if there's a power outage and the script doesn't run for a few days**

A: It should be ok. The system stores the occurrence date in a recurrenceId property along with the workorder id in the baseDoc instances array. Consequently, even if the script generates a workorder based on an occurrence that is in the past, and there are additional dates between that past occurrence date and the current date, once the current occurrence date is stored, future occurrences will be calculated using the new date therefore the skipped occurrences won't come up and flood the system.

One consideration here is workorders limited by count. Given a repeating workorder limited by count, if the server task that creates new instances from basedocs doesn't run for awhile due to a server outage, misconfiguration, etc. when the task does run, it will create an instance based on the recurrence rule date closest to the datetime the process runs. Consequently, instance dates that occurred during the outage may be 'missed'. Another, more likely scenario, that can cause this is if a workorder remains in a non-complete status past a recurrence rule instance date. For example when a workorder is assigned, but the assigned worker goes on vacation or sick leave with the workorder in an 'Open' state. If instance dates are missed the workorder will never reach its count total. 

Here's a concrete example. A workorder is set to repeat daily for 4 times. 1 instance is completed but the 2nd instance remains non-complete for about a week because the user assigned to the workorder is sick. When the workorder is eventually completed and the server task runs again, the last two recurrence dates generated by the rrule will be in the past. The server will create a workorder based on the last recurrence date, thus 'missing' the third recurrence date. Once the last instance is completed, subsequent server task runs will not create a new workorder because the most recent instance will have a recurrenceId past the datetime of the last recurrence date generated by the rrule. Therefore, the count total of 4 will never be reached.

Is this the desired behavior? Could go either way. On one hand, if I create a workorder to write down the readings from a power meter every day for four days but miss a day because I'm on vacation, I may want the workorder to keep coming up until I have performed the work a total of four times. However, I think the important concept here is 'count' applies to the frequency of the workorder not the work to be performed...in other words a daily workorder with a count of 4 means the workorder should come up each day for four days from the dtStart as long as each workorder is completed before the next instance date occurs. It's up to the user/admin to make sure they complete the workorder so the next one will come up. 

Similarly, say a workorder has been set to repeat daily for 4 days. Once the 4 instances have been completed, the admin deletes the first workorder. Should the workorder start repeating again? No, it shouldn't. By keeping the recurrenceId's fixed of the instances in the basedoc array, I ensure that the workorder won't repeat because the dates generated by the rrule will all be before the last instance recurrenceId.

### Simple Testing Scenarios

1. Try each individual freq
1. Assign a dtStart
1. Count constraint
1. Until Constraint
1. Adding an until removes count
1. Adding count removes until
1. Never freq removes all view editable settings except dtStart

### Custom Testing Scenarios

1. Try each individual freq
1. Assign an interval
1. Weekdays in weekly
1. Month days in monthly
1. Occurrence days in monthly
1. Changing to occurrence days removes month days
1. Changing to month days removes occurrence days
1. Months in yearly
1. Occurrence days in yearly
1. Count constraint
1. Until constraint
1. Verify all errors show/remove correctly
    1. freq
    1. interval
    1. dtStart
    1. endBeforeStart
    1. count
    1. until
    1. byDay
    1. byMonthDay
    1. byMonth
    1. bySetPos

### Usability Test Scenarios For Recurring Events

1. Set your workorder to start 1 month from now
1. Make the workorder repeat monthly
1. Make the workorder end after 5 occurrences
1. Change the workorder to end 6 months from now
1. Change the workorder to repeat every 2 months on the 1st and 15th of the month
1. Change the workorder to repeat on the last weekday of the month

### Errors

1. Individual field validation errors
1. End date before start date (multi-field error)
1. Date start too old???
1. Yearly freq with multiple months and occurrence days


### Kendo Date Field Validation

States:

| State Change       | Handler           | Notes                            | Test                        | Action
| -------------------|:-----------------:| --------------------------------:| ---------------------------:|------------------------
| empty -> empty     |                   | Don't care about this            |
| empty -> invalid   | blur              | Won't trigger a kendo change evt | input !== '', kendo == null | Display error
| empty -> valid     | kendo change      |                                  | kendo !== null              | Update recurrence
| invalid -> empty   | blur              | Won't trigger a kendo change evt | input  === '', kendo == null| Remove from recurrence
| invalid -> invalid | blur              | Won't trigger a kendo change evt | input !== '', kendo == null | Display error
| invalid -> valid   | kendo change      |                                  | kendo !== null              | Update recurrence
| valid -> empty     | kendo change      |                                  | input === '', kendo === null| Remove from recurrence
| valid -> invalid   | kendo change      |                                  | input != '', kendo === null | Display error
| valid -> valid     | kendo change      |                                  | input != '', kendo !== null              | Update recurrence

**Blur fires before kendo change...kendo value will not have been updated  yet in the blur handler**