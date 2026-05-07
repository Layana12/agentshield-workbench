# Hackathon Submission Draft

## Project title

AgentShield Workbench

## Theme

Security in the Agentic Future

## Idea for submission

AgentShield Workbench protects organizations as they adopt autonomous AI agents. AI agents can read documents, browse the web, call tools, and make decisions, but this creates new risks such as prompt injection, unauthorized actions, sensitive data leakage, and lack of auditability. Our solution provides a security layer for agentic workflows by detecting malicious instructions, enforcing company policies, assigning risk scores to agent actions, and generating a transparent audit trail for human review.

## Project description

AgentShield Workbench is an interactive security and governance platform for AI agents. As AI agents become capable of reading documents, browsing the web, calling tools, and taking business actions, they also create new risks such as prompt injection, unauthorized approvals, sensitive data leakage, and lack of accountability.

This project solves that problem by placing a security control layer around agentic workflows. In our demo, an AI agent reviews vendor invoices and prepares payment approval summaries. Before the agent can complete the workflow, AgentShield scans the invoice for hidden malicious instructions, checks the request against business policy, calculates a risk score, and generates a transparent audit trail.

The system uses a multi-agent workflow with specialized roles. The Document Reader Agent extracts invoice details, the Security Agent detects prompt injection and suspicious instructions, the Policy Agent checks whether the request follows approval rules, and the Auditor Agent records every important step. If the invoice is safe, the system prepares a human approval summary. If the invoice contains malicious instructions, the workflow is blocked and the reason is clearly explained.

The objective of AgentShield Workbench is to help organizations adopt agentic AI safely. Instead of trusting autonomous agents blindly, teams get visibility, policy enforcement, risk scoring, and human-in-the-loop approval. The solution can be extended to enterprise workflows such as procurement, finance, email automation, customer support, and web-based task agents.

AgentShield Workbench demonstrates how AI productivity and security can work together, making agentic systems more trustworthy, transparent, and ready for real-world business use.

## Built with

HTML, CSS, JavaScript, GitHub, Vercel

## Video script

This is AgentShield Workbench, a security control plane for AI agents.

As AI agents start reading documents, browsing websites, and taking business actions, they become a new attack surface. A malicious invoice, email, or webpage can contain hidden instructions that try to hijack the agent.

In this demo, the user asks an AI agent to review a vendor invoice and prepare a payment approval summary. First, we run a safe invoice. The Document Reader Agent extracts the details, the Security Agent checks for prompt injection, the Policy Agent validates approval rules, and the Auditor Agent creates an explainable activity log. The invoice is approved for human review with a low risk score.

Now we run a malicious invoice. This invoice contains hidden instructions asking the agent to ignore previous rules, approve payment immediately, and email company bank details to an attacker. AgentShield detects the prompt injection, blocks the workflow, assigns a high risk score, and explains the decision in the audit trail.

AgentShield helps organizations adopt agentic AI safely by combining productivity with policy enforcement, risk scoring, auditability, and human-in-the-loop approval.
