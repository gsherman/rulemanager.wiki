# Example: User-defined Business Rule Event

**Event: Change Contact on a case**

**Application: Dovetail Agent 4.x**

Out of the box, there is not a business rule event for change contact. This is true for both Clarify itself and for Dovetail. The reason for this is that there is not a time_bomb record created when a Change Contact activity occurs, so there's no way for Rulemanager to know when a Change Contact activity occurs. But, we have the power to fix all of this!

This involves a bit of coding, and knowing about your custom events.
There's two steps to this process:

1. Add Change Contact to the list of events
2. Create a time_bomb record when the Change Contact event occurs.

Important! This is a custom event for your system. So you need to know the next available ID for your user-defined event.
In my example below, I'm using 1001. If USER1001 is already in use, then use USER1002, etc.
If you're unsure about what's the next number to use,contact Dovetail Support and we can assist.

This value of 1001 is used in both steps 1 and 2. So if you use a different value, you need to make the change in both places.

OK, now onto the good stuff.

## 1 Add Change Contact to the list of events
You can do this a few ways, depending on where/how you create business rules. 

**Using Clarify UI Editor, Modify Form 472**
* Modify the control named "SEL_EVENT"
* Add an Item of "Change Priority"
* Add a Path of CASE
* Add a Value List Name of USER1001
* Save it & Add this form to the proper Resource Configs
(This allows your custom event to be visible in the Clarify Client and in DovetailAdmin).

**---OR---**

**For Dovetail Admin 3.6 and later**

As of Dovetail Admin 3.6, it will read the existing events from the SEL_EVENT list of Clarify form 472.
In addition, it will read any custom events defined as config items with a value_type of 1001.

Create a DAT file, and import it into your database.

|column|description
|---|---
name|event name
value_type|must be `1001`
i_value|numeric identifier of the custom event. 
str_value|object type the event applies to, in uppercase, e.g. "CASE"
description|some explanation about the purpose of the item.

Example DAT file
```
OBJECT  TYPE="config_itm", NAME="Change Contact"
  UNIQUE_FIELD = name
  FIELDS
   name ="Change Contact";
   description="Change Contact";
   value_type = 1001;
   i_value = 1001;
   str_value="CASE";
  END_FIELDS
END_OBJECT  NAME="Change Contact"
```

**---OR---**

**For Dovetail Admin 3.5 and earlier**

Modify $DovetailAdmin\pages\biz_rule\inc_lists.asp
* Locate the function DdlEvents()
* Add your custom event option, for example:
```
out += '<option ';
out += 'value="USER1001" ';
out += 'object="CASE"';
out += '>Change Contact</option>' ;
```
(This allows your custom event to be visible only in DovetailAdmin).

## 2 Create a time_bomb record when the Change Contact event occurs.
We'll add some code to $DovetailAgent/pages/case/change_contact.asp.
See: [https://gist.github.com/gsherman/7254615](https://gist.github.com/gsherman/7254615)

That's it. Lets test it.
* Log into DovetailAdmin, create a new business rule, and you should see "Change Contact" on the list of available events.
* Open up DovetailAgent, change the contact on a case, and you should see the rule get fired.

If you want more details on custom events, this blog post has more details and more code examples.
http://dovetailsoftware.com/clarify/gsherman/2012/09/13/custom-events-in-clarifydovetail-change-priority/
