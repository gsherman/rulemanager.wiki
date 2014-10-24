## Assorted Tidbits of Information 

### Forward To Supervisor If There Is No Supervisor
If the employee's preferences is set to Forward to Supervisor, and the employee does not have a supervisor, then Email is used as a notification preference. 

### What Happens If Scheduled Application Events Are Present For An Inactive Rule?
When the scheduled application event hits its escalation time and is evaluated, Rulemanager checks the status of the rule, and if it is inactive, then no action occurs, and the time_bomb is deleted.

### What If Focus Type Object Is Not Found In Database For An Application Event?

For example: There is a scheduled application event for Case 1 and Case 1 is deleted from database.
**Answer:** Rulemanager does 3 things:
*  Log the error
*  Send a message to the admin
*  Set the escalate_time of the time_bomb to 1/1/2999 12:00:00: AM


### Condition Evaluation Error Handling 

### Q: What does rulemanager do when evaluating a condition and the property is not found in the database? 
**A:** If it cannot be found as an operator, it treats it as a literal string.
**For example:**
* "[foo bar]" = [foo bar] evaluates to TRUE
* "abc" = [foo bar] evaluates to FALSE
* "abc" != [foo bar] evaluates to TRUE
* "" = [foo bar] evaluates to FALSE
* "" != [foo bar] evaluates to TRUE

### Pager Clerk 
When Rulemanager notifies a user by pager (text, digital, tone), it shells out and calls the pager clerk executable/script.
The path and pager clerk exe name is defined in the rulemanager configuration
The shell looks like:
```
\path\pager_clerk.exe -p <pager_type> -t <employees pager number> -m <message to be sent> -e <employees email address>
```
The pager types map as follows:
* text pager: SKY_WORD
* digital pager: DIGITAL
* tone pager: SKY_PAGER

If sending to a tone or digital pager, then the abbreviatted message is used. If sending to a text pager, then the full message is used.

### Trend Tracker
Trend Tracker is an older way of tracking trends. It basically runs a query on a defined interval, and records the count of rows returned for the query. This information is saved to the database, and can then be used to report and graph on trends.
Trend Tracker is considered outdated, and is not typically used anymore.

