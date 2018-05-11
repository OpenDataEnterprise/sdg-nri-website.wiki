## Introduction

[Forest](https://forestadmin.com/) is an SaaS (Software as a Service) admin panel that provides an easy-to-set-up interface for users to interact with their databases.

## Logging in

To access the admin panel, first you'll need to log in to [Forest](https://app.forestadmin.com/).

**Note:** If you do not have an account, an existing administrator will need to invite you to join a project team.

Once you authenticate with Forest, the project selection screen should appear. Select the SDG National Reporting Initiative project.

![](images/forest-ui-project-selection.jpg)

You should be automatically redirected to the project dashboard. The dashboard view provides statistics about the data at-a-glance.

![](images/forest-ui-dashboard.jpg)

## Managing data

To access the data tables, select `Data` from the expanded menu on the left-hand side.

![](images/forest-ui-sidebar-data.jpg)

This should give you a view of the configured data tables. Records for each table are returned in pages, with a maximum number of records per page. You can navigate between pages through the control in the lower-right corner.

![](images/forest-ui-pagination-control.jpg)

The search bar at the top also allows you to more directly search for a particular record, or create a filter on the current table.

### Creating new records

From any collection view, there should be a green button with a plus icon in the upper-right corner. Select the button to open the form to create a new record in the current collection.

Simply fill out the form fields and then select the `Create` button in the bottom-right corner to submit your changes, or `Discard` to cancel the form.

![](images/forest-ui-create-record.jpg)

## Caveats and Limitations

* Forest is meant to provide an interface for managing project data. It is not meant specifically for editing content on the website.
* The technologies underlying Forest do not fully support some of the more specific PostgreSQL features used by the project, and as such, Forest may potentially run into issues when fetching data under certain circumstances.
* Unfortunately, the list of field editing widgets is currently somewhat limited and cannot be customized.
