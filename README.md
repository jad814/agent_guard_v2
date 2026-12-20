# agent_guard_v2

Agent Guard assesses an AI agent's configurations to determine what permissions are most likely to cause damage should an agent misbehave. Risky actions assessed include: running shell commands, deleting files, sending data to the internet, or sending email.

Why: Increasingly, agents act with permissions often inherited from human accounts. Rarely, are agent permissions analyzed on their own. Prompt injections hidden in web pages and emails can turn useful agents into threats. Security teams cannot defend or account for permissions that haven't been inventoried.

Output: Agent Guard's findings produce severity, risk category, and a recommended action (remove the tool, narrow to an allowlist, or require human approval).

Roadmap: Integrate Agent Guard within the CI to catch permissions as agents ship. Add an additional runtime guard that enforces the same rules on live tool calls.
