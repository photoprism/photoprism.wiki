## Parameters ##
You can either use environment variables, a [config file](https://github.com/photoprism/photoprism/blob/develop/configs/photoprism.yml) or command line parameters to configure `photoprism`. Environment variables are usually best for dockerized applications. You can easily set them in [docker-compose.yml](https://github.com/photoprism/photoprism/blob/develop/docker-compose.yml) without touching any other files. We try to keep this table updated, but at times the actual parameters may be different while we are adding features (you are welcome to fix it):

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

## Help ##
`photoprism help` shows all available commands and options.

## Show current settings ##
`photoprism config` lists all parameters and their values:

```Shell
PHOTOPRISM_DEBUG=false ./photoprism --database-dsn=test@test config 

NAME                  VALUE
debug                 false
config-file           
darktable-cli         /usr/bin/darktable-cli
originals-path        /srv/photoprism/assets/photos/originals
import-path           /srv/photoprism/assets/photos/import
export-path           /srv/photoprism/assets/photos/export
cache-path            /srv/photoprism/assets/cache
assets-path           /srv/photoprism/assets
database-driver       mysql
database-dsn          test@test
```

Next: **[[Tests]]**

[[Back to Development Environment|Development Environment]]