# S3Client Class and StorageProvider Interface

## Overview
The `S3Client` class provides an implementation for working with AWS S3. It follows the `StorageProvider` interface, which standardizes cloud storage operations. This design allows easy replacement of AWS S3 with another service by implementing the same interface.

---

## `StorageProvider` Interface
### Purpose
A base interface for storage services. Subclasses must define:

- **`upload_file(file, bucket, object_key)`**  
  Upload a file to the specified bucket.

- **`list_files(bucket)`**  
  List all file keys in the bucket.

- **`delete_file(bucket, object_key)`**  
  Delete a file from the bucket.

Any subclass not implementing these methods will raise a `NotImplementedError`.

---

## `S3Client` Class
### Purpose
Implements the `StorageProvider` interface for AWS S3, supporting file uploads, deletions, listing, and retrieval, with additional support for generating presigned URLs.

### Key Methods

#### `initialize`
Initializes an S3 client using environment variables (`AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`).

#### `upload_file(file, bucket, object_key)`
Uploads a file to a bucket at the given key.

#### `list_files(bucket)`
Lists all file keys in a bucket.

#### `delete_file(bucket, object_key)`
Deletes a file from the bucket.

#### `get_file(bucket, object_key)`
Retrieves a file's content or returns `nil` if it doesn't exist. Handles errors gracefully.

#### `generate_presigned_url(bucket, object_key, expiration = 3600)`
Generates a temporary presigned URL for secure access. Ensures `expiration` is a positive integer.

---

## Notes
1. **Extensibility**:  
   The `StorageProvider` interface ensures modularity, enabling support for other storage systems without altering application logic.

2. **Error Handling**:  
   `get_file` handles missing keys and unexpected errors without disrupting the application.

3. **Security**:  
   Credentials are loaded from environment variables to avoid exposure in code.

4. **Temporary Access**:  
   Presigned URLs allow time-limited, secure access to files, useful for sharing or downloading without direct access credentials.

---

## Example Usage
```ruby
# Create the S3 client
s3_client = S3Client.new

# Upload a file
s3_client.upload_file('example.txt', 'my-bucket', 'folder/example.txt')

# List files
files = s3_client.list_files('my-bucket')

# Delete a file
s3_client.delete_file('my-bucket', 'folder/example.txt')

# Retrieve a file
content = s3_client.get_file('my-bucket', 'folder/example.txt')

# Generate a presigned URL
url = s3_client.generate_presigned_url('my-bucket', 'folder/example.txt')
