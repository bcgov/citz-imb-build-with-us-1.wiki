# Our Git Strategy

For the purposes of this project, we use the [Github Flow](https://docs.github.com/en/get-started/quickstart/github-flow). You can find everything you need to help you with this strategy within the documentation that Github provides.

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base' } }%%
    gitGraph
        commit
        commit
        branch feature_branch
        checkout feature_branch
        commit
        checkout main
        commit
        commit
        checkout feature_branch
        commit
        commit
        checkout main
        merge feature_branch
        commit
```

# Branching

To create a branch, do the following within the local clone of this repository while in your local terminal:

`git checkout -b [NAME_OF_BRANCH]`

Typically, branches should be created with the following naming convention:

`[PROJECT_NAME-TICKET_NUMBER]:[TICKET_NAME]`

If your team isn't using a ticketing service like JIRA, make sure that the branch name is less than 50 characters long, but descriptive enough so that someone else is aware of the item you're working on.

# Adding the Git Commit Message Template

Git commit messages are meant to be as descriptive as possible, while being as brief as possible.

Normally, aim to have a commit message less than 50 characters in length. Detail about what you're trying to solve and how you solved the problem you're working on can be provided in the Pull Request template.

# Pull Request Template

When submitting code for peer review, please make sure to fill out the pull request template provided. This ensures that your peers understand what you're trying to accomplish before reading your code in review.

# Peer Review

Code under peer review is a blameless and shameless activity. Approach a pull request with learning in mind.

Always:
* Ask questions if you see something you don't understand.
* Put code into review if you think best practices are not being followed.
* Have constructive conversations with your peers. We're all on the same team.

# Github Actions

Github Actions are performed on Pull Request as a part of our Continuous Integration strategy. They ensure that the code submitted meets maintainability guidelines, as well as making sure that applications under review are never in a broken state before deployment.

Github Actions are also utilized to build, tag and deploy our application into the BC Gov Silver Openshift cluster. They utilize the dockerfiles and docker-compose file found in this repository in order to accomplish said tasks.