# CacheManager Class

## Overview
`CacheManager` handles a simple JSON database stored in S3, acting as a caching layer for data. It integrates with a `StorageProvider` for S3 operations and provides methods for adding, retrieving, and managing entries, as well as generating presigned URLs for cached data.

---

## Key Methods

### `update_json_db(uuid, endpoint)`
- Adds a new entry to the JSON database if the `uuid` is not already present.
- Creates an entry with `uuid`, `endpoint`, and the current date, then uploads the updated database to S3.

### `upload_json_data(uuid, endpoint, data, date = Date.today)`
- Checks the database for an existing `endpoint` on the given date.
  - If found, returns a presigned URL for the cached entry.
  - Otherwise:
    - Uploads the data to a path based on `uuid`.
    - Updates the database with the new entry.

### `search_json_db(query, date = Date.today)`
- Searches the database for an entry matching the `uuid` or `endpoint`, optionally filtered by date.

### `generate_signed_url(uuid)`
- Generates a presigned URL (valid for 24 hours) for accessing cached data identified by `uuid`.

---

## Private Methods

### `retrieve_json_db`
- Downloads and parses the JSON database from S3 if it exists.
- Returns `nil` if the database file is missing or invalid.

### `upload_json_db(json_db)`
- Uploads the updated JSON database to S3.

---

## Design Notes

1. **Database Optimization**:  
   Prevents duplicate uploads by checking for existing entries before adding new data.

2. **UUID-Based Paths**:  
   All cached data is stored under `cache/<uuid>`, ensuring uniqueness without requiring additional path management logic.

3. **Error Handling**:  
   Graceful fallbacks ensure missing files or invalid data don’t break functionality.

4. **Presigned URLs**:  
   Provides secure, time-limited access to cached objects without exposing credentials or requiring bucket-level access.

---

## Example Workflow

```ruby
# Initialize CacheManager
cache_manager = CacheManager.new(storage_provider, 'my-bucket')

# Upload JSON data and update the database
cache_manager.upload_json_data('uuid-1234', 'api/endpoint', { example: 'data' })

# Search for a database entry
entry = cache_manager.search_json_db('uuid-1234')

# Get a presigned URL for the cached object
url = cache_manager.generate_signed_url('uuid-1234')
