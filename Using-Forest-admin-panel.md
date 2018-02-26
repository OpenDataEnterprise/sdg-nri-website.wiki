To access the admin panel, log in at [Forest](https://app.forestadmin.com).

Once you're logged into the admin panel, select _Data_ in the sidebar.

![](images/guide-admin-ui-access-data.png)

This should give you a view of the configured data tables.

## Managing resources

Under _Data_, select _Resources_, then select any record for an overview.

There are two primary items to note for resources.

### Publishing a resource

First, the API is set to **only** return resources that have their `publish` field set to `true`. This means that in order for a resource to display on the website, this field **must** be set to `true`.

The resulting field should appear like this for a published resource:

![](images/guide-admin-ui-publish.png)

### Setting a featured image

The second item to note is being able to set a featured image. When editing a resource, select the field labeled `Image URL`. If an image is already set, simply select the image to bring up the file upload interface. Otherwise, select the blank box that says _Upload a file_.

Once a file has been selected for upload, it is uploaded to Amazon S3 using the resource's UUID as its filename.

## Managing submissions

In the list of tables, select _Submissions_. If you're looking specifically for unreviewed submissions, select _Unreviewed_ under _Submissions_.

![](images/guide-admin-ui-submissions.png)

Select any entry to activate the overview for that record. In the upper-right corner, there should be an _Edit_ button that allows you to edit any fields that have not been marked _read-only_.

![](images/guide-admin-ui-edit.png)

Currently, resources still need to be marked for publication separately, so be sure to do that first before marking a submission as _Accepted_.