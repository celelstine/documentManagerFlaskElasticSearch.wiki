# Git Convention

We do not intend to impose law but I desire to maintain a convention that would support easy and smooth collaboration amongst developers.
The content of the page is a reference to our convention and git.
We also desire excellence, so please send your feedback.

## Branch Naming conventions

Branches being created should have the following format:

3-4 word story description

#### Example

chore/111504508/save-the-world

The story type indicates the context of the branch and should be written in full and with lowercase letters:

feature chore bug release The story description is a summary about the purpose of the branch.It is delimited with hyphen (-). For example, travis-ci-setup

## Commit Convention
A commit message consists of a **header** and  a **body**, separated by a blank line.

Any line of the commit message cannot be longer than **100 characters!** This allows the message to be easier to read on github as well as in various git tools.
```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
```


#### Message Header
The message header is a single line that contains succinct description of the change containing a **type**, an optional **scope** and a **subject**.

##### `<type>`
This describes the kind of change that this commit is providing.
* feat (feature)
* fix (bug fix)
* docs (documentation)
* style (formatting, missing semi colons, …)
* refactor
* test (when adding missing tests)
* chore (maintain)

#####`<scope>`
Scope can be anything specifying place of the commit change. For example **events**, **userModel**, **authorization**, **authentication**, **loginPage**, etc...

#####`<subject>`
This is a very short description of the change.
* use imperative, present tense: “change” not “changed” nor “changes”
* don't capitalize first letter
* no dot (.) at the end

#### Message Body

* just as in `subject` use imperative, present tense: “change” not “changed” nor “changes”
* includes motivation for the change and contrasts with previous behavior
* You can used these links for reference [writing-git-commit-messages](http://365git.tumblr.com/post/3308646748/writing-git-commit-messages) and [a-note-about-git-commit-messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)


#### Message Example

```
feat(kafka): implement exactly once delivery
- ensure every event published to kafka is delivered exactly once
- implement error handling for failed delivery
[Delivers #130635935]
```

### PR Conventions

The title of the PR should be story description

Example: Build HQ for meetings

#### PR Description Template (Markdown)

The description should contain the following headings and the related content:

    #### What does this PR do?
    #### Description of Task to be completed?
    #### How should this be manually tested?
    #### Any background context you want to provide?
    #### Screenshots (if appropriate)
    #### Questions: