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
        "parent_id": "<PARENT-FOLDER-ID>",
      }
    ```

1. Update folder's name
    - sub-path: `/<FOLDER-ID`
    - method: `PATCH`
    - body: 
    ```json
    {
      "name": "<NEW-FOLDER-NAME>" 
    }
    ```

1. Delete folders
    - sub-path: `/<FOLDER-ID`
    - method: `DELETE`
    ```
