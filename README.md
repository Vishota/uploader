# uploader

A small file upload service in plain PHP, written in January 2023 and not used or maintained since. Three endpoints: `api/upload.php` takes a file and returns an id, `api/file.php` and `api/image.php` return a stored file by its id. `website/` is a one-page upload test.

The database connection is read from the environment: `UPLOADER_DB_NAME`, `UPLOADER_DB_USER`, `UPLOADER_DB_PASSWORD` (defaults: the old database name, user `root`, an empty password). The project stopped before the metadata storage was written: `main/StorageDatabase.php` is empty.

README written with AI assistance.
