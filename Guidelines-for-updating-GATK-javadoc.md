This document is here at the request of the GATK Communications Team and outlines the general steps involved when updating GATK tool documentation. External contributors may also wish to follow these guidelines. 

- To make changes to Picard tool javadoc, do so in the [_picard_ repository](https://github.com/broadinstitute/picard). A GATK release will reflect the changes in the latest release of Picard. The guidelines should still apply.
- For javadoc to translate to [gatkDoc](https://github.com/broadinstitute/gatk/blob/master/README.md#gatkdocs) and ultimately end up on the GATK forum, certain feature tags must be present. See the wiki article [here](https://github.com/broadinstitute/gatk/wiki/GATK4-Documentation-Generation) for details on the Barclay system and its annotations.
- For how to update the [GATK Forum tool documentation](https://software.broadinstitute.org/gatk/documentation/tooldocs/current/) for the latest gatk release, see instead the wiki article [here](https://github.com/broadinstitute/gatk/wiki/How-to-update-gatk-tools-doc-with-latest-version).

---
## If you are not currently a contributor and are requesting documentation updates

Please post requests to the GATK forum at [https://gatkforums.broadinstitute.org/gatk/discussions](https://gatkforums.broadinstitute.org/gatk/discussions). The GATK Frontline Support team will consider and process your request on your behalf.

If you are a developer yourself and feel strongly about the updates you want, you may submit a new issue ticket directly in the repo at [https://github.com/broadinstitute/gatk/issues](https://github.com/broadinstitute/gatk/issues). Please note it may be a while before a developer sees or considers your request.

---
## If you will directly make documentation updates to the codebase
Changes should start as an issue ticket discussion with [one of the current developers](https://github.com/broadinstitute/gatk/graphs/contributors) and lead to a pull request (PR) in the respective codebase. An outline of the steps follow.

These steps presume rudimentary knowledge of [git version control practices](https://git-scm.com/book/en/v1/Getting-Started-About-Version-Control) and a GitHub account. You can either make git-tracked updates (i) [using the GitHub web UI](https://guides.github.com/activities/hello-world/) or (ii) through the [terminal verison of _git_](http://rogerdudler.github.io/git-guide/). Consider use of tools such as [intelliJ IDEA](https://www.jetbrains.com/idea/) or [SublimeText](https://www.sublimetext.com/). For intelliJ, ask Broad BITs for the license key or consider taking advantage of the free thirty-minutes per session the software offers as of this writing.

1. Discuss exactly the scope of changes, via gatk repo github issue ticket.
1. Make GoogleDoc version of the document in question. Please do so in the _DSDE>DSDE Internal>Comms Team Internal>GATK documentation_ folder and share access with those involved appropriately.
1. Propose and track changes so they are clearly visible.
1. Get feedback from an expert.
1. Incorporate feedback to GoogleDoc version. 
1. To a git branch of the codebase, make changes to the code, either via the GitHub web UI or through IntelliJ as mentioned above. 
1. Commit changes and note changes in the commit message. 
1. Make a pull request, attach the issue ticket to the PR, and assign the developer to review. Ideally, the PR needs to be reviewed by someone from the GATK Methods Development team, in particular, if any changes are to outside of the javadoc portion.
1. Once Travis checks pass and the reviewer gives the go-ahead, merge changes. The reviewer may request additional changes so expect to iterate over steps 3-9. 
1. Delete the branch. The master branch and the next release of GATK will reflect updates.

---
Here is an example set of issue ticket and PR illustrating the outlined process:

- https://github.com/broadinstitute/gatk/issues/5409 
- https://github.com/broadinstitute/gatk/pull/5601 

And here is an issue ticket with additional details in the context of GATK4.0.0.0 tool document updates.

- https://github.com/broadinstitute/gatk/issues/3853

---
## ERRATA

1. LaTeX rendering use e.g. `<img src="http://latex.codecogs.com/svg.latex?$$ refRatio = \frac{min(X[0][0], X[0][1])}{max(X[0][0], X[0][1])} $$" border="0"/>` as illustrated in https://github.com/broadinstitute/gatk/pull/5703. The equation starts and ends with `$$`.