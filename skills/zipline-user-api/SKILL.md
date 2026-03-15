---
name: zipline-user-api
description: >-
  Manage files on Zipline as an authenticated user: upload files and get
  public URLs, list files with pagination/search, delete single or batch
  files. Use when working with Zipline file operations, uploading content,
  or managing a user's file inventory.
---

# Zipline User File API

Per-user file operations: upload, list, search, and delete.

## Authentication

Zipline uses encrypted tokens — **not** Bearer tokens.

```
Authorization: <user_encrypted_token>
```

- The value is the encrypted token directly, no `Bearer ` prefix.
- Obtain the token via `GET /api/user/token` after logging in (see the zipline-admin-api skill for the provisioning flow).

## Upload Files

```
POST /api/upload
Authorization: <user_encrypted_token>
Content-Type: multipart/form-data

(multipart field "file" = binary file data)
```

Multiple files can be uploaded in a single request by repeating the `file` field.

### Optional headers

| Header | Description |
|--------|-------------|
| `x-zipline-original-name` | `true` to preserve original filename |
| `x-zipline-format` | Filename format: `random`, `uuid`, `date`, `name`, `gfycat` |
| `x-zipline-deletes-at` | Auto-delete: `1d`, `7d`, `never`, or `date=<ISO8601>` |
| `x-zipline-password` | Password-protect the file |
| `x-zipline-max-views` | Max view count before auto-delete |
| `x-zipline-folder` | Target folder ID |
| `x-zipline-no-json` | `true` to return plain-text URLs instead of JSON |
| `x-zipline-domain` | Override return URL domain |
| `x-zipline-filename` | Override filename (URL-encoded) |
| `x-zipline-file-extension` | Override file extension |

### Response (200)

```json
{
  "files": [
    {
      "id": "clxxx...",
      "name": "abc123.png",
      "type": "image/png",
      "url": "https://your-domain.com/u/abc123.png"
    }
  ],
  "deletesAt": "2025-03-22T12:00:00.000Z"
}
```

`files[].url` is the public access URL.

### curl example

```bash
curl -s -X POST "${ZIPLINE_URL}/api/upload" \
  -H "Authorization: ${USER_TOKEN}" \
  -H "x-zipline-original-name: true" \
  -F "file=@./photo.jpg"
```

### Python example

```python
import requests

def upload_file(base_url: str, token: str, file_path: str, original_name: bool = True) -> dict:
    headers = {"Authorization": token}
    if original_name:
        headers["x-zipline-original-name"] = "true"
    with open(file_path, "rb") as f:
        resp = requests.post(f"{base_url}/api/upload", headers=headers, files={"file": f})
    resp.raise_for_status()
    return resp.json()
```

## List Files

```
GET /api/user/files?page=1&perpage=15
Authorization: <user_encrypted_token>
```

### Query parameters

| Param | Default | Description |
|-------|---------|-------------|
| `page` | (required) | Page number |
| `perpage` | 15 | Items per page |
| `sortBy` | `createdAt` | `id`, `createdAt`, `updatedAt`, `name`, `size`, `type`, `views` |
| `order` | `desc` | `asc` or `desc` |
| `searchField` | `name` | `name`, `originalName`, `type`, `tags`, `id` |
| `searchQuery` | -- | Search text |
| `filter` | `none` | `dashboard`, `none`, `all` |
| `favorite` | `false` | Only favorites |
| `folder` | -- | Folder ID |

### Response (200)

```json
{
  "page": [
    {
      "id": "clxxx...",
      "name": "abc123.png",
      "originalName": "photo.png",
      "size": 102400,
      "type": "image/png",
      "views": 5,
      "maxViews": null,
      "favorite": false,
      "createdAt": "2025-03-15T10:00:00.000Z",
      "updatedAt": "2025-03-15T10:00:00.000Z",
      "deletesAt": null,
      "folderId": null,
      "password": null,
      "tags": [],
      "url": "/u/abc123.png"
    }
  ],
  "total": 42,
  "pages": 3
}
```

### curl example

```bash
curl -s "${ZIPLINE_URL}/api/user/files?page=1&perpage=20&sortBy=createdAt&order=desc" \
  -H "Authorization: ${USER_TOKEN}"
```

### Python example

```python
def list_files(base_url: str, token: str, page: int = 1, perpage: int = 15) -> dict:
    resp = requests.get(
        f"{base_url}/api/user/files",
        headers={"Authorization": token},
        params={"page": page, "perpage": perpage, "sortBy": "createdAt", "order": "desc"},
    )
    resp.raise_for_status()
    return resp.json()
```

## Delete a Single File

```
DELETE /api/user/files/<file_id>
Authorization: <user_encrypted_token>
```

Response (200): the deleted file object.

### curl example

```bash
curl -s -X DELETE "${ZIPLINE_URL}/api/user/files/<file_id>" \
  -H "Authorization: ${USER_TOKEN}"
```

## Batch Delete Files

```
DELETE /api/user/files/transaction
Authorization: <user_encrypted_token>
Content-Type: application/json

{
  "files": ["<file_id_1>", "<file_id_2>"],
  "delete_datasourceFiles": true
}
```

- `delete_datasourceFiles: true` also removes the physical file from storage.
- Omitting it deletes only the database record.

Response (200):

```json
{ "count": 2 }
```

### curl example

```bash
curl -s -X DELETE "${ZIPLINE_URL}/api/user/files/transaction" \
  -H "Authorization: ${USER_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"files": ["id1", "id2"], "delete_datasourceFiles": true}'
```

### Python example

```python
def delete_files(base_url: str, token: str, file_ids: list[str]) -> dict:
    resp = requests.delete(
        f"{base_url}/api/user/files/transaction",
        headers={"Authorization": token},
        json={"files": file_ids, "delete_datasourceFiles": True},
    )
    resp.raise_for_status()
    return resp.json()
```

## Error Codes

| Code | Meaning |
|------|---------|
| 1027 | No files to delete |
| 1028 | No files to update |
| 2001 | Invalid token |
| 9002 | Permission denied |
