When Rulemanager, for whatever reason, cannot handle a timebomb it changes the escalation time to be far into the future (January 1, 2999) Application administrators may be interested to know when this happens.
Typically, these errors just end up in log files. Rulemanager can be configured to notify someone (such as an administrator) when a time bomb cannot be processed.
Here’s how to set that up.

### Dovetail Rulemanager
[Solution #380 - How Do I Get Notifications When Dovetail Rulemanager Cannot Process A Timebomb?](http://support.dovetailsoftware.com/selfservice/solutions/show/380)

### Clarify Rulemanager on Windows
Using the Configure Clarify Services application (SvcConfig.exe), set the Notify in Case of Problem to a list of email addresses, to which an email message is forwarded if problems occur.

### Clarify Rulemanager on UNIX
In the rulemansvc.env file, set the NOTIFY_LIST to a list of email addresses, separated by semicolons, to which an email message is forwarded if problems occur.