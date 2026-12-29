---
layout: default
title: What's New in this Release
nav_order: 2
parent: Home
---

# Version 1.5

* Horizon Reports now supports a new report type called a [Notification]({% link _docs/configuration/notifications.md %}). A notification allows you to periodically evaluate a SQL Expression or check a URL for a certain condition (for example, a notification that checks if a URL is not available), and will send an informational email if the condition is true. 

* Added support for dynamically evaluating ask-at-runtime [filter values]({% link _docs/creating-reports/filtering/including-records.md %}) that use a database expression, so that when the report is run, you get the evaluated value pre-filled for that condition.

* Email based [MFA]({% link _docs/configuration/configuration.md %}) is now a supported option. 

* An administrator can force MFA on for a user. In that case, email based MFA will be used for the user's [filled in email address]({% link _docs/configuration/security.md %}). 

* The old Saved Email Addresses tab in Options is now called [Manage Email Addresses]({% link _docs/configuration/configuration.md %}). It also has a new Change Email Address button available that allows you to replace/rename an existing email recipient in schedules and reports. 

* You can now specify just a reply to email address in email settings, but leave all other settings blank. This allows you to use the default email settings defined for the project, but with a customized reply to setting. 

* Greatly improved the performance when bulk deleting reports from the [Manage Reports]({% link _docs/configuration/managing-reports.md %}) dialog.

* [Templates]({% link _docs/creating-reports/templates.md %}) now automatically get reloaded when one has been edited. 

* You can now toggle the display of the real table and fields names from the filter step of the report wizards. 

* When creating a [SQL passthrough report]({% link _docs/creating-reports/sql-passthrough.md %}), a progress indicator is now displayed when evaluating the query. 

## Bug Fixes

* Fixed a bug that caused only the date part of a schedule trigger to get converted to UTC. 

* Fixed an issue with typeahead lookups not working in some places. 

* Fixed an issue that allowed saving a broken expression based filter. Also allowed opening reports with this problem so they can be repaired. 

* Fixed a bug that caused a formula to be added multiple times to a report. 

* Fixed a bug where customized join settings for a report were not saved properly. 

* The fields in the security dialog should now be ignored by password manager addons in the browser.

* Fixed a bug that prevented editing the export options for a report from the preview window.

* Fixed a bug with cron triggers not being loaded properly when editing an existing schedule.

* Fixed a bug where duplicate roles would appear in the Manage Tags dialog.

* A report now requires at least one field to be added to it before it can be filtered.

* Fixed an issue causing the wrong Created On date to be displayed for a template.



