## Release basics

We use the GitFlow branching methodology for all AutomateWoo repos. Check out the [Managing Merges and Releases](https://github.com/woocommerce/automatewoo/wiki/Managing-Merges-and-Releases) doc if you haven't already.

You should use GitFlow to create a release branch. When the branch is ready for deployment you should finish the release with GitFlow and tag the merge commit to `trunk` with the version number.


## Overview

- Create the **release milestone** in GitHub if it doesn't already exist (issues and PRs should be added).
- Create the accompanying GitHub **pull request** with the `hotfix/x.x.x` or `release/x.x.x` branch ([example PR](https://github.com/woocommerce/automatewoo-subscriptions/pull/54)).
    - See the [Release or Hotfix step](#release-or-hotfix) below to create the branch.
- Work through the **Step-by-step guide** ([below](#step-by-step-guide)) to prep the PR, release and deploy.

### Other Requirements and Reading

- *gitflow-avh* is used to manage the flow process: <https://github.com/petervanderdoes/gitflow-avh>


**Note:** We do **NOT** deploy the **AutomateWoo - Subscriptions** extension on **WooCommerce.com** or **AutomateWoo.com**. To make a release, only create one in GitHub. 

## Step-by-step guide

1. Start release branch with GitFlow <a id="release-or-hotfix"></a>
    - If your local repo isn't already using flow, `$ git flow init` with everything as default except the production release branch (should be set to `trunk`), and no tag format
    - If no branch exists, `$ git flow [hotfix/release] start`
    - Merge corresponding `fix/` or `feature/` branches, or cherry-pick commits onto the branch
1. Update `changelog.txt`
    - Add an entry with the date and notes:
      - The date should be completed and include month and day (e.g., `2020-10-20`)
      - No period after each note
    - Commit the changes to the release branch
1. Update the version constant and comment header values in `automatewoo-subscriptions.php` 
    - *`* Version:`*  in header docblock
    - The `$version` variable in the `AutomateWoo_Subscriptions` class
1. Check unit tests are passing (Travis)
    - Wait for them to finish if there are any new ones queued in GitHub.
    - We have had to do empty commits in the past if the last push to the release PR didn't activate Travis 
1. Finish the release (using `release` or `hotfix` where appropriate).
    - `$ git flow release finish -n x.x.x`
      - This will merge the branch into `trunk` and `develop` _without tagging_
    - No change to merge message (`Merge branch 'hotfix/x.x.x' into trunk`)
    - Fix any conflicts with develop and commit (msg: `Merge tag 'x.x.x' into develop)`
    - **IMPORTANT** Ensure that the changes are pushed to the repo branches by finishing with:
        - DEVELOP `$ git push`
        - TRUNK `$ git push`
        - `$ git push --tags`

### Translations and Release Candidates

Refer to the [AutomateWoo Release and Deploy](https://github.com/woocommerce/automatewoo/wiki/AutomateWoo-Release-and-Deploy) guide for more information.