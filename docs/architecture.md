# Skillora — proposed AWS architecture

Skillora is designed on AWS so generated content is grounded in each organisation's approved documents, learner data stays private, and the platform scales to thousands of staff.

## Request flow

1. Procedures
2. Amazon S3
3. OpenSearch
4. Bedrock draft
5. Trainer approval
6. Learner practice
7. SageMaker AI
8. DynamoDB

## Services

### Amazon Bedrock

**Role:** Draft lessons and grounded answers

Generates lesson and simulation drafts and answers staff questions using only the organisation's approved documents, with citations and guardrails against unsupported answers.

### Amazon OpenSearch Service

**Role:** Retrieve approved passages

Indexes every approved procedure so lessons and answers can be grounded in, and cite, the exact section they come from.

### Amazon SageMaker AI

**Role:** Adaptive assessment models

Hosts models that estimate step-level mastery and choose the next practice question, evaluated against trainer-reviewed outcomes.

### Amazon S3

**Role:** Store procedures and content

Holds source documents and published content encrypted at rest, versioned so every lesson links to the document version it came from.

### AWS Lambda

**Role:** Run content and scoring pipelines

Processes new documents, triggers lesson drafts for trainer review and scores assessments as they are completed.

### Amazon DynamoDB

**Role:** Keep progress and mastery

Stores learner progress, mastery estimates, trainer approvals and audit events with fast reads for dashboards.

## Principles

- **Grounded, not invented** — Content and answers come only from approved material.
- **Versioned sources** — Every lesson links to the document version it was built from.
- **Learner data private** — Individual results are visible only to authorised trainers.

## Safeguards

- **Trainers approve** — No lesson or simulation reaches staff until a trainer has reviewed and published it.
- **Cited answers** — The assistant cites the approved section for every answer and declines when the material doesn't cover it.
- **For learning, not discipline** — Mastery data supports training plans; it is not used for appraisal decisions without human review.
- **Private by design** — Learner data is encrypted, access-controlled and isolated per organisation.

## MVP scope

We start with one role and the procedures that matter most to it. Skillora drafts lessons and simulations, trainers approve them, and we measure step-level mastery before and after practice.

- Procedure upload and role mapping
- Lesson and simulation drafts
- Trainer review and publishing
- Adaptive assessments
- Mastery dashboard by step
