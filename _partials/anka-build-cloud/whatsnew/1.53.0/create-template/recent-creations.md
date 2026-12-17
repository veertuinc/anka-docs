A job moves through `pending`, `creating`, `configuring`, and `pushing`, then `done` or `error`. The percent appears after Anka reports progress. **Cancel** stops a job that has not finished. The status becomes `Stopped`.

The curved-arrow button loads that job's options into the form. Type the guest password again if you set one.

The × button removes a finished job, including its debug log and screenshots. A failed create can show **Debug log** and screenshot buttons when those files were stored.

If the push succeeds but the node cannot delete the local VM, the job is done and the panel shows the delete error.

With resource management on, the list shows jobs for your owner groups.
