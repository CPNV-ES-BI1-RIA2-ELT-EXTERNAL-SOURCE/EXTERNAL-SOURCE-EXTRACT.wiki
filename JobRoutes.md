# JobRoutes Module

## Overview
The `JobRoutes` module defines a route for handling API requests to extract data from external endpoints. It uses the `Extractor` and `HTTPClient` classes for data extraction and a cache system to optimize repeated requests. It also incorporates robust error handling and logging for operational insights.

---

## Key Features

1. **Data Caching**:  
   Avoids redundant extractions by checking a cache for existing data before initiating a new extraction.

2. **Unique Job Tracking**:  
   Each extraction request is assigned a unique `job_id` using `SecureRandom.uuid` for traceability.

3. **Error Management**:  
   Handles missing parameters, extraction failures, and unexpected errors with appropriate HTTP status codes and detailed error messages.

4. **Logging**:  
   Logs key events, such as job creation, data retrieval, and error occurrences, for monitoring and debugging.

---

## Route Definition

### `POST /api/v1/data/extract`

#### Purpose
Handles requests to extract data from an external API endpoint.

#### Request
- **Content-Type**: `application/json`
- **Body Parameters**:
  - `endpoint` (String): The URL of the API to extract data from.

#### Response
- **Status 200**:
  - If the data is cached:
    ```json
    {
      "dataSource": "URL_TO_CACHED_DATA"
    }
    ```
  - If the data is newly extracted:
    ```json
    {
      "dataSource": "URL_TO_NEWLY_EXTRACTED_DATA"
    }
    ```
- **Status 400**:
  - Missing or empty `endpoint` parameter:
    ```json
    {
      "error": "Missing endpoint parameter"
    }
    ```
- **Status 500**:
  - Max retries reached:
    ```json
    {
      "error": "Max retries reached while trying to extract data",
      "details": "Error details here"
    }
    ```
  - Unexpected error:
    ```json
    {
      "error": "Unexpected error occurred",
      "details": "Error details here"
    }
    ```

---

## Workflow

1. **Request Validation**:  
   - Validates the presence of the `endpoint` parameter.
   - Returns a `400 Bad Request` if the parameter is missing or empty.

2. **Cache Check**:  
   - Searches the cache using the `endpoint`.
   - If data is found, generates a presigned URL and returns it.

3. **Data Extraction**:  
   - Creates a new `HTTPClient` and `Extractor` instance.
   - Extracts data from the provided `endpoint`.
   - Logs the extraction process and stores the result in the cache.

4. **Error Handling**:  
   - Returns detailed errors for known issues (e.g., max retries reached).
   - Logs and returns a generic error message for unexpected failures.

---

## Example Request

### Curl Command
```bash
curl -X POST http://localhost:4567/api/v1/data/extract \
-H "Content-Type: application/json" \
-d '{"endpoint": "https://api.example.com/data"}'
