# Pull Request, Staging, and Production Deployment Process

Use this process for a feature branch that will be tested in an isolated staging environment and released to production.

> **Prerequisites**
>
> - Use GitHub.com for the review PR and the internal NLR GitHub Enterprise mirror for deployment Actions, labels, and the staging URL. The deployment workflows are intentionally disabled on GitHub.com.
> - You need permission to push the branch, manage the internal deployment PR's labels, run Actions, and merge to `master`.
> - `master` requires one approving review. Do not merge while tests, staging validation, or the latest deployment run are incomplete or failing.

## 1. Prepare the feature branch

1. Create the feature branch from current `master`.
2. Make and test the change locally.
3. Push the feature branch to GitHub.com and allow the internal mirror to synchronize it.
4. Keep the branch rebased or merged with current `master` as needed, then repeat local tests after resolving conflicts.

## 2. Open the PR directly into `master`

1. On GitHub.com, open a pull request with the feature branch as the **compare** branch and `master` as the **base** branch.
2. **Do not open an intermediate PR into `develop`.** The release path is feature branch -> `master`.
3. Add a clear test plan and request review.

## 3. Deploy the feature branch to branch-specific staging

1. In the internal NLR GitHub Enterprise mirror, open the matching deployment PR from the feature branch into `master`.
2. Apply the `deploy` label to that internal PR.
3. Open the **Actions** tab, select the **Deploy** workflow, and follow the run for the feature branch.
4. Wait for **Deploy Metadata** and **Deploy Staging** to succeed.

A push to any branch triggers the workflow, but deployment metadata gates the actual staging deployment. A new feature branch is not opted into staging by a push alone: it needs the open internal deployment PR with the `deploy` label. After that opt-in, normal pushes to the branch automatically redeploy its branch-specific staging application and database. If another push supersedes a running deploy, concurrency cancels the older run; validate the newest run only.

After **Deploy Staging** succeeds, open the internal deployment PR and use its **View deployment** button to open the URL attached to the branch-specific GitHub deployment environment.

## 4. Restore recent production data into branch staging

Restore data only when realistic production-like data is needed. The restore **replaces that feature branch's staging database** with the latest available production-data snapshot subset. It does not restore into production, and it must never be used as a production operation.

Use either supported path in the internal mirror:

- **PR label:** Apply `deploy-db-restore` to the deployment PR. The label event starts the next **Deploy** run with a one-time restore, and the workflow removes the ephemeral label afterward.
- **Manual run:** Open **Actions** -> **Deploy** -> **Run workflow**. In **Use workflow from**, select the feature branch, enable `db-sync-restore`, and select **Run workflow**.

Always confirm the selected ref is the feature branch, not `master`. The `db-sync-restore` input is staging-only.

The **DB Sync Dump** workflow creates a new production snapshot nightly at 05:40 UTC (10:40 PM MST / 11:40 PM MDT). If a fresher snapshot is required, an authorized operator can run **DB Sync Dump** manually before starting the restore.

## 5. Re-test and review status

1. Wait for the newest **Deploy** run to finish. For a feature branch, **Deploy Staging** must pass and **Deploy Production** should be skipped.
2. Re-open **View deployment** and test the branch-specific staging URL, including database-dependent behavior after a restore.
3. On the GitHub.com PR, review the **Checks** tab and confirm the `test` check passes for the current code.
4. Address review feedback, push updates, and repeat staging tests. Each push automatically redeploys while the internal deployment PR remains open with `deploy`.
5. Obtain at least one approving review.

## 6. Merge into `master`

Merge the GitHub.com feature PR directly into `master` only after the latest checks, staging deployment, staging tests, and review are complete. Do not route the change through `develop`.

## 7. Monitor the automatic production deployment

The mirrored push to `master` automatically starts **Deploy**. Deployment metadata selects the primary staging and production environments for `master`; **Deploy Production** runs only after **Deploy Staging** succeeds. No separate production promotion or manual workflow dispatch is required.

In the internal mirror, open **Actions** -> **Deploy**, select the `master` run created by the merge, and confirm **Deploy Metadata**, **Deploy Staging**, and **Deploy Production** succeed.

## Cleanup

Close the internal deployment PR after the release is complete. Its close event requests removal of the branch-specific staging deployment and database. The **Undeploy Closed PRs** workflow also cleans closed-PR staging resources daily at 16:23 UTC (9:23 AM MST / 10:23 AM MDT) and can be run manually if cleanup must be retried. Delete the feature branch after its staging resources are no longer needed.
