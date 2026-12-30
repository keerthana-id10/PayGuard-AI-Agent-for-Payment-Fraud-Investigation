# PayGuard-AI-Agent-for-Payment-Fraud-Investigation
# PayGuard — AI Agent for Payment Fraud Investigation

## Project Overview
This repository contains the core backend application, web portals, and AI investigation workflow for a cloud-based payment system using simulated (dummy) funds. Built as a solo developer project, the application processes transfers where rule-based checks flag suspicious activity, a read-only AI agent investigates the alert, and a human analyst makes the final decision. It serves as the central integration point for AWS cloud deployment, event-driven messaging, and fraud analytics.

## System Architecture & Scope

| Category | Components |
| :--- | :--- |
| Portals | Customer Portal, Analyst Portal, Admin Portal |
| Payments & Core Banking | Accounts, Money Transfer, Double-Entry Ledger, Idempotency, Transaction History, Notifications |
| Fraud & AI Investigation | Fraud Rules, Alert Queue, AI Investigation Agent (Read-only tools), Case Review, Human Approval |
| Security & Auditing | Login, Role Management, JWT Security, Reports, Audit Logs, Fraud Dashboard |

## Technology Stack

| Domain | Technologies |
| :--- | :--- |
| Core Framework | Java 21, Spring Boot, Spring Security |
| Data Persistence & Messaging | Spring Data JPA, Hibernate, MySQL (SQL), Kafka |
| Performance & Caching | Redis Cache |
| AI & Web | Spring AI + LLM, JavaScript, React.js |
| API Ecosystem | REST API, Swagger |
| Development & Testing | Maven, Git, JUnit, Testcontainers |
| Cloud & DevOps | AWS EC2 (VPC, Security Groups, HTTPS), Docker, Docker Compose, GitHub Actions, Trivy, CloudWatch, Parameter Store |

## Key Deliverables
- **(Application):** REST APIs, Web Portals, Database Schemas (Double-Entry Ledger), API Documentation (Swagger), Unit & Integration Tests
- **(Cloud & DevOps):** Docker Compose Setup, Automated CI/CD Pipeline, Cloud Deployment
- **(Analytics):** Java Dashboard, KPIs, Accuracy Report, Monitoring & Logs, Fraud Insights

## Workflow Guidelines
- **Version Control:** Branch-based development utilizing Git and GitHub.
- **Quality Assurance:** Mandatory JUnit and Testcontainers testing for functional modules, plus Trivy container scanning in CI/CD.
- **Documentation:** Continuous Swagger updates reflecting REST API modifications.
- **AI & Safety:** Read-only AI tools (`getTransactionHistory`, `getAccountRiskProfile`, `getPayeeDetails`, `getDeviceAndLocation`), human-in-the-loop final decisions, escalation on failure, and step-by-step audit logging.
