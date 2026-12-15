# Enterprise AI automation

I work with teams to identify repetitive steps in internal workflows and decide which decisions need a reviewer. I use AI coding tools to prototype the workflow and define acceptance tests before relying on a suggestion.

In the [document review demo](https://paulkim960.github.io/ai-document-review/), try a deliberately incorrect fee. The reviewer can flag the mismatch. The export stays locked until someone records a decision on each of the five changes.

## Can a summary change a task’s status?

Suppose a team tracks review requests in a shared queue. A model can extract the requested action, suggest a status and quote the supporting text. If the system mistakes a request for a decision, a draft can leave the queue before anyone has approved it.

```mermaid
flowchart LR
    A[Review comment] --> B[Suggested status and quote]
    B --> C{Reviewer confirms?}
    C -->|Yes| D[Record decision]
    C -->|No| E[Keep open]
```

The following acceptance tests use fictional comments. They illustrate how I would evaluate this workflow.

| Comment | Expected suggestion | Reviewer check |
| --- | --- | --- |
| “Please approve the draft by Friday.” | Awaiting approval | Who needs to respond? |
| “I approved the draft on Friday.” | Approval reported | Did the sender have authority, and which version did they approve? |
| “Looks good if the figures check out.” | Follow-up needed | Has anyone checked the figures? |

A model that automatically closes a task fails the test in all three cases. The reviewer owns the final decision. These examples describe a design exercise and carry no claim about deployment or time saved.

[Back to profile](https://github.com/paulkim960)
