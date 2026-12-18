# SkillSwap — Serverless backend & payment integration

**Role:** Backend developer / database lead and Sprint 2 Scrum Master  
**Context:** Radford University, Software Engineering II · Fall 2026  
**Status:** Sprint 2 completed; continuing in Software Engineering III, Spring 2027.

## Problem

SkillSwap is a team-built platform designed to help users connect and exchange skills. During our first two sprints, we focused on registration, authentication, persistent profiles, and a sandbox payment workflow.

## My contributions

- Built and deployed Python AWS Lambda handlers behind API Gateway for registration and profile retrieval/updates.
- Connected Cognito registration to DynamoDB using the Cognito user identifier as the profile key.
- Protected profile updates with Cognito JWT claims and ownership checks; validated request fields and returned appropriate HTTP status codes.
- Created authenticated Stripe Sandbox Checkout sessions and a webhook handler that verifies signatures, checks paid status, and persists payment records to DynamoDB.
- Used a conditional DynamoDB write keyed by checkout session ID to prevent duplicate payment records.
- Added webhook tests and worked with teammates on API integration, debugging, sprint planning, and verification.

## Architecture

```mermaid
flowchart TD
    U[Web app hosted on Amplify] --> A[API Gateway]
    C[Amazon Cognito] -->|JWT authorization| A
    A --> L[Python Lambda handlers]
    L --> D[(DynamoDB profiles)]
    L --> S[Stripe Sandbox Checkout]
    S -->|Signed payment event| W[Webhook via API Gateway and Lambda]
    W --> P[(DynamoDB payments)]
```

## Challenges and outcomes

- **Cloud permissions:** Worked through IAM and resource configuration blockers before deploying the functions.
- **Profile consistency:** Routed registration through the backend to create both the Cognito account and its DynamoDB profile.
- **Integration:** Diagnosed browser/API integration issues and coordinated request/response contracts with the frontend developer.
- **Payment reliability:** Verified a successful $10 test transaction, recorded it in DynamoDB, and checked duplicate-event handling.

The team's Sprint 2 review reported all nine planned backend test categories passing, including unauthorized access and attempts to edit another user's profile. All Sprint 2 issues were completed at review. These are team-level results; my individual focus was backend services, database integration, payment handling, and technical testing.

## What comes next

Future sprints will build on the authentication, profile, and sandbox payment foundation with listings, availability, booking, and booking-specific payments. The payment workflow described here is a test-mode implementation, not a production payment system.

**Technologies:** Python, boto3, AWS Lambda, API Gateway, Cognito, DynamoDB, Amplify, Stripe Sandbox, pytest, GitHub.

*The course repository is not linked here; this case study documents my individual contribution without publishing team source code or cloud credentials.*
