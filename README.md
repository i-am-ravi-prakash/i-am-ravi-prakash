# Ravi Prakash

**Tech Lead at Ascendion · Java backend engineering and agentic AI**

I have 7+ years of software engineering experience. At Ascendion, I work with Java, Spring Boot, Kafka and MongoDB, as well as AI agents and workflow automation.

My personal projects explore two questions. How can a service verify that a failed operation actually recovered? When should an AI agent pause for human input?

## [AI Incident Copilot](https://github.com/i-am-ravi-prakash/ai-incident-copilot)

**When is it safe to close a payment incident?** In this simulator, a successful recovery command is only one step. A separate worker executes an approved action, and the incident stays open until fresh payment metrics show that the system has recovered.

- [Walk through an incident](https://github.com/i-am-ravi-prakash/ai-incident-copilot#example-investigation) from the first alert to the recovery check.
- [Explore failure handling](https://github.com/i-am-ravi-prakash/ai-incident-copilot/blob/master/docs/SYSTEM_DESIGN.md) across the copilot and simulator.
- [Review the retrieval experiment](https://github.com/i-am-ravi-prakash/ai-incident-copilot#evaluation-results). Revised hybrid search found the labeled source in the top six results for 21 of 40 development questions, up from 18. Performance on unseen questions remains open.

## [CodePilot AI Orchestrator](https://github.com/i-am-ravi-prakash/codepilot-ai-orchestrator)

This prototype turns a change request into a structured task and prepares edits on a Git feature branch. If a request names a file that exists in multiple directories, the service asks for a more specific path before editing.

[Explore the task and Git workflow](https://github.com/i-am-ravi-prakash/codepilot-ai-orchestrator#readme)
