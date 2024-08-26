In order to keep all contributions standardised, we request that contributors follow certain guidelines when it comes to things such as pull requests, branches and commits

Contributions are broadly categorised into 3 different categories - 
* **Feature** - Any contribution that adds new functionality to the library, must be tagged as a feature. 
* **Bugfix** - Any contribution that fixes an existing bug in the library, is a bugfix.
* **Task** - These are contributions that generally do not fall into any of the above 2 categories. These can be things such as updating documentation, adding unit tests etc. If you're confused whether your contribution a feature/bugfix or not, then its probably a task :)

### Branch naming convention

Pushing changes to the master branch directly is prohibited, and therefore, disabled. Any and all changes must come in the form of Pull Requests (PRs), and for creating PRs, contributors need to create their branches. The naming convention on these branches is simple. It needs to follow the following syntax - 
> \<contribution-type\>-\<small-description-of-contribution\>

Here, contribution-type refers to either feature, bugfix, or task. So for e.g, the following are valid branch names as per the convention -

* feature-add-disable-mock-functionality
* bugfix-fix-mock-not-getting-saved
* task-add-unit-tests-for-mock-list-component

The following are **NOT** valid names for branches, since they are missing the contribution-type section

* add-ng15-compatibility
* remove-angular-material-dependency

### Commit guidelines

Once a branch has been created, the next step to get your contribution into the library is via commits. Here, we request that all commits follow this format - 

> [\<contribution-type\>] \<small-commit-description\>

Also, while making commits, please try to ensure that the description in the commit message relates to the changes being committed. Please try and avoid making multiple commits with the same commit message. 

Following are some **valid** commit messages - 

* [Task] Updated documentation for mock-list component
* [Bugfix] Fixed issue where switching to mock-test component would log an error to the console
* [Feature] Added datatable to mock-list component

Following are **invalid** commit messages - 
* Updated documentation for mock-list component
* Fixed issue where switching to mock-test component would log an error to the console
* Added datatable to mock-list component

### Pull Request Guidelines

After all of your code has been committed and pushed to your branch, the final step before your contribution is available in the next release is to create a Pull Request (PR) for it. Creating a PR is easy, and you should be able to find plenty of guides online on how to do so. You only need to keep in mind, the following points while creating a PR - 

* The title for the PR must follow a format similar to the commit message guideline
> [\<contribution-type\>] \<small-description\>

* The description of the PR must follow the default template already provided. Make sure to check the corresponding boxes. In cases where some boxes are not applicable (for e.g., for contributions where unit tests are not applicable), make sure to mention so under the 'Other Information' section of the description.
* You can also use the 'Other Information' section to include any details that you wish the reviewers to know during code review.
* Make sure to add a tag corresponding to the type of contribution the PR makes. For a _TASK_ PR, add the 'task' tag, 'bugfix' for _BUGFIX_ contribution and 'feature' for _FEATURE_ PRs