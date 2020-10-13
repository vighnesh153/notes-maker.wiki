Root path: `/api/`

### Folders endpoints
path: `/folders`

1. Read folder
    - sub-path: `/<FOLDER-ID`
    - method: `GET`

1. Read public or private sections
    - sub-path: `/sections/public` | `/sections/private`
    - method: `GET`

1. Create new folder
    - method: `POST`
    - body: 
    ```json
      {
        "name": "<FOLDER-NAME>",
        "parent_folder_id": "<PARENT-FOLDER-ID>",
      }
    ```

1. Update folder's name
    - sub-path: `/<FOLDER-ID`
    - method: `PATCH`
    - body: 
    ```json
    {
      "new_name": "<NEW-FOLDER-NAME>" 
    }
    ```

1. Delete folder
    - sub-path: `/<FOLDER-ID`
    - method: `DELETE`


### Files endpoint
path: `/files`

1. Read file
    - sub-path: `/<FILE-ID`
    - method: `GET`

1. Create new file.
    - method: `POST`
    - body: 
    ```json
    {
      "name": "<FILE-NAME>",
      "parent_folder_id": "<PARENT-FOLDER-ID>"
    }
    ```

1. Update file name.
    - sub-path: `/<FILE-ID`
    - method: `PATCH`
    - body: 
    ```json
    {
      "new_name": "<NEW-FILE-NAME>"
    }
    ```

1. Update files' content.
    - sub-path: `/content`
    - method: `PATCH`
    - body: 
    ```json
    [
      {
        "file_id": "<FILE-ID>",
        "content": "<CONTENT-OF-THE-FILE>"
      },
      {
        "file_id": "<FILE-ID>",
        "content": "<CONTENT-OF-THE-FILE>"
      },
      {
        "file_id": "<FILE-ID>",
        "content": "<CONTENT-OF-THE-FILE>"
      },
      ...
    ]
    ```

1. Delete file.
    - sub-path: `/<FILE-ID`
    - method: `DELETE`


### Auth endpoints
path: `/oauth`

1. Github sign in
    - subpath: `/github`
    - method: `GET`
    
    - Callback URL:
        - subpath: `/github/complete`
        - method: `GET`

    - on success, redirect to `/` (endpoint in the frontend side)
    - on failure, redirect to `/login?error=someErrorMessage` (endpoint in the frontend side)
        