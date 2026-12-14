---
title: "Sample 6: Integrate with the Meridian Data Platform API"
sidebar_position: 6
description: Use the Meridian Data Platform REST API to submit datasets, monitor ingestion jobs, and verify that data is available for downstream analytics.
---
import workflowImage from '@site/static/img/data-ingestion-workflow.png';


## About This Sample

A task-based REST API integration guide that walks developers through authentication, dataset submission, ingestion monitoring, and verification.

**Audience:** Developers integrating with a data platform API.

**Skills demonstrated:** API documentation, developer documentation, information architecture, and technical visualization.

**Tools:** cURL, JSON, Markdown, and Docusaurus.

*This sample uses a fictional API. Requests and responses are illustrative and have not been validated against a live service.*


:::note
*This sample uses a fictional API. Requests and responses are illustrative and have not been validated against a live service.*
::: 


## Overview

The Meridian API enables applications and automated workflows to submit structured data for processing.

This guide explains how to submit a dataset and verify successful ingestion.


A typical integration follows four steps:

1. Authenticate using an API key.
2. Submit a dataset for ingestion.
3. Retrieve the ingestion job status.
4. Verify that processing completed successfully.

<img
  src={workflowImage}
  alt="Data ingestion workflow showing authentication, dataset submission, job monitoring, and verification"
  style={{ width: '100%', height: 'auto' }}
/>

### Prerequisites

- Access to a Meridian development environment
- An API key with `datasets:write`, `datasets:read`, and `jobs:read` permissions. Create one in your Meridian environment settings.
- A terminal with cURL installed (examples use a Unix-style shell)
- Basic familiarity with REST APIs and JSON

**Base URL**: `https://api.example.com/v1`

:::note
*Replace the base URL in each example with the endpoint for your environment..*
:::


## Step 1: Configure authentication

Meridian uses API keys to authenticate requests. Include your API key in the `Authorization` header using the Bearer authentication scheme.

:::tip
*For security, store your key in an environment variable rather than embedding it directly in scripts.*
:::


**macOS or Linux**

```bash
export MERIDIAN_API_KEY="your-api-key"
```


All subsequent requests use the environment variable.

**Authentication header**

```http
Authorization: Bearer <your-api-key>
```

Never commit API keys to source control or include them in application logs.

## Step 2: Submit a dataset

Send a `POST` request to `/datasets` to submit a dataset for asynchronous ingestion.

### Request

The following example submits two sales transaction records.

```bash
curl --include --request POST \
  --url https://api.example.com/v1/datasets \
  --header "Authorization: Bearer $MERIDIAN_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
    "name": "sales_transactions",
    "format": "json",
    "records": [
      {
        "transaction_id": "TXN-1001",
        "amount": 149.99,
        "currency": "USD"
      },
      {
        "transaction_id": "TXN-1002",
        "amount": 89.50,
        "currency": "USD"
      }
    ]
  }'
```

### Request parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | Yes | Unique dataset name within your environment. |
| `format` | string | Yes | Data format (`json` in this example). |
| `records` | array | Yes | One or more records to ingest. |

The fields within `records` depend on the dataset schema. This example uses `transaction_id`, `amount`, and `currency`.

### Example response

**HTTP 202 Accepted**

```json
{
  "dataset_id": "ds_10482",
  "job_id": "job_7821",
  "status": "pending",
  "submitted_records": 2,
  "created_at": "2026-11-01T14:30:00Z"
}
```

A `202 Accepted` response confirms that the request was accepted for processing, not that ingestion is complete.

Save the `job_id` and `dataset_id` for use in Steps 3 and 4.

## Step 3: Monitor ingestion status

Send a `GET` request to `/jobs/{job_id}` to check the ingestion status. Replace `job_7821` with the `job_id` returned in Step 2.

### Request

```bash
curl --include --request GET \
  --url https://api.example.com/v1/jobs/job_7821 \
  --header "Authorization: Bearer $MERIDIAN_API_KEY"
```

### Example response

**HTTP 200 OK**

```json
{
  "job_id": "job_7821",
  "dataset_id": "ds_10482",
  "status": "completed",
  "processed_records": 2,
  "failed_records": 0
}
```

### Job statuses

| Status | Description |
| --- | --- |
| `pending` | The job is queued for processing. |
| `processing` | Ingestion is in progress. |
| `completed` | Ingestion completed successfully. |
| `failed` | Ingestion failed. |

If the job fails, review the `errors` array in the response to identify the failure reasons.

For automated integrations, poll the status endpoint every five seconds until the job reaches `completed` or `failed`. Increase the interval for long-running jobs and enforce a timeout.

Once the job status is `completed`, proceed to Step 4.

## Step 4: Verify the dataset

Send a `GET` request to `/datasets/{dataset_id}` to verify that the dataset is available. Replace `ds_10482` with the `dataset_id` returned in Step 2.

### Request

```bash
curl --include --request GET \
  --url https://api.example.com/v1/datasets/ds_10482 \
  --header "Authorization: Bearer $MERIDIAN_API_KEY"
```

### Example response

**HTTP 200 OK**

```json
{
  "dataset_id": "ds_10482",
  "name": "sales_transactions",
  "status": "available",
  "record_count": 2
}
```

Verify that:

- `status` is `available`.
- `record_count` matches the number of submitted records.

The dataset is now available for use.
If the record count is unexpected, review the job status and any record-level errors before retrying the request.



## Troubleshooting

| HTTP status | Error | Possible cause | Resolution |
| --- | --- | --- | --- |
| 400 | Bad Request | Invalid JSON or missing fields | Correct the request body. |
| 401 | Unauthorized | Missing or invalid API key | Check the API key and authorization header. |
| 403 | Forbidden | Insufficient permissions | Verify the required API scopes. |
| 404 | Not Found | Invalid dataset or job ID | Verify the resource ID and environment. |
| 409 | Conflict | Dataset name already exists | Check the existing dataset before resubmitting. |
| 429 | Too Many Requests | Rate limit exceeded | Wait before retrying. |
| 500 | Internal Server Error | Server-side failure | Check the resource status before retrying. |
| 503 | Service Unavailable | Temporary service outage | Follow the retry recommendations below. |

### Example error response

**HTTP 400 Bad Request**

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "The 'name' field is required.",
    "request_id": "req_98342"
  }
}
```

Include the `request_id` when contacting support.

### Retry recommendations

- Retry GET requests that return HTTP 429, 500, or 503 using exponential backoff.
- Honor the `Retry-After` header when provided.
- Before retrying a POST request, verify that the original submission did not create a dataset or job.

## Integration checklist

Before moving your integration to production, verify that:

- [ ] API credentials are stored securely.
- [ ] Authentication and required permissions are configured.
- [ ] Dataset requests contain valid JSON.
- [ ] Ingestion jobs are monitored to completion.
- [ ] Processed record counts are verified.
- [ ] API errors are handled appropriately.
- [ ] Retry logic prevents unnecessary requests and duplicate ingestion.
- [ ] Sensitive information is excluded from application logs.


---

*Portfolio demonstration — Fictional API and illustrative responses.*
