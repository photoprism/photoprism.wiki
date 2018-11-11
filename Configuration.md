To configure PhotoPrism, you can either use environment variables, a config file or command line parameters:

| Parameter         | Environment                | Default                          |
|:------------------|:---------------------------|:---------------------------------|
| debug             | PHOTOPRISM_DEBUG           | false                            |
| config-file       | PHOTOPRISM_CONFIG_FILE     | /etc/photoprism/photoprism.yml   |
| darktable-cli     | PHOTOPRISM_DARKTABLE_CLI   | /usr/bin/darktable-cli           |
| assets-path       | PHOTOPRISM_ASSETS_PATH     | /var/photoprism                  |
| cache-path        | PHOTOPRISM_CACHE_PATH      | /var/photoprism/cache            | 
| originals-path    | PHOTOPRISM_ORIGINALS_PATH  | /var/photoprism/photos/originals |
| import-path       | PHOTOPRISM_IMPORT_PATH     | /var/photoprism/photos/import    |
| export-path       | PHOTOPRISM_EXPORT_PATH     | /var/photoprism/photos/export    |
| server-host       | PHOTOPRISM_SERVER_HOST     |                                  |
| server-port       | PHOTOPRISM_SERVER_PORT     | 80                               |
| server-mode       | PHOTOPRISM_SERVER_MODE     | release                          |
| database-driver   | PHOTOPRISM_DATABASE_DRIVER | mysql                            |
| database-dsn      | PHOTOPRISM_DATABASE_DSN    | photoprism:photoprism@tcp(database:3306)/photoprism?parseTime=true|

Next: [[Tests]]