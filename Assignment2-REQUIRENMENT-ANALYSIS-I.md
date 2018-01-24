# Stakeholder Identification:

All the stakeholders interested in the product are 
### 1. the utility service provider, 
### 2. the two people working on the project, 
### 3. the consumers of the utility service provider who shall receive their service through the interface.

# Product Backlog:
 We are doing Agile Model so we are going to follow the steps for a Scrum Backlog. A typical Scrum backlog comprises the following different types of items:
## 1. Features: We have explained our features in the form of a story.
**As a customer of the billed service**, I can view my history of information that includes the meter reading of all my previous billings and the number of times I have changed my load and my consumer type. 
(high business value, high risk, size of .48GB per consumer for a period of 10 years)

**As a meter reader**, I can enter the meter readings of all the readings I took against the date of reading from meter and the date of entering the meter readings in the database.
(mediocre business value, high risk, size of .48GB per consumer for a period of 10 years)

**As a biller**, I can bill the consumer based on his meter readings.
(high risk value, high business value)

**As a tarrif changer/biller/load changer/type changer**, I can change the tariff plan/load/type for a particular consumer type and also generate the bill.
(high risk value, high business value)

**As a cashier**, I can accept payment in cash at the counter from the consumer and enter it against the date and time in the database.
(high risk value, high business value)

**As an admin/operator** I can view any of the data and the Snapshots of events in the database according to the timeline. I can also perform all other functions.
(very high risk and business values)

## 2. Bugs:
There's really no difference between a bug and a new feature -- each describes something different that a user wants -- bugs are also put on the Scrum product backlog and will be updated shortly with the implementation. 
## 3. Technical work: 
Install Java and Apache Tomcat 7.0 on your system.
## 4. Knowledge acquisition:
 We have looked through various frameworks and have decided on using MVC spring. We intend to use Eclipse JEE for the coding part with the inclusion of Maven.

# Use Cases:
## Users:
### 1. Operator
### 2. Meter Reading Operator
### 3. Billing Clerk
### 4. Cashier
[Use Case Diagram](https://github.com/nilotpolasarma/BillMaster/blob/master/Use%20Cases.pdf)
