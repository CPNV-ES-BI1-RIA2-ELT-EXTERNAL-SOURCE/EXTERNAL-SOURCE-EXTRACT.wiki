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

Here’s a more concise version of the Sinatra section:

---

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

## **Conclusion**

These technology choices and conventions aim to create a robust, maintainable, and scalable application. The combination of Ruby, Minitest, and effective attribute naming ensures a clean codebase, while decisions around timestamps and record definitions facilitate efficient data management.