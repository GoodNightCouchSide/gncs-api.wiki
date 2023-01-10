# Project management
We use GitHub Projects to organize and prioritize our work. On the project board are the tickets we want to do, in a prioritized order.
The tickets should be as small as possible, so one can be completed within one Pull Request. 
When you want to start on a ticket and you feel the ticket is too large, don’t hesitate to split it. 

## Tickets 
* When you start to work on a ticket, assign it to you
* Make sure you have only *one ticket in progress*
* When you open a Pull request, move the ticket to the 'In Review' column
* When your PR gets approved, move the ticket to 'Done'
* If you got requested changes, put it back to 'In Progress'

# Development
## Documentation
If something in the **project setup changes**, make sure it is documented in the README and the .env.example is up to date.
- use Adonis’ env.ts

## Submit a Pull request
Create a pull request to propose and collaborate on changes to a repository. These changes are proposed in a branch, which ensures that the default branch only contains finished and approved work.

1. Create a new topic branch to contain your feature, change, or fix: `git checkout -b <topic-branch-name>`
2. Make your commits follow the Commit Message Guidelines
3. Push your topic branch: `git push origin <topic-branch-name>`
4. Rebase against the main branch `git pull -r origin main`
5. :pray: Please **have another look at the files changed** before opening this PR :pray: 
6. [Open a Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) with a clear title and description.

For ambitious tasks, open a **Draft Pull Request**, in order to get feedback and help from the rest of the team.

**Keep your PR as small as possible**. Just like small change sets make deployments easier and decrease risk, submitting a small set of changes for review in your git pull request improves code quality, feedback, and understandability.

## Commit Message Guidelines
A commit message is a great way to identify your changes, a functional change should be contained in exactly one commit.

Each commit message consists of a header, a body, and a footer.
The header has a special format that includes a type, a scope, and a subject:

```
type(scope): subject
# blank line
<body>
```

### Specify the type
The type must be one of the following:

* `feat`: The new feature you're adding to a particular application
* `fix`: A bug fix
* `style`: Feature and updates related to styling
* `refactor`: Refactoring a specific section of the codebase
* `test`: Everything related to testing
* `docs`: Everything related to documentation
* `chore`: Regular code maintenance.

### Subject
The subject contains a succinct description of the change:

* use the imperative, present tense: "change" not "changed" nor "changes"
* don't capitalize the first letter
* no dot (.) at the end

### Body
Just as in the **subject**, use the imperative, present tense: "change" not "changed" nor "changes".
The body should include the motivation for the change and contrast this with previous behavior.

### Examples
```commit
feat(cat): add a unicorn to ride on

A sloth is not fancy enough, so we decided on a unicorn
```

## Everything about reviews
Reviews allow for discussion of proposed changes and help ensure that the changes meet the repository's contributing guidelines and other quality standards.

The [GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request#starting-a-review) provide a good tutorial how to review a PR.

When your PR was reviewed with comments or required changes:
* Mark it as a draft
* Fix all the changes
* Ask for help if you can't fix a thing alone or just don't know how
* Make sure you answered all questions
* Rebase against main again
* Un-Draft the PR again
* Ask for another review