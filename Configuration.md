You can either use environment variables, a config file or command line parameters to configure `photoprism`:

| Parameter Name    | Environment Variable       | 
|:------------------|:---------------------------|
| debug             | PHOTOPRISM_DEBUG           |
| config-file       | PHOTOPRISM_CONFIG_FILE     |
| darktable-cli     | PHOTOPRISM_DARKTABLE_CLI   |
| assets-path       | PHOTOPRISM_ASSETS_PATH     |
| cache-path        | PHOTOPRISM_CACHE_PATH      |
| originals-path    | PHOTOPRISM_ORIGINALS_PATH  |
| import-path       | PHOTOPRISM_IMPORT_PATH     |
| export-path       | PHOTOPRISM_EXPORT_PATH     |
| server-host       | PHOTOPRISM_SERVER_HOST     |
| server-port       | PHOTOPRISM_SERVER_PORT     |
| server-mode       | PHOTOPRISM_SERVER_MODE     |
| database-driver   | PHOTOPRISM_DATABASE_DRIVER |
| database-dsn      | PHOTOPRISM_DATABASE_DSN    |

Environment variables are usually best for dockerized applications. You can easily set them in `docker-compose.yml` without touching any other files.

Next: [[Tests]]