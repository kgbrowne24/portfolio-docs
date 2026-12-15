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

**Tools:** curl, JSON, Markdown, and Docusaurus.

*This sample uses a fictional API. Requests and responses are illustrative and have not been validated against a live service.*


## Overview

## Overview

The Meridian API enables applications and automated workflows to submit structured data for processing.

This guide explains how to submit a dataset, monitor its ingestion status, and verify that the data is available for downstream analytics.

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
*Replace the base URL in each example with the endpoint for your environment.*
:::

## Step 1: Configure authentication

Meridian uses API keys to authenticate requests through the `Authorization` header using the Bearer authentication scheme.

Set the following environment variable, replacing `your-api-key` with your API key:

```bash
export MERIDIAN_API_KEY="your-api-key"
```

All subsequent requests reference this environment variable.

:::tip
Never commit API keys to source control or include them in application logs. For production integrations, use a secure secrets management solution.
:::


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

If the job fails, review the `errors` array in the response to identify the cause.

For automated integrations, poll the status endpoint at reasonable intervals until the job reaches `completed` or `failed`. Increase the interval for long-running jobs, respect API rate limits, and enforce a timeout.

When the job status is `completed`, verify that `processed_records` matches the number of submitted records and `failed_records` is `0` before proceeding to Step 4.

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

If both conditions are met, the dataset is available for downstream analytics.

If the record count is unexpected, review the ingestion job and any record-level errors before attempting to resubmit the data.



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

- Retry GET requests that return HTTP 429, 500, or 503 using exponential backoff and a limited number of attempts.
- Honor the `Retry-After` header when provided.
- Before retrying a POST request, confirm that the original submission did not create a dataset or job. If the outcome cannot be determined, do not automatically resubmit the request.



