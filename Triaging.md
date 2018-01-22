The goal of triaging is to manage the issues queue to have relevant information about issues affecting Mono and verify that the provided information is correct and reproducible. The following rules apply for triaging of all issues.

# Rules

1. Each issue has exactly one `area-*` label.
1. An issue has no **Assignee** unless someone is actively working on the issue.
1. Set **Milestone** to *Future*, unless you can commit you can resolve the issue in the specific milestone.
1. Each issue has no or exactly one [[issue type|Labels-Guide#issue-type]] label (`enhancement`, `documentation`, ` flaky bug`, `regression`, `question`).
1. Use `good first issue` label with a quick note about next steps or complexity of the issue if you think it's a good task for someone new to Mono.
1. Don't be afraid to say no, or close issues - just explain why and be polite.
1. Don't be afraid to be wrong - just be flexible when new information appears.
1. Explicitly [@mention](https://help.github.com/articles/basic-writing-and-formatting-syntax/#mentioning-people-and-teams) relevant users when you think the issue needs their attention.
1. Keep all Mono and Mono submodules related issues in this repo.

Feel free to use other [[labels|Labels-Guide]] if it helps your triage efforts (e.g. `target-arm64` or `os-linux`). However, the labels are designed to help classify the issue not to pollute it with redundant information.

# Motivation

Each rule above has a certain motivation behind it:

1. Issues with multiple areas have a loose responsibility (everyone blames the other side) and issues are double counted in reports.
1. Observation is that contributors are less likely to grab assigned issues, no matter what the repo rules say. We don't use **Assignee** as an area owner!
1. Helps communicate desire/timeline to the community. Can spark further prioritisation discussion.
1. Don't be afraid to be wrong when deciding. The most useful values for tracking are `enhancement`, `question`, and `documentation`.
1. The team believes these issues require minimal context and are well-suited for new contributors. These issues are also aggregated by [Up-For-Grabs.net](http://up-for-grabs.net/).
1. The issue can be reopened anytime and at the same time keeping only relevant issues open helps prioritization.
1. One can look at the issue as a conversation. Being wrong can still help to move the conversation forward.
1. It's good practice to use the /cc syntax (an abbreviation for carbon copy) to include people in issues because many subscribe using Not Watching option.
1. Keeping all issues in one place makes them easier to manage.