# HTTPClient Class

## Overview
The `HTTPClient` class provides functionality for making HTTP GET requests to an external API. It handles URL construction, query parameters, headers, and response parsing, ensuring a consistent approach to interacting with RESTful APIs.

---

## Key Features

1. **Flexible Query Parameters**:  
   Supports adding query parameters dynamically to the request.

2. **Custom Headers**:  
   Allows passing headers for each request, such as authorization tokens.

3. **JSON Response Handling**:  
   Automatically parses JSON responses, with error handling for invalid JSON.

4. **Error Reporting**:  
   Raises detailed errors for HTTP and JSON-related issues, including response codes and messages.

---

## Methods

### `get(endpoint, params = {}, headers)`
- **Purpose**: Sends an HTTP GET request to the specified endpoint.
- **Parameters**:
  - `endpoint` (String): The full URL of the endpoint to request.
  - `params` (Hash, optional): Query parameters to append to the URL.
  - `headers` (Hash): Headers to include in the request.
- **Returns**: Parsed JSON response from the API.
- **Raises**: `StandardError` for HTTP or JSON parsing failures.

---

## Private Methods

### `make_request(uri, request)`
- **Purpose**: Executes the HTTP request and returns the response.
- **Details**:
  - Uses `Net::HTTP.start` to manage the connection.
  - Enables HTTPS when the URL scheme is `https`.

### `handle_response(response)`
- **Purpose**: Processes the HTTP response.
- **Details**:
  - Parses the response body if the status is successful.
  - Raises errors for non-2xx responses or invalid JSON.

---

## Usage Example

```ruby
# Initialize the HTTP client
client = HTTPClient.new

# Define endpoint, query parameters, and headers
endpoint = 'https://api.example.com/data'
params = { key1: 'value1', key2: 'value2' }
headers = { 'Authorization' => 'Bearer token123', 'Accept' => 'application/json' }

# Send GET request and process the response
begin
  response = client.get(endpoint, params, headers)
  puts "Response: #{response}"
rescue StandardError => e
  puts "Error: #{e.message}"
end
