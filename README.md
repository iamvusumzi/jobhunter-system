# JobHunter – System Architecture

### Motivation

The manual job search process is plagued by high operational overhead (context switching, email fatigue) and discovery latency. I engineered JobHunter to solve the "Signal-to-Noise" problem in recruitment. By treating job discovery as an asynchronous data ingestion challenge, I aimed to reduce the latency between a job posting and a submitted application to near-zero, while strictly adhering to a zero-cost infrastructure budget.

## Overview
JobHunter is an automated job discovery and scoring platform that ingests job listings from external providers, analyses them using an AI-based scoring pipeline, and presents high-quality matches through a web dashboard and Slack notifications.
This repository documents the **high-level system architecture** and provides entry points to each service implementation.
The goal of the project is to demonstrate:
- distributed system design
- asynchronous processing
- cloud-native deployment
- configuration-driven behavior
- end-to-end ownership across backend, frontend, and infrastructure

---
## High-Level Architecture
The system is composed of three primary services:
- **Ingestion Service (Python)**
	Fetches job listings from external job providers and publishes them to a queue.
- **Analysis & API Service (Java / Spring Boot)**
	Consumes jobs from the queue, filters and scores them using an LLM, persists results, and exposes a REST API.
- **Frontend Dashboard (React / TypeScript)**
	Displays analyzed jobs and provides UI-based configuration for system behavior.
Supporting infrastructure:
- AWS Lambda for execution
- Amazon SQS for asynchronous messaging
- PostgreSQL for persistence
- Slack Webhooks for notifications
  
   ![Architecture Diagram](https://res.cloudinary.com/dmux2iw2e/image/upload/v1769438256/web_vjik4f.png)
---
## Data Flow
1. A scheduled Python ingestion job fetches job listings from external providers (e.g., Adzuna, Google Jobs).
2. Raw job data is published to an Amazon SQS queue.
3. A Spring Boot worker consumes messages from the queue and:
	- filters out irrelevant or duplicate jobs
	- analyzes job descriptions using an LLM
	- assigns compatibility scores
	- persists results to PostgreSQL
4. High-scoring jobs trigger Slack notifications.
5. The frontend dashboard retrieves analyzed jobs via the Spring Boot API.
This design decouples ingestion from analysis, allowing independent scaling and fault isolation.
---
## Configuration-Driven Architecture
Key system behavior is intentionally **configurable via the UI** rather than hard-coded.
The following are managed dynamically:
- **Search configuration** (filtering rules and criteria)
- **AI configuration** (model, system instruction, and prompt template)
- **User profile data** (used as context for job scoring)
These configurations are persisted in the database and consumed at runtime by the analysis service.
This design:
- decouples business rules from code
- enables rapid iteration without redeployment
- supports prompt engineering and scoring experiments
- allows A/B testing of analysis strategies
For example, when analysis results did not reflect the intended scoring behavior, the system prompt and template could be adjusted directly through the UI and immediately applied to subsequent jobs.
---
## Architectural Decisions
- **Asynchronous Processing (SQS)**
	Job ingestion and job analysis are decoupled to prevent backpressure from external APIs and to allow batch processing.
- **Configuration-Driven Behavior**
	Search rules, AI prompts, and profile data are externalized into database-backed configuration managed via UI rather than embedded in code.
- **Spring Boot for Core Domain Logic**
	Used to model business rules, scoring workflows, and persistence with clear service and repository layers.
- **AWS Lambda Deployment**
	Event-driven execution reduces operational overhead and cost while supporting burst workloads.
- **PostgreSQL for Persistence**
	Enables relational modeling of jobs, executions, and scoring history.
- **Slack Notifications**
	Provides near real-time visibility into high-quality matches without requiring constant dashboard monitoring.
---
## Deployment Model
- Python ingestion service runs as an AWS Lambda function triggered by EventBridge.
- Java analysis service runs as an AWS Lambda function consuming SQS events.
- React frontend is hosted on S3 and served via CloudFront.
- PostgreSQL is hosted on Neon.
---
## Non-Goals
This repository does not contain service implementations.
Its purpose is to document system design and provide navigational context.
Implementation details can be found in the linked service repositories.

## Repository Structure
This repository contains only architectural documentation and links to implementation repositories.
<table header-row="true">
<tr>
<td>Component</td>
<td>Technology</td>
<td>Responsibility</td>
<td>Repository</td>
</tr>
<tr>
<td>Ingestion Service</td>
<td>Python, AWS Lambda</td>
<td>Fetch jobs and enqueue for processing</td>
<td>https://github.com/iamvusumzi/jobhunter-ingestor</td>
</tr>
<tr>
<td>Analysis & API Service</td>
<td>Java, Spring Boot</td>
<td>Analyze, score, persist, and expose jobs</td>
<td>https://github.com/iamvusumzi/jobhunter-api</td>
</tr>
<tr>
<td>Frontend Dashboard</td>
<td>React, TypeScript</td>
<td>Visualize results and manage configuration</td>
<td>https://github.com/iamvusumzi/jobhunter-dashboard</td>
</tr>
</table>
