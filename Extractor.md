# Extractor Class

## Overview
The `Extractor` class manages data retrieval from APIs, focusing on logging, error handling, and modularity. It is designed to integrate with an HTTP client and handle JSON-formatted responses efficiently. This class also includes customizable logging for debugging and monitoring.

---

## Key Components

### Attributes
- **`http_client`**: The HTTP client used for making API requests. Set dynamically during execution.
- **`logger`**: A `Logger` instance for capturing logs, defaulting to a file path specified in the `EXTRACT_LOG_PATH` environment variable or `logs/extract_log.log`.
- **`current_data`**: Stores the last retrieved data from the API.
- **`endpoint`**: The API endpoint currently being queried.

---

## Methods

### `initialize`
- Sets default values for attributes.
- Creates a logger instance that writes to a file or default log path.

### `extract(http_client:, endpoint:)`
- **Purpose**: Queries an API endpoint and retrieves JSON-formatted data.
- **Parameters**:
  - `http_client`: The HTTP client instance for sending requests.
  - `endpoint`: The API endpoint URL.
- **Process**:
  - Sets the `http_client` and `endpoint`.
  - Logs the start of the extraction process.
  - Sends a GET request to the `endpoint` with JSON headers.
  - Logs the size of the retrieved data.
  - Returns the extracted data as a hash.

---

## Notes

1. **Error Handling**:  
   While basic operations are logged, ensure error cases (e.g., network issues or invalid JSON) are caught by the calling context. Extending this class to include retry logic or timeout handling is recommended for robust usage.

2. **Dynamic HTTP Client**:  
   The `http_client` is passed as a parameter, making the class agnostic to specific HTTP libraries. This design allows the use of libraries like `Net::HTTP`, `Faraday`, or others.

3. **Custom Logging**:  
   The logger ensures all activities are tracked. Use the `EXTRACT_LOG_PATH` environment variable to customize the log file location as needed.

4. **JSON Headers**:  
   Requests default to expecting `application/json` responses. Modify or extend headers based on API requirements.

---

## Example Usage

```ruby
# Example HTTP client class
class HttpClient
  def get(endpoint, headers)
    # Simulate an API request (replace with real HTTP client logic)
    { data: "Sample data from #{endpoint}" }
  end
end

# Initialize Extractor
extractor = Extractor.new

# Set up the HTTP client and extract data
http_client = HttpClient.new
data = extractor.extract(http_client: http_client, endpoint: 'https://api.example.com/data')

# Output extracted data
puts data
