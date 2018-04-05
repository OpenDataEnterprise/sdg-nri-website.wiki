## Overview

SQL scripts to help manage the project database schema are contained under the `_sql` directory within the SDG National Reporting Initiative website repository. The subdirectories are organized as follows:

* `migration`: These scripts are meant to be run in numerical order to reach the latest schema state.
* `rollback`: These scripts are meant to help easily roll back a schema change as much as possible in case of issues, though it is recommended that database snapshots or dumps are used for this.
* `utility`: These are miscellaneous scripts that are meant to help perform certain tasks.

## Conventions

Any schema changes should be written down into a numbered SQL script with the format `0000_descriptive_name.sql` and committed to the repository under `_sql/migration`. This not only helps migrate schema for existing environments, but also provides a source of documentation as to what the state of those schema should be.

Although there are no formal database migration management tools in place, the naming convention is meant to follow common practice and make it easier to integrate such a tool if desired.

## Utility Scripts

The `utility` script directory contains a number of initial data loading scripts to seed the database. These should be run immediately after the initial `0000_create_initial_schema.sql` script has been executed.

The `sync.sql` script contains commands for syncing topic data from the database into data files for Jekyll's consumption. These are then used by Jekyll when generating the site.