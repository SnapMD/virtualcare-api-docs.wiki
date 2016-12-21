# File Sharing

## Purpose

The File Sharing API handles file management in the SnapMD platform. For the most part, these endpoints are found under the "filesharing" resource, but they will likely be standardized under the "files" endpoint in a later version of the API. Profile images are not currently placed under the File Sharing API, but may be in the future.

## Endpoint List

* v2/documents/{documentType}/hospitals/{hospitalId}
* v2/filesharing/file/{fileSharingType}/{fileId}
* v2/filesharing/file/{fileSharingType}/{fileId}/attach/{consultationId}
* v2/filesharing/file/{fileSharingType}/{fileId}/copy/{targetFolderId}
* v2/filesharing/file/{fileSharingType}/{fileId}/share
* v2/filesharing/file/{fileSharingType}/{uploadFolderId}
* v2/filesharing/folder/{fileSharingType}
* v2/filesharing/folder/{fileSharingType}/{folderId}
* v2/filesharing/folder/{fileSharingType}/{folderId}/copy/{targetFolderId}
* v2/filesharing/folder/{fileSharingType}/tag
* v2/filesharing/folder/admin
* v2/publicdocuments
* v2.1/filesharing/downloads
* v2.1/filesharing/downloads/{downloadId}
* v2.1/filesharing/files/{fileId}/history
* v2.1/filesharing/files/{fileId}/restore
* v2.1/filesharing/files/download/{filePublicLinkId}
* v2.1/filesharing/files/move
* v2.1/images/{id}

## Recipes

Any endpoints that handle administrative functions are listed under the "Administrative Functions" page.

### Document Types

Use __*GET*__ on one of the following endpoints to retrieve information about a specified document type which is used by a particular hospital.

1. __v2/documents/{documentType}/hospitals/{hospitalId}__
2. __v2/publicdocuments__

### File and Folder Manipulation

1. Use __*POST* v2/filesharing/file/{fileSharingType}/{fileId}/attach/{consultationId}__ to attach a file to an encounter.
2. Use __*POST* v2/filesharing/file/{fileSharingType}/{fileId}/copy/{targetFolderId}__ to attach a copay of a file to an encounter.
3. Use __*GET*__ or __*POST* v2/filesharing/folder/{fileSharingType}__ to access or create the user's home folder.
4. Use __*GET*__ or __*DELETE* v2/filesharing/folder/{fileSharingType}/{folderId}__ to access or delete a folder by ID.
5. Use __*POST* v2/filesharing/folder/{fileSharingType}/{folderId}/copy/{targetFolderId}__ to copy a file between folders.
6. Use __*GET* v2.1/filesharing/files/{fileId}/history__ to get the history of a file by its ID.
7. Use __*POST* v2.1/filesharing/files/{fileId}/restore__ to restore a previously deleted file.
8. Use __*POST* 2.1/filesharing/files/move__ to move a file between folders.

### Profile Images

Use __*GET* v2.1/images{id}__ to get a profile image by its ID.

### Searching Files and Folders

1. Use __*GET* v2/filesharing/folder/{fileSharingType}/tag__ to search for folders using a tag.

### Uploading and Downloading Files

1. Use __*POST* v2/filesharing/file/{fileSharingType}/{uploadFolderId}__ to upload a file to a particular folder.
2. Use __*GET* v2/filesharing/file/{fileSharingType}/{fileId}__ to get a download link for a particular file ID.
3. Use __*POST* v2.1/filesharing/downloads__ to download a file.
4. Use __*GET* v2.1/filesharing/downloads/{downloadId}__ to access a downloaded file.
5. Use __*GET* v2.1/filesharing/files/download/{filePublicLinkId}__ to get the content of a downloaded file.
6. Use __*GET* v2/filesharing/file/{fileSharingType}/{fileId}/share__ to get a link with which to share a file.