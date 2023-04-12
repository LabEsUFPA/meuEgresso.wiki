# Branches

### Model:

> [type] / [objective_of_the_task]
> 

### Example:

> docs/create_branch_pattern
> 

# Pull Requests

The title of the PR is almost like the commit message pattern:

- **type** of the code modification
- **scope** showing where the modification were done
- **objective of the task** has to be objective and clear

### Example:

> [type] (scope): [objective of the task]
> 

> feat(services.controller): add new user creation endpoint
> 

### ⚠️ Always link the notion task on the PR description and vice versa!!⚠️

# Commit messages

A properly formed Git commit message line should always be able to complete the following sentence:

### Example:

> [type] (scope): [message]
> 

## Types

- **fix**: a commit of the type fix patches a bug in your codebase.
- **feat**: a commit of the type feat introduces a new feature to the codebase.
- **BREAKING CHANGE**: a commit with a footer BREAKING CHANGE: or appends a "!" after the type/scope, introduces a breaking API change (correlating with MAJOR in Semantic Versioning). A BREAKING CHANGE can be part of commits of any type.
- **chore**: Build process or auxiliary tool changes
- **ci**: CI-related changes
- **docs**: Documentation only changes
- **style**: Markup, white space, formatting, missing semicolons
- **refactor**: A code change that neither fixes a bug nor adds a feature
- **test**: Adding, removing, or refactoring tests

## Scope

A scope may be provided to a commit’s type, to provide additional contextual information and is contained within parenthesis, e.g., feat(parser): add the ability to parse arrays.

## Message

The message contains a succinct description of the change:

Use the imperative, present tense: "change" not "changed" nor "changes"
No dot (.) at the end.

### Example:

> [feat] (products.builders): create sub-products build method
> 

## The 7 rules of an excellent commit message:

1. Use the message to explain what and why vs. how
2. Limit the message to 50 characters
3. Summary in the present tense. Not capitalized.
4. Do not end the message with a period
5. Use the imperative mood in the message