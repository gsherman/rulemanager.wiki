## Information about rulemanager caching

Rulemanager caches certain information (including schema, rules, rule properties, and employee information).
When this data changes, a time bomb is written that tells rulemanager to refresh its cache.

## Rule Changes 

When a rule changes, a timebomb is created with the title the title of the rule and the flag of 131076 (0x20004). No other information on the timebomb are relevant (relations are all null, the times are the zero time, etc.). This timebomb is generated when even something as minor as the description on the rule has changed.
Unfortunately the information is not quite enough to load in just the rule and actions that might have changed. Rule title is not enforced to be unique in the database (it is only enforced to be unique in the same rule set). As a result, RuleManager dumps and reloads the complete rules and actions when it sees the timebomb.


## Timebomb When a Employee Changes 
When an employee changes, a timebomb is created with the title the login name of the employee and the flag of 65540 (0x10004). No other information on the timebomb are relevant (relations are all null, the times are the zero time, etc.). 