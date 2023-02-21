# Our Git Strategy

For the purposes of this project, we use the [https://docs.github.com/en/get-started/quickstart/github-flow](Github Flow). You can find everything you need to help you with this strategy within the documentation that Github provides.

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

# Adding the Git Commit Message Template
`git config commit.template path/to/.git/COMMIT_MESSAGE_TEMPLATE.md`

# Github Actions