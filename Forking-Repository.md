[Home](.) >  [Developer](Developer) > [Contributors](Contributors)  > **Forking Repository**
***

## Forking Repository

A fork is a copy of a repository that you want to make changes to. Instead of using a single Git repository as the "central" codebase, forking a repository gives every developer their Git Repositories. Each contributor has two Git repositories: private local, and public.

The advantage of the forked repository is that contributions can be integrated without needing everybody to push to a single central repository. Developers push to their git repositories, and only the administrator of the original repository can merge the forked repositories. The administrator accepts developers' commits without giving them written access to the official repository.

Note: The options below are suggestions on how Forminator partners can fork CHEFS Repository and manage their forked repository.







### First Option:

![image](https://github.com/bcgov/common-hosted-form-service/assets/87393930/ff4da4f3-aac5-40c5-8f84-5d37e8e25e2e)

* Create a fork of Chef's repository into the Ministry's Github.[Git Branching and Pull Request Workflow](https://bcdevex.atlassian.net/wiki/spaces/CCP/pages/963117057) 

* Clone forked repo.

git clone https://github.com/MinistryA/common-hosted-form-service.git - Connect your Github account 

* Create a feature|bug fix branch.

git checkout -b  feature/<ticket id>-<ticket-title-short>

* Push local changes to remote feature|bug branch.

git add 

git commit -m "your commit message here"

git push

* When ready, create PR to merge changes from the feature|bug branch to the master of the forked repo.

* Create PR from the Forked branch to the main Chef Repository master branch.






### Second Option:

![image](https://github.com/bcgov/common-hosted-form-service/assets/87393930/7b95fc22-eafa-4294-aa13-205c3caf852c)


* Create a fork of Chef's repository into the individual developer's Github. 

[Git Branching and Pull Request Workflow](https://bcdevex.atlassian.net/wiki/spaces/CCP/pages/963117057) 

* Create a feature|bug fix branch.

git checkout -b  feature/<ticket id>-<ticket-title-short>

Before pushing local changes, update local changes with the remote features branch.

git pull origin features

* Push or publish local changes to feature|bug fix branch.

git add .

git commit -m "your commit message here"

git push

* When ready, create PR to merge changes from the feature|bug branch to the CHEFS Repository features branch.

* Before creating PR from the feature branch, update it with the master branch.

git fetch origin features

git switch features

git pull origin

* Create PR from the feature branch to the main Chef Repository master branch.







### Third Option

![image](https://github.com/bcgov/common-hosted-form-service/assets/87393930/3782b91d-1f24-4970-9d15-66d56fdfe6d1)

* Create a fork of Chef's repository into the individual developer's Github. 

[Git Branching and Pull Request Workflow](https://bcdevex.atlassian.net/wiki/spaces/CCP/pages/963117057) 

* Create a feature|bug fix branch.

git checkout -b  feature/<ticket id>-<ticket-title-short>

* Before pushing/publishing the feature|bug branch to remote, update it with the master branch.

git pull origin

* Push or publish local changes to feature|bug fix branch.

git add .

git commit -m "your commit message here"

git push

* Create PR from the feature branch to the main Chef Repository master branch.







## Creating and Merging Pull Requests from partners

![image](https://github.com/bcgov/common-hosted-form-service/assets/87393930/6e522377-22cb-4224-b109-c06a355d20a0)

* Create a PR from the forked CHEFS Repository to the CHEFS master branch. Check out a more detailed guide on creating from a forked repository https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork0

* The PR will be automatically deployed to PR Environment in the Openshift and will start test automation. Note: the forminators team will not review the code until the automated test is passed.

* Request code review from the partners. Access will be given to UI/UX designers, product owners, and other stakeholders to review the change
Two scenarios can make the forminators team lead to reverting the changes:

If designers are not satisfied with the UI and want improvements to be implemented by the partner developers

If the forminators team product owner declines the change. It is believed there would have been high-level conversations between the product owners which should make this scenario happen less often

* Once the change is approved by the product owner and UI/UX designers, the forminators team developers will begin technical review.

* The code review process will continue until the PR

is approved after all requirements are satisfied.

is declined if the reviewers think the work is not ready for a pull request

* If the PR is approved, it will be merged into the master branch of the CHEFS Repository

* The change will automatically deploy to the dev environment after merging the PR to the master branch.

* Once approved, the forminators team lead will deploy the change to the test environment, where further smoke or sanity checks will be done.

* Once the feature is ready for production, the forminators team lead will deploy it to the production environment.
