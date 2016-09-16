# Contributing to Rock

:+1::tada: First off, thanks for taking the time to contribute! :tada::+1:

The following is a set of guidelines for contributing to [Rock](https://github.com/SparkDevNetwork/Rock) and its packages, which are hosted in the [Spark Development Network organization](https://github.com/SparkDevNetwork) on GitHub.
These are just guidelines, not rules, use your best judgment and feel free to propose changes to this document in a pull request.

#### Table Of Contents

[What should I know before I get started?](#what-should-i-know-before-i-get-started)
  * [License](#license)
  * [Rock and Plugins](#rock-and-plugins)

[How Can I Contribute?](#how-can-i-contribute)
  * [Reporting Bugs](#reporting-bugs)
  * [Suggesting Enhancements](#suggesting-enhancements)
  * [Your First Code Contribution](#your-first-code-contribution)
  * [Pull Requests](#pull-requests)

[Styleguides](#styleguides)
  * [Git Commit Messages](#git-commit-messages)
  * [JavaScript Styleguide](#javascript-styleguide)
  * [C# and ASPX Styleguide](#c-and-aspx-styleguide)
  * [CSS and Less Styleguide](#css-and-less-styleguide)
  * [SQL Styleguide](#sql-styleguide)

[Additional Notes](#additional-notes)
  * [Environment and Diagnostics Information](#environment-and-diagnostics-information)
  * [Issue and Pull Request Labels](#issue-and-pull-request-labels)

## What should I know before I get started?

### License

By contributing your code, you agree to license your contribution under the [Rock Community License Agreement](https://www.rockrms.com/license).  We also need you to sign and send a scanned copy of the [Spark Contributor Agreement](http://www.rockrms.com/Content/RockExternal/Misc/Contributor%20Agreement.pdf) back to the Spark Secretary (Secretary @ sparkdevnetwork.org ) to keep the lawyer off our backs. 

### Rock and Plugins

The power of Rock is that it isn't limited by what the core team provides. Instead the community is able to extend Rock to the furthest reaches of their creativity and abilities. Rock [can be extended](https://www.rockrms.com/Rock/Developer/BookContent/26/26) through plugins, themes, workflow actions, jobs, and external applications added through the Rock Shop or manually.
Because Rock is so extensible, it's possible that a feature you've become accustomed to in Rock, or an issue you're encountering isn’t coming from a bundled feature at all, but rather a plugin you’ve installed.
Contact information for products purchased in the Rock Shop are available on the item page in the store.

## How Can I Contribute?

### Reporting Bugs

This section guides you through submitting a bug report for Rock. Following these guidelines helps maintainers and the community understand your report :pencil:, reproduce the behavior :computer: :computer:, and find related reports :mag_right:.

Before creating bug reports, please check [this list](#before-submitting-a-bug-report) as you might find out that you don't need to create one. When you are creating a bug report, please [include as many details as possible](#how-do-i-submit-a-good-bug-report) and be sure to fill out the provided template.

#### Before Submitting A Bug Report

* **Check the [Rock Developer Q & A site](http://www.rockrms.com/Rock/Ask/Developing)** for a list of common questions and problems.
* **Determine [which repository the problem should be reported in](#rock-and-packages)**.
* **Perform a [cursory search](https://github.com/issues?q=+is%3Aissue+user%3ASparkDevNetwork)** to see if the problem has already been reported. If it has, add a reaction to the existing issue instead of opening a new one or commenting.

#### How Do I Submit A (Good) Bug Report?

Bugs are tracked as [GitHub issues](https://guides.github.com/features/issues/). After you've determined [which repository](#rock-and-plugins) your bug is related to, create an issue on that repository and provide the following information.

Explain the problem and include additional details to help maintainers reproduce the problem:

* **Use a clear and descriptive title** for the issue to identify the problem.
* **Describe the exact steps which reproduce the problem** in as many details as possible. For example, start by explaining how you started Rock, e.g. which command exactly you used in the terminal, or how you started Rock otherwise. When listing steps, **don't just say what you did, but explain how you did it**. For example, if you moved the cursor to the end of a line, explain if you used the mouse, or a keyboard shortcut or an Rock command, and if so which one?
* **Provide specific examples to demonstrate the steps**. Include links to files or GitHub projects, or copy/pasteable snippets, which you use in those examples. If you're providing snippets in the issue, use [Markdown code blocks](https://help.github.com/articles/markdown-basics/#multiple-lines).
* **Describe the behavior you observed after following the steps** and point out what exactly is the problem with that behavior.
* **Explain which behavior you expected to see instead and why.**
* **Include screenshots and animated GIFs** which show you following the described steps and clearly demonstrate the problem. You can use [this tool](http://www.cockos.com/licecap/) to record GIFs on macOS and Windows.
* **If the problem wasn't triggered by a specific action**, describe what you were doing before the problem happened and share more information using the guidelines below.

Provide more context by answering these questions:

* **Can you reproduce the problem on a fresh install or the [demo site](http://rock.rocksolidchurchdemo.com/)?**
* **Did the problem start happening recently** (e.g. after updating to a new version of Rock) or was this always a problem?
* If the problem started happening recently, **can you reproduce the problem in an older version of Rock?** What's the most recent version in which the problem doesn't happen?
* **Can you reliably reproduce the issue?** If not, provide details about how often the problem happens and under which conditions it normally happens.
* Include [details about your configuration and environment](#environment-and-diagnostics-information) including **Rock Version**, **Client Culture Setting** and which (if any) [plugins](#rock-and-plugins) you have installed?


### Suggesting Enhancements

The core team is not short on ideas -- we're short on people who can execute ideas. But, if you have an idea
for enhancing Rock that is absolutely amazing we would like to know about it, and if you are a developer, 
we would love to guide you toward successfully executing that idea.

This section guides you through submitting an enhancement suggestion for Rock, including completely new features and  improvements to existing functionality. Following these guidelines helps maintainers and the community understand your suggestion :pencil: and find related suggestions :mag_right:.

Before creating enhancement suggestions, please check [this list](#before-submitting-an-enhancement-suggestion) as you might find out that you don't need to create one. When you are creating an enhancement suggestion, please [include as many details as possible](#how-do-i-submit-a-good-enhancement-suggestion). If you'd like, you can use [this template](#template-for-submitting-enhancement-suggestions) to structure the information.

#### Before Submitting An Enhancement Suggestion

* **Check if there's already a Rock Shop plugin which provides that enhancement.**
* **Check the [Community Projects List](https://www.rockrms.com/CommunityProjects) to see if developers are already working on that idea.**
* **Check the [plugin-discussion Slack channel](https://rockrms.slack.com/archives/plugin-discussion) and discuss your idea there.**

Based on the outcome of the above the core team may help shape your idea and ask you to implement it as a [Pull Request](#pull-request) provided you've already worked through [Your First Code Contribution](#your-first-code-contribution). 

#### How Do I Submit A (Good) Enhancement Suggestion?

If you are not a developer or cannot hire one to help you execute your idea, we'd still like to know about your enhancement suggestion.  We use a [black book](https://www.rockrms.com/Rock/Ideas) to capture your idea and ask that provide the following details:

* **Use a clear and descriptive title** to identify the suggestion.
* **Provide a step-by-step description of the suggested enhancement** in as many details as possible.
* **Provide specific examples to demonstrate the idea**. Include copy/pasteable snippets which you use in those examples, as [Markdown code blocks](https://help.github.com/articles/markdown-basics/#multiple-lines).
* **Describe the current behavior** and **explain which behavior you expected to see instead** and why.
* **Include screenshots and animated GIFs** which help you demonstrate the steps or point out the part of Rock which the suggestion is related to. You can use [this tool](http://www.cockos.com/licecap/) to record GIFs on macOS and Windows.
* **Explain why this enhancement would be useful** to most Rock users and isn't something that can or should be implemented as a [plugin](#rock-and-plugins).
* **List some other sites or applications where this enhancement exists.**
* **Specify which version of Rock you're using.**

#### Template For Submitting Enhancement Suggestions

    [Short description of suggestion]

    **Steps which explain the enhancement**
    
    1. [First Step]
    2. [Second Step]
    3. [Other Steps...]

    **Current and suggested behavior**
    
    [Describe current and suggested behavior here]

    **Why would the enhancement be useful to most users**
    
    [Explain why the enhancement would be useful to most users]

    [List some other text editors or applications where this enhancement exists]
    
    **Screenshots and GIFs**

    ![Screenshots and GIFs which demonstrate the steps or part of Rock the enhancement suggestion is related to](url)

    **Rock Version:** [Enter Rock version here]

### Your First Code Contribution

Unsure where to begin contributing to Rock? You can start by looking through these `Claim It` issues:

* [Claim It][claim-it] - issues which should only require a small amount of code, and a test or two.

If you want to read about using Rock or developing plugins for Rock, the [Rock Documentation](https://www.rockrms.com/Learn/Documentation) and  [Developer Guides](https://www.rockrms.com/Developer) are free and available online.

### Pull Requests

* When making changes keep the changes simple (i.e. don't refactor boldly) otherwise the git diff will obscure your change and make it difficult to quickly see the actual change.
* Include screenshots and animated GIFs in your pull request whenever possible.
* Follow the [ASPX](#c-and-aspx-styleguide), [C#](#c-and-aspx-styleguide), [CSS](#css-styleguide), [JavaScript](#javascript-styleguide), and [SQL](#sql-styleguide) styleguides.
* Remember these [Committing Your Code standards](https://github.com/SparkDevNetwork/Rock/wiki/Committing-Your-Code)
* Use a tool like [GhostDoc](http://submain.com/download/ghostdoc/) to *help* document your methods.
* Try a tool like [CodeMaid](http://www.codemaid.net/) (free, in the Visual Studio store). It will auto-align your code, add brackets to single-line if statements, remove unnecessary whitespace and more.

## Styleguides

### Git Commit Messages

[Adhere to these standards.](https://github.com/SparkDevNetwork/Rock/wiki/Committing-Your-Code)

* Prefix each commit with a plus (+) or minus (-) sign.
* Use the past tense ("Added feature" not "Add feature")
* Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
* Limit the first line to 72 characters or less
* Reference issues and pull requests liberally via the `(Fixes #0000)` notation as your commit suffix.

### C# and ASPX Styleguide

[Adhere to the Rock Coding Standards.](https://github.com/SparkDevNetwork/Rock/wiki/Coding-standards)

Use the Rock [vssettings file](https://github.com/sparkdevnetwork/rock/blob/master/Dev%20Tools/Env/rock_vs2015.vssettings)

- Use braces, even for single line cases (for, if/else, etc.).
- 4 spaces (no tabs)
- Insert space within parenthesis `( a > b )`
- Insert space after colon for base of interface in type declaration, after commas, after semicolons in "for" statement,
and before colon for base or interface in type declaration
- Use the Organize Usings | Remove and Sort tools when editing .cs files. Sort your usings putting 'System' directives first.

### CSS and LESS Styleguide

[Adhere to the Code Guide.](http://codeguide.co/#css)

- When feasible, default color palettes should comply with [WCAG color contrast guidelines](http://www.w3.org/TR/WCAG20/#visual-audio-contrast).
- Except in rare cases, don't remove default `:focus` styles (via e.g. `outline: none;`) without providing alternative styles. See [this A11Y Project post](http://a11yproject.com/posts/never-remove-css-outlines) for more details.

### JavaScript Styleguide

[Adhere to the Code Guide.](https://github.com/SparkDevNetwork/Rock/wiki/JavaScript-Coding-Standards)

- Use IDs, not classes as selectors `$('#hfItemId_' + this.options.controlId);`
- `CamelCasing` for all variable declarations
- `PascalCasing` for class declarations
- 2 spaces (no tabs)
- strict mode

### SQL Styleguide

[Adhere to the Code Guide.](https://github.com/SparkDevNetwork/Rock/wiki/Coding-standards#sql-coding-standards)

- Capitalize reserved words
- Main keywords on new line
- Use brackets around table and column names
- Use proper capitalization for table and column names

## Additional Notes

### Environment and Diagnostics Information
Your environment diagnostics information helps other developers understand and reproduce problems with your Rock installation, and should be included with every Github issue.

**To find your environment and diagnostics information:**

1. Hover your cursor at the bottom of a window in Rock, the admin bar will show
2. Press the (i) icon to display the Rock Information window.
3. Note down your Rock Version and Client Culture Setting.
4. Switch to the Diagnostics tab
5. Scroll to the bottom of the diagnostics window and download the diagnostics file
6. Attach your diagnostics file to this issue request.


### Issue and Pull Request Labels

This section lists the labels we use to help us track and manage issues and pull requests. Most labels are used across all `SparkDevNetwork` repositories, but some are specific to `SparkDevNetwork/Rock`.

[GitHub search](https://help.github.com/articles/searching-issues/) makes it easy to use labels for finding groups of issues or pull requests you're interested in. For example, you might be interested in [open issues across `SparkDevNetwork/Rock` and all Spark Development Network-owned packages which are labeled as bugs, but still need to be reliably reproduced](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Abug+label%3Aneeds-reproduction) or perhaps [open pull requests in `SparkDevNetwork/Rock` which haven't been reviewed yet](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Apr+repo%3ASparkDevNetwork%2fRock+comments%3A0). To help you find issues and pull requests, each label is listed with search links for finding open items with that label in `SparkDevNetwork/Rock` only and also across all Rock repositories. We  encourage you to read about [other search filters](https://help.github.com/articles/searching-issues/) which will help you write more focused queries.

The labels are loosely grouped by their purpose, but it's not required that every issue have a label from every group or that an issue can't have more than one label from the same group.

Please open an issue on `SparkDevNetwork/Rock` if you have suggestions for new labels, and if you notice some labels are missing on some repositories, then please open an issue on that repository.

#### Type of Issue and Issue State

| Label name | `SparkDevNetwork/Rock` :mag_right: | `SparkDevNetwork`‑org :mag_right: | Description |
| --- | --- | --- | --- |
| `enhancement` | [search][search-rock-repo-label-enhancement] | [search][search-SparkDevNetwork-org-label-enhancement] | Feature requests. |
| `bug` | [search][search-rock-repo-label-bug] | [search][search-SparkDevNetwork-org-label-bug] | Confirmed bugs or reports that are very likely to be bugs. |
| `feedback` | [search][search-rock-repo-label-feedback] | [search][search-SparkDevNetwork-org-label-feedback] | General feedback more than bug reports or feature requests. |
| `claim it` | [search][search-rock-repo-label-claim-it] | [search][search-SparkDevNetwork-org-label-claim-it] | Less complex issues which would be good first issues to work on for users who want to contribute to Rock. |
| `confirmed` | [search][search-rock-repo-label-comfirmed] | [search][search-SparkDevNetwork-org-label-comfirmed] | Issues that have been confirmed by another party. |
| `more-information-needed` | [search][search-rock-repo-label-more-information-needed] | [search][search-SparkDevNetwork-org-label-more-information-needed] | More information needs to be collected about these problems or feature requests (e.g. steps to reproduce). |
| `needs-reproduction` | [search][search-rock-repo-label-needs-reproduction] | [search][search-SparkDevNetwork-org-label-needs-reproduction] | Likely bugs, but haven't been reliably reproduced. |
| `duplicate` | [search][search-rock-repo-label-duplicate] | [search][search-SparkDevNetwork-org-label-duplicate] | Issues which are duplicates of other issues, i.e. they have been reported before. |
| `wontfix` | [search][search-rock-repo-label-wontfix] | [search][search-SparkDevNetwork-org-label-wontfix] | The Rock core team has decided not to fix these issues for now, either because they're working as intended or for some other reason. |
| `plugin-idea` | [search][search-rock-repo-label-plugin-idea] | [search][search-SparkDevNetwork-org-label-plugin-idea] | Feature request which might be good candidates for new plugins, instead of extending Rock. |

#### Topic Categories

| Label name | `SparkDevNetwork/Rock` :mag_right: | `SparkDevNetwork`‑org :mag_right: | Description |
| --- | --- | --- | --- |
| `documentation` | [search][search-rock-repo-label-documentation] | [search][search-SparkDevNetwork-org-label-documentation] | Related to any type of documentation. |
| `performance` | [search][search-rock-repo-label-performance] | [search][search-SparkDevNetwork-org-label-performance] | Related to performance. |
| `security` | [search][search-rock-repo-label-security] | [search][search-SparkDevNetwork-org-label-security] | Related to security. |
| `lava` | [search][search-rock-repo-label-lava] | [search][search-SparkDevNetwork-org-label-lava] | Related to Lava. |
| `ui` | [search][search-rock-repo-label-ui] | [search][search-SparkDevNetwork-org-label-ui] | Related to visual design. |
| `api` | [search][search-rock-repo-label-api] | [search][search-SparkDevNetwork-org-label-api] | Related to Rock’s public APIs. |
| `uncaught-exception` | [search][search-rock-repo-label-uncaught-exception] | [search][search-SparkDevNetwork-org-label-uncaught-exception] | Issues about uncaught exceptions. |
| `crash` | [search][search-rock-repo-label-crash] | [search][search-SparkDevNetwork-org-label-crash] | Reports of Rock completely crashing. |
| `git` | [search][search-rock-repo-label-git] | [search][search-SparkDevNetwork-org-label-git] | Related to Git functionality (e.g. problems with gitignore files or with showing the correct file status). |

#### `SparkDevNetwork/Rock` Topic Categories

| Label name | `SparkDevNetwork/Rock` :mag_right: | `SparkDevNetwork`‑org :mag_right: | Description |
| --- | --- | --- | --- |
| `installer` | [search][search-rock-repo-label-installer] | [search][search-SparkDevNetwork-org-label-installer] | Related to the Rock installer. |
| `updater` | [search][search-rock-repo-label-updater] | [search][search-SparkDevNetwork-org-label-updater] | Related to the Rock updater. |

#### Pull Request Labels

| Label name | `SparkDevNetwork/Rock` :mag_right: | `SparkDevNetwork`‑org :mag_right: | Description
| --- | --- | --- | --- |
| `work-in-progress` | [search][search-rock-repo-label-work-in-progress] | [search][search-SparkDevNetwork-org-label-work-in-progress] | Pull requests which are still being worked on, more changes will follow. |
| `needs-review` | [search][search-rock-repo-label-needs-review] | [search][search-SparkDevNetwork-org-label-needs-review] | Pull requests which need code review, and approval from maintainers or Rock core team. |
| `under-review` | [search][search-rock-repo-label-under-review] | [search][search-SparkDevNetwork-org-label-under-review] | Pull requests being reviewed by maintainers or Rock core team. |
| `requires-changes` | [search][search-rock-repo-label-requires-changes] | [search][search-SparkDevNetwork-org-label-requires-changes] | Pull requests which need to be updated based on review comments and then reviewed again. |
| `needs-testing` | [search][search-rock-repo-label-needs-testing] | [search][search-SparkDevNetwork-org-label-needs-testing] | Pull requests which need manual testing. |


[search-rock-repo-label-enhancement]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aenhancement
[search-SparkDevNetwork-org-label-enhancement]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aenhancement
[search-rock-repo-label-bug]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Abug
[search-SparkDevNetwork-org-label-bug]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Abug
[search-rock-repo-label-question]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aquestion
[search-SparkDevNetwork-org-label-question]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aquestion
[search-rock-repo-label-feedback]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Afeedback
[search-SparkDevNetwork-org-label-feedback]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Afeedback
[search-rock-repo-label-help-wanted]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Ahelp-wanted
[search-SparkDevNetwork-org-label-help-wanted]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Ahelp-wanted
[search-rock-repo-label-beginner]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Abeginner
[search-SparkDevNetwork-org-label-beginner]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Abeginner
[search-rock-repo-label-more-information-needed]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Amore-information-needed
[search-SparkDevNetwork-org-label-more-information-needed]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Amore-information-needed
[search-rock-repo-label-needs-reproduction]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aneeds-reproduction
[search-SparkDevNetwork-org-label-needs-reproduction]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aneeds-reproduction
[search-rock-repo-label-triage-help-needed]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Atriage-help-needed
[search-SparkDevNetwork-org-label-triage-help-needed]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Atriage-help-needed
[search-rock-repo-label-documentation]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Adocumentation
[search-SparkDevNetwork-org-label-documentation]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Adocumentation
[search-rock-repo-label-performance]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aperformance
[search-SparkDevNetwork-org-label-performance]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aperformance
[search-rock-repo-label-security]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Asecurity
[search-SparkDevNetwork-org-label-security]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Asecurity
[search-rock-repo-label-lava]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Alava
[search-SparkDevNetwork-org-label-lava]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Alava
[search-rock-repo-label-ui]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aui
[search-SparkDevNetwork-org-label-ui]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aui
[search-rock-repo-label-api]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aapi
[search-SparkDevNetwork-org-label-api]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aapi
[search-rock-repo-label-crash]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Acrash
[search-SparkDevNetwork-org-label-crash]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Acrash
[search-rock-repo-label-uncaught-exception]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Auncaught-exception
[search-SparkDevNetwork-org-label-uncaught-exception]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Auncaught-exception
[search-rock-repo-label-git]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Agit
[search-SparkDevNetwork-org-label-git]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Agit
[search-rock-repo-label-blocked]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Ablocked
[search-SparkDevNetwork-org-label-blocked]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Ablocked
[search-rock-repo-label-duplicate]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aduplicate
[search-SparkDevNetwork-org-label-duplicate]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aduplicate
[search-rock-repo-label-wontfix]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Awontfix
[search-SparkDevNetwork-org-label-wontfix]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Awontfix
[search-rock-repo-label-invalid]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Ainvalid
[search-SparkDevNetwork-org-label-invalid]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Ainvalid
[search-rock-repo-label-plugin-idea]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aplugin-idea
[search-SparkDevNetwork-org-label-plugin-idea]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aplugin-idea
[search-rock-repo-label-wrong-repo]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Awrong-repo
[search-SparkDevNetwork-org-label-wrong-repo]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Awrong-repo
[search-rock-repo-label-editor-rendering]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aeditor-rendering
[search-SparkDevNetwork-org-label-editor-rendering]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aeditor-rendering
[search-rock-repo-label-build-error]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Abuild-error
[search-SparkDevNetwork-org-label-build-error]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Abuild-error
[search-rock-repo-label-error-from-pathwatcher]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aerror-from-pathwatcher
[search-SparkDevNetwork-org-label-error-from-pathwatcher]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aerror-from-pathwatcher
[search-rock-repo-label-error-from-save]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aerror-from-save
[search-SparkDevNetwork-org-label-error-from-save]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aerror-from-save
[search-rock-repo-label-error-from-open]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aerror-from-open
[search-SparkDevNetwork-org-label-error-from-open]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aerror-from-open
[search-rock-repo-label-installer]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Ainstaller
[search-SparkDevNetwork-org-label-installer]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Ainstaller
[search-rock-repo-label-updater]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Aupdater
[search-SparkDevNetwork-org-label-updater]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aupdater
[search-rock-repo-label-deprecation-help]: https://github.com/issues?q=is%3Aopen+is%3Aissue+repo%3ASparkDevNetwork%2fRock+label%3Adeprecation-help
[search-SparkDevNetwork-org-label-deprecation-help]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Adeprecation-help
[search-rock-repo-label-electron]: https://github.com/issues?q=is%3Aissue+repo%3ASparkDevNetwork%2fRock+is%3Aopen+label%3Aelectron
[search-SparkDevNetwork-org-label-electron]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3ASparkDevNetwork+label%3Aelectron
[search-rock-repo-label-work-in-progress]: https://github.com/pulls?q=is%3Aopen+is%3Apr+repo%3ASparkDevNetwork%2fRock+label%3Awork-in-progress
[search-SparkDevNetwork-org-label-work-in-progress]: https://github.com/pulls?q=is%3Aopen+is%3Apr+user%3ASparkDevNetwork+label%3Awork-in-progress
[search-rock-repo-label-needs-review]: https://github.com/pulls?q=is%3Aopen+is%3Apr+repo%3ASparkDevNetwork%2fRock+label%3Aneeds-review
[search-SparkDevNetwork-org-label-needs-review]: https://github.com/pulls?q=is%3Aopen+is%3Apr+user%3ASparkDevNetwork+label%3Aneeds-review
[search-rock-repo-label-under-review]: https://github.com/pulls?q=is%3Aopen+is%3Apr+repo%3ASparkDevNetwork%2fRock+label%3Aunder-review
[search-SparkDevNetwork-org-label-under-review]: https://github.com/pulls?q=is%3Aopen+is%3Apr+user%3ASparkDevNetwork+label%3Aunder-review
[search-rock-repo-label-requires-changes]: https://github.com/pulls?q=is%3Aopen+is%3Apr+repo%3ASparkDevNetwork%2fRock+label%3Arequires-changes
[search-SparkDevNetwork-org-label-requires-changes]: https://github.com/pulls?q=is%3Aopen+is%3Apr+user%3ASparkDevNetwork+label%3Arequires-changes
[search-rock-repo-label-needs-testing]: https://github.com/pulls?q=is%3Aopen+is%3Apr+repo%3ASparkDevNetwork%2fRock+label%3Aneeds-testing
[search-SparkDevNetwork-org-label-needs-testing]: https://github.com/pulls?q=is%3Aopen+is%3Apr+user%3ASparkDevNetwork+label%3Aneeds-testing
[beginner]:https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+label%3Abeginner+label%3Ahelp-wanted+user%3ASparkDevNetwork+sort%3Acomments-desc
[help-wanted]:https://github.com/issues?q=is%3Aopen+is%3Aissue+label%3Ahelp-wanted+user%3ASparkDevNetwork+sort%3Acomments-desc

> _This document was graciously created by community member extraordinaire, Garrett Johnson_