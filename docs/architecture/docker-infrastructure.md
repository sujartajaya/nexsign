
# NexSign Docker Infrastructure

## Overview

NexSign uses Docker Compose to provide a consistent
development and deployment environment.

## Infrastructure Services

| Service | Technology |
|---|---|
| Web Server | Nginx |
| Backend Runtime | PHP 8.4 FPM |
| Dependency Manager | Composer 2 |
| Frontend Runtime | Node.js 24 |
| Database | MySQL 8.4 |
| Cache and Queue | Redis 8 |
| Object Storage | SeaweedFS S3 Compatible |

## Docker Network

Network: nexsign-network

All infrastructure services communicate through
the internal Docker network.

## Object Storage

Provider: SeaweedFS

Image:
ghcr.io/seaweedfs/minio-compat@sha256:7dc586b4e00e8afc495471b06c704f70abe08ff97229e8b9e263c76c05f7051e

Bucket: nexsign-media

Application identity: nexsign_backend

Permissions:

- Read:nexsign-media
- Write:nexsign-media
- List:nexsign-media

Internal S3 endpoint:
http://minio:9000

Host S3 endpoint:
http://localhost:9001

Administration console:
http://localhost:9002

## Security

- Application credentials are separate from administrator credentials.
- Application access is restricted to the nexsign-media bucket.
- Credentials must never be committed to Git.
- Real credentials are stored in the local .env file.
- The .env.example file contains configuration templates only.
- Tenant-level authorization is enforced by the application.

## Validation Results

- S3 authentication: PASS
- List objects: PASS
- Upload object: PASS
- Download object: PASS
- SHA-256 integrity: PASS
- Persistence after restart: PASS
- DeleteObject API: PASS
- Unauthorized bucket listing: DENIED (PASS)
- Unauthorized bucket upload: DENIED (PASS)

## Known Compatibility Issue

The AWS CLI high-level command `aws s3 rm`
returned SignatureDoesNotMatch.

The low-level `aws s3api delete-object` command
completed successfully.

The root cause has not yet been determined.
Deletion must be tested again using AWS SDK for PHP
during Laravel integration.

## Image Versioning

The SeaweedFS image is pinned by SHA-256 digest
to prevent unexpected version changes.

Other infrastructure images currently use version tags.

## Persistent Storage

- mysql-data
- redis-data
- seaweedfs-data
- composer-cache
- frontend-node-modules

Persistent volumes must not be deleted during
normal deployment or container recreation.
