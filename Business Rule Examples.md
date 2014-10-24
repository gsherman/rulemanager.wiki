## Notify the owner when someone else logs a note to their case

**Object Type:** Case

**Rule Name/Description:** Notify the owner when someone else logs a note to their case

**Start Events:** Log Note

**Cancel Events:** None

**Conditions:** Logger != [Current Owner]

**Action Title:** Notify Owner

**Who to Notify:** [Current Owner]

**Start Action:** 0 minutes

**From:** Event Creation

**Using:** Elapsed Time

**Repeat :** Never

**Message:**

RE: A note was logged to [Object Type] [Object ID] by [Logger]

A note was logged to [Object Type] [Object ID] by [Logger]

Case Title: [Title]

You are being notified because you are the owner of the [Object Type].

Notes that were logged:[Notes] 


## Notify the case owner when case is modified via the web.


**Object Type:** Case

**Rule Name/Description:** Notify the case owner when case is modified via the web.

**Start Events:** Log Note, Close Task

**Cancel Events:** None

**Conditions:** [Logger] = websupport

**Action Title:** Notify Case Owner

**Who to Notify:** [Current Owner]

**Start Action:** 0 minutes

**From:** Event Creation

**Using:** Elapsed Time

**Repeat :** Never

**Message:**

RE: About [Object Type] [Object ID] :: [Object Type] [Object ID] was modified via [Logger]

[Object Type] [Object ID] was modified via [Logger].

Site: [Site Name]

Contact: [Contact First Name] [Contact Last Name]

Contact Email: [Contact Email]

Case Title: [Title]

Additional Info: [Addl Actlog Info]

Click the link below to view this [Object Type]:

http://server/agentlite/cases/summary/[Object ID]

For your convenience, the Case History:

[Case History]


