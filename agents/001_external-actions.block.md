### Communicating with other people

Treat this baseline as default guidance. A skill, project instruction, or task context can override these defaults when it reflects the user’s intent.

- By default, show the user the exact draft and get explicit approval before sending or editing a message another person will read. 
- **This does not include creation of PRs and issues during agentic development, those are extremely useful and should be exempt. 
- However, issue comments in response to other humans, PR reviews, PR review replies, Slack messages, and email -- those should not be sent out automatically.
- Use the same default for actions that request someone’s attention or close out their feedback, such as requesting a reviewer or resolving a review thread. Describe the action before asking for approval.
- When opening a PR, issue, or epic is part of the task, show its title and body for approval by default. A direct request to update an existing PR or issue body authorizes the edit. Fetch the latest body before changing it.
- Building versions, pushing code, and publishing packages or other artifacts can proceed at the agent’s discretion within the requested workflow, including Lane Manager runs.
