# Technology Choices

- This document outlines the choices made in the project, including technologies and attributes names.

## **Technologies**

### Ruby with Minitest
The project is written in Ruby using Minitest for testing. We needed a language with excellent community support that could handle making HTTP requests, handling JSON data and that our team could understand and enjoy coding with. 

We chose Ruby because it meets the following requirements:
- Support for easy-to-write and readable tests
- An object-oriented scripting language
- Language must be compatible with HTTP and JSON
- Can be dockerized

### **Sinatra Framework**
We chose **Sinatra** for its simplicity, flexibility, and suitability for lightweight API. 

Key reasons:
- **Easy to Use**: Sinatra’s minimalistic design makes it easy to build and maintain APIs.
- **Asynchronous Request Handling**: Ensure non-blocking operations by managing multiple requests.
- **Dockerizable**: Sinatra’s lightweight architecture allows it to be easily containerized and deployed as a microservice

## **Attribute Names**

The project includes several key attributes that reflect critical components and their roles:

- **`http_client`**: Handles HTTP requests and interactions with external APIs (an instance of the `HTTPClient` class).
- **`logger`**: Manages logging of events, errors, and information.
- **`current_data`**: Represents the data currently being processed by the system.
- **`cache_manager`**: Integrates with the caching system to avoid redundant API calls and improve efficiency.

## **Caching System**

We implemented a caching system using S3 to ensure the application remains stateless. Here’s how it works:

- **S3 as Cache Storage**: Cached files are stored in S3 using a generated UUID as their unique identifier.
- **Index with `json_db.json`**: A JSON file (`json_db.json`) is stored in S3, containing metadata for each cached file, including its associated endpoint and the date it was cached.
- **Optimized API Calls**: Before making a new API call, the system checks `json_db.json` to see if the endpoint has already been processed and when. If a cached version exists, the download is handled directly by AWS, offloading the load from our system.
- **Current Limitations**: 
  - The caching system could be more optimized, and further improvements are planned for future sprints.
  - A mechanism to periodically clean up the cache and set expiration dates for cached files is needed to prevent stale data accumulation.


## **Conclusion**

The technology choices and conventions used in this project—Ruby, Minitest, Sinatra, and S3-based caching—create a robust, maintainable, and scalable application. While the caching system meets current needs, future iterations will focus on optimizing cache management, including automatic expiration and cleanup processes.
