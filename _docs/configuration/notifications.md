---
layout: default
title: Notifications
nav_order: 11
parent: Configuration
---
{{ site.app_name }} can run periodic checks of a URL or a database value, and then notify you when the check is true. These are called Notifications, and are located in the same place as [Schedules]({% link _docs/configuration/scheduling.md %}).


To create a notification, choose Notification from the New menu to bring up the Notification Wizard. Note that depending on how security is set up, the Notification Wizard may not be available to all users.

![](/assets/images/notification1.png)

In Step 1, specify the name to assign to the notification. The name you give will also be used as the subject text if you receive an email from this notification. You can also specify notification notes, and these will be included in the notification body text when it is sent. 

Finally, you must specify a recipient email address for the notification. This will normally be the email of notification creator, but note that a notification can have multiple recipients. 

![](/assets/images/notification2.png)

In step 2, choose the type of notification by specifying if a *URL* should be evaluated, or if a *SQL Expression* should be sent to the database.

For URL type notifications, you will enter the value for the URL that should be queried periodically. For example, https://www.horizon-reports.com or https://www.google.com.

For SQL Expression type notifications, a SQL Select statement that evaluates to a scalar 0/1 value (i.e. a boolean) is required. For example, in the Northwind sample database, we can check the orders table to see if any orders appear from Canada with the following query:

SELECT IIF(Count(Orders.OrderID)>0,1,0) FROM TABLE where Orders.Country='Canada'

This query will then be periodically sent to the database for evaluation, and if it evaluates to true, the notification will be sent.

After a successful notification is sent, you generally don't want to receive another notification message immediately the next time notifications are evaluated. Instead, you can set a sleep interval where the notification will not be evaluated or sent, before it goes back to being an active notification. Specify the sleep interval in minutes.

A URL type notification will normally be sent if a URL returns a response, and a SQL Expression type notification will normally be sent if a scalar value of 1 is returned. However, you can have the opposite behavior by turning on the *Invert notification* setting.

![](/assets/images/notifications.png)

Each notification in the list shows the recipients, whether or not the notification is currently sleeping.

To edit a notification, click the ![](/assets/images/editicon.png) button beside the notification name; that launches the Notification Wizard so you can change any settings you wish.

To delete a notification, click the ![](/assets/images/deleteicon.png) button beside the notification name.