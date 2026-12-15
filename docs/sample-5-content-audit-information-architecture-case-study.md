---
title: "Sample 5: Content Audit and Information Architecture Redesign"
sidebar_position: 5
description: A content audit, information architecture redesign, and documentation rewrite for a fictional data platform.
---
## About This Sample

A documentation case study demonstrating how a content audit and information architecture redesign can improve documentation organization, findability, and usability.

**Audience:** Developers, data engineers, and platform administrators.

**Skills demonstrated:** Content strategy, information architecture, content auditing, technical editing, and documentation usability.

**Tools:** Markdown/MDX and Docusaurus.

:::note
*Portfolio sample based on a fictional data platform. Findings and recommendations are illustrative; improvements have not been measured against a live documentation site.*
:::


## Project overview

As the Meridian Data Platform evolved, its documentation grew without a consistent structure. Instructions were duplicated, page titles reflected internal terminology, and related tasks were scattered across the documentation site.

This case study evaluates 12 documentation pages and proposes a task-oriented navigation structure, content consolidation, and a representative page rewrite.


## 1. Audit approach

I assessed the sample pages against five criteria:

| Criterion | Review question |
| --- | --- |
| Findability | Can users predict where a page lives from its title and navigation label? |
| Task completion | Does the page provide prerequisites, ordered steps, and a verifiable outcome? |
| Accuracy and consistency | Are terms, commands, and cross-references internally consistent? |
| Redundancy | Does content duplicate or conflict with another page? |
| Maintenance | Is ownership or review status clear enough to support updates? |

Each page received a recommended action: **keep**, **revise**, **merge**, **split**, **move**, **distribute**, or **retire**.

## 2. Content inventory

| ID | Existing page | Observed issue | Recommended action | Proposed destination |
| --- | --- | --- | --- | --- |
| 01 | Platform Overview | Describes features but offers no next step | Revise | Start here / Overview |
| 02 | First Steps | Vague title; prerequisites scattered elsewhere | Revise | Start here / Quickstart |
| 03 | Credentials | Mixes key creation with authorization concepts | Split and revise | Security / API keys; Security / Roles and permissions |
| 04 | Sources | Broad reference page with setup instructions embedded | Split and revise | Connect data / Supported sources; Connect data / Configure a source |
| 05 | Upload Data | Overlaps with Batch Import | Merge | Ingest data / Submit a dataset |
| 06 | Batch Import | Duplicates upload instructions with different terminology | Merge | Ingest data / Submit a dataset |
| 07 | Processing States | Explains status values without showing how to check them | Revise | Monitor jobs / Check job status |
| 08 | Job Errors | Troubleshooting separated from job status workflow | Move and revise | Monitor jobs / Resolve failed jobs |
| 09 | API Basics | Authentication and request conventions buried in prose | Revise | API reference / API conventions |
| 10 | Roles Matrix | Useful reference but difficult to discover | Move | Security / Roles and permissions |
| 11 | FAQ | Mixed questions repeat several task pages | Distribute; retire shell | Relevant task pages |
| 12 | Legacy Connector Setup | Uses a discontinued integration pattern in the scenario | Retire with redirect | Connect data / Configure a source |


## 3. Information architecture: before and after

### Before: feature and team-oriented navigation

```text
Documentation
├── Platform Overview
├── First Steps
├── API Basics
├── Credentials
├── Sources
├── Upload Data
├── Batch Import
├── Processing States
├── Job Errors
├── Roles Matrix
├── FAQ
└── Legacy Connector Setup
```

**Problems:** All pages compete at the same level; related tasks are separated; vague labels require users to guess; and deprecated content remains alongside current instructions.

### After: user task guide

```text
Documentation
├── Start here
│   ├── Overview
│   └── Quickstart
├── Connect data
│   ├── Supported sources
│   └── Configure a source
├── Ingest data
│   └── Submit a dataset
├── Monitor jobs
│   ├── Check job status
│   └── Resolve failed jobs
├── Security
│   ├── API keys
│   └── Roles and permissions
└── API reference
    └── API conventions
```

**Benefits:** The new top-level categories reflect tasks and questions users bring to the site. Action-oriented page titles clarify expected outcomes. Reference material remains available but does not interrupt the primary onboarding and ingestion paths.


## 4. Example rewrite: from feature description to task guide

### Before: “Processing States” (excerpt)

> Processing states show what is happening with jobs. Jobs can be pending, running, completed, or failed. The jobs interface contains information about the state of each job. Users should check the interface to see if their jobs are done. If a job fails, review the errors and try again.

**Issues identified:** The title describes a concept rather than a task; the text gives no location, prerequisite, procedure, or completion criterion; and “try again” may be unsafe for non-idempotent submissions.

### After: “Check job status” (proposed replacement)

#### Check job status

After submitting a dataset, check its ingestion job to confirm whether processing has finished.

**Before you begin**

- Obtain the `job_id` returned by the dataset submission request
- Configure an API key with the `jobs:read` permission

**Procedure**

1. Send a `GET` request to `/v1/jobs/{job_id}`.
2. Read the `status` field in the response.
3. If the status is `pending` or `processing`, wait before checking again.
4. If the status is `completed`, confirm that the processed record count matches your expectations.
5. If the status is `failed`, review the errors array in the response before deciding whether to resubmit data.

**Example request**

```bash
curl --request GET \
  --url "https://api.example.com/v1/jobs/job_7821" \
  --header "Authorization: Bearer $MERIDIAN_API_KEY"
```

**Example response (shortened)**

```json
{
  "job_id": "job_7821",
  "status": "completed",
  "processed_records": 2,
  "failed_records": 0
}
```

**Expected result:** The job reports `completed`, and the processed record count is consistent with the submitted dataset.

**If the job fails:** Open **Resolve failed jobs** to inspect error details. Do not automatically resubmit the same data unless the API guarantees safe retries or supports idempotency.

**Related guide:** For a full walkthrough of submitting a dataset and monitoring the job, see [Sample 6: Integrate with the Meridian Data Platform API](./sample-6-meridian-api-integration-guide.md).

### What changed, and why

| Before | After | Benefit to evaluate |
| --- | --- | --- |
| Concept-focused title | “Check job status” | Clearer task recognition |
| Descriptive paragraph | Prerequisites and numbered procedure | More actionable instructions |
| No technical example | Request and sample response | Easier implementation |
| “Try again” | Conditional failure guidance | Lower risk of duplicate ingestion |
| No success criterion | Explicit expected result | Easier verification |

## 5. Proposed implementation plan

1. **Validate:** Review the proposed structure and terminology with users and subject-matter experts.
2. **Restructure:** Implement the navigation hierarchy and assign content ownership.
3. **Revise and migrate:** Consolidate duplicate content, rewrite priority pages, update links, and redirect retired pages.
4. **Verify and evaluate:** Validate technical accuracy, accessibility, navigation, and usability.

## 6. Success criteria and measurement plan

Because this is a hypothetical redesign, the following are **proposed measures**, not achieved outcomes.

| Goal | Proposed measure | Evaluation method |
| --- | --- | --- |
| Improve findability | Time and success rate for locating key tasks | Moderated or unmoderated task tests before and after |
| Reduce duplication | Number of overlapping instructions | Follow-up content inventory |
| Improve task completion | Percentage of testers who finish a documented workflow | Scenario-based usability testing |
| Improve maintenance | Percentage of pages with an owner and review date | Documentation metadata audit |
| Reduce dead ends | Broken-link count and navigation exits | Link checker and analytics, where available |

## Limitations

This is a conceptual portfolio exercise, not a report of work performed for a real client. The inventory is intentionally small, the platform is fictional, and the recommended structure has not been validated with actual users. A real project would require stakeholder interviews, technical review, analytics, and usability testing before rollout.
