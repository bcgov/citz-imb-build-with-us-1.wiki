# Our Git Strategy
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