Welcome to the BillMaster wiki!


Welcome to the BillMaster wiki!

Environment Setup

    Version control (preferably git). You may also use one of the following

GitHub You can refer https://github.com/githubpiyush/BillMaster/

    Issue Tracker We have used github issues https://github.com/githubpiyush/BillMaster/issues

    A development website for our group, which is availiable at :

https://s3.ap-south-1.amazonaws.com/www.assig1.tk/index1.html

    Development Environment in you laptop which include

Eclipse JEE, JAVA environemnt , Application Server apache Tomcat7.0, Maven for spring framework

Product Description You can think of this as an enhanced and refined version of your product proposal.

What is your product? Who is the target audience you expect to use the product? What problem does it solve?

What alternatives exist, and what are their strengths and weaknesses? How will your system be different, from the user's point of view? Be specific.

What is the product, on a high level?

The product is a Web Application which implements an utility billing system for services like electricity supply or water supply which is based on recording events on the data rather than storing the bill itself. In this product Consolidation/Correction becomes easy, Redundancy is removed and proper audit trail is always availiable.

Whom is it for?

It is for any utility service provider where billing is done periodically(say monthly) based on consumption, achieve full automation in their billing system including easy correction

What problem does its solve?

It solves the following problems present in the commonly used billing systems:

    Lack of an Audit Trail (Corruption): No data update or delete is done in the project.
    Retrospective Effect of Correction/Revision (Consolidation): Change in tariff can be modified from earlier date.
    Unavailiablity of History of Consumer.
    Redundency.

What alternatives are available?

Available alternatives may include any non-Event-Driven Utility Billing System. Most existing systems do not store the previous information of the customers in the form of an event. However they store the previous bills. Since they do not intend to have an event-based system, they allow direct editing of bills or other parameters like meter parameters etc. Because of these, the events cannot be retrieved from the system as some of the events are lost/overwritten. As such, calculation of bill when retrospective event exist can not be done automatically and hence manual intervention is required. This puts restrictions on tariff revision also.

Why is this project compelling and worth developing?

It involves the use of Check pointing and Rollback using a event based approach to Database Management. Hence it is compelling and worth developing.

The top-level objectives

differentiators: the product has an audit trail, easy correction and no redundency. target customers: any utility service provider. scope of the product: it is a step toward fully automated utility billing system.

Competitive analysis:

Cost of storing the Events: For one consumer, one row of events table occupies : at most 5* 8 bytes. (suppose) therefore billing information of one year occupies : 1258 bytes therefore billing information of 10 years occupies : 10125*8 bytes = 4.8kB(Which is very less). For 1,00,00,000(one crore) such customers data size will be 480,000,000 = .48GB!!

What is novel about your product: It is free from data modification and fully automated.

What are its major features? Include at least 4 major features you will provide, along with at least 2 features you hope to implement before midsem but that could slip to after midsem if necessary.

Before midsem:

Meter Reading Payment Consumer Type Change View Current Status View Consumer Info Tariff Change Entry Users

What are its non-functional requirements?

Github pages, Github issue tracker, Github wiki,Github repositories.

What is product environment and dependency? What external documentation will you provide that will enable users to understand and use your product? Java should be installed along with apache tomcat 7.0

