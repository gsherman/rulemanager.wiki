
## Intro
Prior to Dovetail Admin version 3.6, Clarify/Dovetail system administrators had to modify `\pages\biz_rule\inc_lists.asp` module in order to add custom events for business rules and custom event creation times for business rule actions. 

Clarify administrators can also customize Clarify form 472 to add custom events for business rules to the SEL_EVENT list. 

Starting with Dovetail Admin version 3.6, both custom events for business rules and custom event creation times for business rule actions can be stored in database tables and dynamically retrieved when a business rule is to be edited.

## Custom Events for Business Rules

Dovetail Admin will continue to load all baseline events from the SEL_EVENT list of Clarify form 472. 

If you already added your custom events to this list they may remain there or you may migrate them to `custom_events.dat` file for future import with DIET. 

Each custom event is stored in table_config_itm using the following columns:

|column|description
|---|---
name|event name
value_type|must be `1001`
i_value|numeric identifier of the custom event. 
str_value|object type the event applies to, in uppercase, e.g. "CASE"
description|some explanation about the purpose of the item.

## Example DAT file

```
OBJECT  TYPE="config_itm", NAME="Run Task Set"
  UNIQUE_FIELD = name
  FIELDS
   name ="Run Task Set";
   description="Dovetail - Run Task Set";
   value_type = 1001;
   i_value = 1005;
   str_value="CASE";
  END_FIELDS
END_OBJECT  NAME="Run Task Set"
```

If a new custom event is needed, add it to the `custom_events.dat` file and import with DIET. The new and/or updated custom events will be immediately available upon page refresh in the Event drop-down lists for Start On Events and Stop On Events sections of the Business Rule Events Tab

## Dovetail Admin version 3.5 and earlier

Prior to Dovetail Admin version 3.6, Dovetail system administrators would modify `\pages\biz_rule\inc_lists.asp` module and add custom events to the code of DdlEvents function, in this fashion:
```
out += '<option ';
out += 'value="USER1005" ';
out += 'object="CASE"';
out += '>Run Task Set</option>';
```

The method of migration of the above to the new method should be self-evident.

Once all the custom events are moved to the `\files\custom_events.dat` file and imported, there will be no need to customize the `\pages\biz_rule\inc_lists.asp` module or Clarify form 472.



