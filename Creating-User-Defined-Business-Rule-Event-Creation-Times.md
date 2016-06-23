# Custom Event Creation Times for Business Rule Actions

Dovetail Admin replicates the Clarify static list of baseline event creation times, in DdlActionFrom function of the `\pages\biz_rule\inc_lists.asp` module. 

Dovetail Admin does not retrieve custom  event creation times from the `MBT_37` list of Clarify form 474. 


## Dovetail Admin 3.6 and later

Each custom event creation time is stored in table_prop_name using the following columns:

|column|purpose
|---|---
|obj_type|numeric identifier of the object type the event creation time applies to, e.g 0 for 'case'
|prop_name|custom time ID in this format: @USERTIMEnnn where nnn is equal or greater than 150
|path_name|path and column name from which the value will be fetched for evaluation
|val_type|numeric value of 609 meaning a date-time type
|max_len|maximum length of the value stored in the column referenced by path_name
|extra_info|the text to be shown in the event list

### Example DAT file
```
OBJECT  TYPE="prop_name", NAME=Next_Action_Due_Date
UNIQUE_FIELD=obj_type, prop_name
  FIELDS
   obj_type=0;
   prop_name ="@USERTIME150";
   path_name="x_next_action_due_date";
   val_type=609;
   max_len=30;
  extra_info = "Next Action Due Date";
  END_FIELDS
END_OBJECT  NAME=Next_Action_Due_Date
```


If a new custom event creation time is needed, add it to the \files\custom_event_creation_times.dat file and import with DIET. The new and/or updated custom event creation times will be immediately available upon page refresh in the From drop-down list on Frequency & Messages tab of the Manage Business Rules - Action window.

## Dovetail Admin 3.5 and earlier
Dovetail system administrator would modify `DdlActionFrom` function code to add a custom event creation time in the following fashion:
```
out += '<option value="150" object="CASE">Next Action Due Date</option>';
```
