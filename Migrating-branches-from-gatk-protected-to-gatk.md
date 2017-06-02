You will need to migrate any branches you want to save from the `gatk-protected` repository to the newly-unified gatk repository (https://github.com/broadinstitute/gatk), and (re-)open PRs for them there. Here is how to do this:

1. First, in your old `gatk-protected` git clone, squash your branch down to a **single** commit using `git fetch && git rebase -i origin/master`, and push the squashed version to your branch in the protected repo using `git push -f`.

2. Take note of the commit ID for the single squashed commit in your gatk-protected branch. You'll need it in step 7 below.

3. Now, switch to your git clone of the public repo, https://github.com/broadinstitute/gatk. Switch to the master branch, bring it up to date, and make sure that it's clean and matches the latest commit on github.

4. Add gatk-protected as a remote repo using: `git remote add protected git@github.com:broadinstitute/gatk-protected.git`

5. Run `git fetch protected`

6. `git checkout -b your_branch_name` (Note: DON'T type "protected/your_branch_name" here, just type "your_branch_name")

7. Now cherry pick the single squashed commit from your protected branch into your public branch using:
    `git cherry-pick commit_id_from_your_protected_branch_from_step_2`

8. You may get conflicts during the cherry pick. If you do, resolve them in IntelliJ, then `git cherry-pick --continue`

9. `git push -u origin your_branch_name`

10. Open PR for the migrated branch.
