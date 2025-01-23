# External Source Extract

## What is External Source Extract?

**External Source Extract** is a project designed for extracting data from external APIs while addressing data integrity issues like duplicates and missing data. The application features robust error handling, detailed logging, and a modular architecture, making it reliable, easy to maintain, and extendable.

### Key Features:
- **Data Integrity**: Handles duplicates and missing data gracefully.
- **Error Handling**: Implements custom exceptions for specific scenarios.
- **Logging**: Comprehensive logging to track operations and issues.
- **Thorough Testing**: Includes a complete test suite for reliability.
- **Docker Support**: Run seamlessly using Docker or locally.

---

## Prerequisites

Before running the project, ensure the following tools are installed:

- **Ruby**: Version `3.3.6` ([Installation Guide](https://www.ruby-lang.org/en/news/2024/11/05/ruby-3-3-6-released/))
- **Bundler**: Version `2.5.22`
- **Docker**: Version `20.10.8` ([Installation Guide](https://docs.docker.com/get-docker/))

### Verify Installed Versions:
```sh
ruby --version
bundler --version
docker --version
