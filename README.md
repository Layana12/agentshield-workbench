# AgentShield Workbench

AgentShield Workbench is an interactive security and governance demo for AI agents. It shows how an organization can detect prompt injection, enforce policy, calculate risk, and create an audit trail before an autonomous agent performs business actions.

## Demo Flow

1. Choose a safe invoice or malicious invoice.
2. Run the agent review.
3. Watch the multi-agent workflow execute.
4. Review the security decision, risk score, final summary, and audit trail.

## Theme

Security in the Agentic Future

## Built With

HTML, CSS, JavaScript, GitHub, Vercel

## Submission Description

AgentShield Workbench is an interactive security and governance platform for AI agents. As AI agents become capable of reading documents, browsing the web, calling tools, and taking business actions, they also create new risks such as prompt injection, unauthorized approvals, sensitive data leakage, and lack of accountability.

This project solves that problem by placing a security control layer around agentic workflows. In our demo, an AI agent reviews vendor invoices and prepares payment approval summaries. Before the agent can complete the workflow, AgentShield scans the invoice for hidden malicious instructions, checks the request against business policy, calculates a risk score, and generates a transparent audit trail.

The system uses a multi-agent workflow with specialized roles. The Document Reader Agent extracts invoice details, the Security Agent detects prompt injection and suspicious instructions, the Policy Agent checks whether the request follows approval rules, and the Auditor Agent records every important step. If the invoice is safe, the system prepares a human approval summary. If the invoice contains malicious instructions, the workflow is blocked and the reason is clearly explained.

The objective of AgentShield Workbench is to help organizations adopt agentic AI safely. Instead of trusting autonomous agents blindly, teams get visibility, policy enforcement, risk scoring, and human-in-the-loop approval. The solution can be extended to enterprise workflows such as procurement, finance, email automation, customer support, and web-based task agents.
