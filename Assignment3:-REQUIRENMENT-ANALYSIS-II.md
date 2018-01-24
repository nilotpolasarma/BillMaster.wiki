# Edited / Highlighted Product Backlog(Nouns are highlighted)
As a __customer__ of the billed service, I can view my history of information that includes the __meter reading__ of all my previous billings and the number of times I have changed my __load__ and my __consumer type__. (high business value, high risk, size of .48GB per __consumer__ for a period of 10 years) As a __meter reader__, I can enter the __meter readings__ of all the readings I took against the __date of reading__ from meter and the __date of entering__ the meter readings in the database.(mediocre business value, high risk, size of .48GB per consumer for a period of 10 years) As a __biller__, I can bill the consumer based on his meter readings. As a __tarrif changer__, I can change the tariff plan for a particular __consumer type__. As a __cashier__, I can accept payment in cash at the counter from the consumer and enter it against the date and time in the database. As an __admin__ I can view any of the data and the Snapshots of events in the database according to the timeline. I can also perform all other functions.

## Class Diagram

|# Consumer                |
----------------------------
|Attributes:               |
----------------------------
|1. Consumer Id(cid)       |
----------------------------
|2. Consumer Name(cname)   |
----------------------------
|3. Consumer Address(caddr)|
----------------------------
|4. Consumer Type(ctype)   |
----------------------------

Operations:
1. Bill()
2. Tarrif Change()
3. Load Change()
4. Type Change()
5. Payment()
6. Audit Trail Generation()

# User
Attributes: 
1. User Id (uid)
2. User Name(uname)
3. Designation(udesig)
4. User Type(utype)

Operations:
1. Add()
2. Remove()
3. Upgrade()
4. Downgrade()
5. Resign/Terminate()

# Event
1. Event Id(eid)
2. Consumer Id(cid)
3. Date and time of Event(eventdate)
4. Dateand time of Entry(entrydate)
5. id of Enterer(uid)

Operations: 
1. Enter()
2. Cancel()

# Status
Attributes: 
1. Last Bill
2. New Bill

Operations: 
1. Add()
2. Delete()

State Diagram
Activity Diagram