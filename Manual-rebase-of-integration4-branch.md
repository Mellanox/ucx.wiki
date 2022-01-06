The integration4 branch in Mellanox/ucx fork is being rebased automatically by an [Azure pipeline](https://dev.azure.com/ucfconsort/ucx/_build?definitionId=25&_a=summary) job.
In case of a rebase failure, there will by an email notification, and the branch tip will not change.
> NOTE: Please open the link above to view job results. Sometimes the link from email is not accessible.

The procedure to rebase manually is:
1. Create a backup tag for integration4 head, and push it to github.com/Mellanox/ucx repo.
   The tag format is: `int4_backup-<year>.<month>.<day>-<counter>`
   For example: https://github.com/Mellanox/ucx/releases/tag/int4_backup-2021.12.19-01
1. Rebase integration4 manually on top of openucx/ucx master branch
1. Make sure the code compiles and basic tests pass (depending on rebase scope)
1. Force-push the changes to integration4 in Mellanox/ucx fork
1. (Optional) Re-run the failed Azure rebase job to make sure it can pass now
