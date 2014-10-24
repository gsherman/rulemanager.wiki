# Business Rule.

A business rule is a set of events, conditions, and actions.

## Event, Condition, Action

 |  | 
------------- | ------------- | --------------
| **Event** | A case is dispatched to a queue |
| **Condition** | Case Prioirty = High|
|**Action** | Notify the queue members |

## Business Rules Administration
Business Rules can be created, edited, deleted using the Clarify Classic Client, or the DovetailAdmin web application.

## Rule Properties 
Rule properties are variables that are used by the Business Rules.
Rule properties can be used:
* as part of a condition. example: [Case Priority]
* within a business rule action message. example: [Case Title]
* as a recipient alias which tells rulemanager *who* to notify. example: [Queue Members]

These properties are resolved dynamically at runtime by rulemanager.

Rule Properties can be created, edited, deleted using the Clarify Classic Client, or the DovetailAdmin web application.

## Learn More about rule properties

* [Training and Presentations](Training and Presentations) - See the Advanced Business Rules (part 1) slides
* [Data paths and expressions part 1](http://nextgencon.com/2011/04/25/data-paths-and-expressions-part-1/)
* [Data paths and expressions part 2](http://nextgencon.com/2011/05/01/database-path-contexts-part-2/)
* [Using Rule Properties that traverse a MTM or OTM relation](http://support.dovetailsoftware.com/selfservice/solutions/show/544)

## Business Rule Examples
* [Business Rule Examples](Business Rule Examples)