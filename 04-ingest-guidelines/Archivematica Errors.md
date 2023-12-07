Archivematica sometimes encounters errors during processing. Errors can be fatal or non-fatal:
- Fatal error = Archivematica cancels the transfer process without completion.
- Non-fatal error = Archivematica throws an error message but continues processing the transfer to completion.

In the Archivematica Dashboard, errors are flagged as highlighted (red) microservices jobs.
- Error reports can also be accessed from the Archivematica **Administration > Failures** tab.
- In most cases, Archivematica will also send an error report email to selected users (controlled by a setting on their user profile).
- Some non-fatal errors (e.g. format identification failures) will not be captured on the Archivematica **Failures** tab and can only be accessed from the Dashboard job.

In the AIS, use the **Errors** tab in the [AIP](https://github.com/SFU-Archives/ais-database/wiki/AIP) record to document errors, especially non-fatal ones.
- Describe the error, e.g. giving the name of the Archivematica microservice and the problem.
- You can copy the Archivematica error message into the `error_descripton` field if feasible.
- Enter / select the file extensions involved in the error.

From the AIS, you can output an *Error report* as a pdf for the **Collection file** (optional).

`Last updated: Dec 7, 2023`
