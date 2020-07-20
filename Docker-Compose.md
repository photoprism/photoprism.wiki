[See here](https://docs.photoprism.org/getting-started/docker-compose/)
<!-- To simplify running PhotoPrism on a server, you may prefer to use [Docker Compose](https://docs.docker.com/compose/) - a tool for defining and running multi-container Docker applications.

### Step 1: Configure ###

Download [docker-compose.yml](https://dl.photoprism.org/docker/docker-compose.yml) (right click and *Save Link As...* or use `wget`) to a directory of your choice and edit directory names as needed:

```
wget https://dl.photoprism.org/docker/docker-compose.yml
```

By default, a folder named `Photos` in your home directory will be used to store all images. You don't need to create it.

PhotoPrism will also create the following sub-directories in your `Photos` folder: `Import`, `Export` and `Originals`. Copy photos to `Import` and import them from there, if you want to avoid duplicates.
Files that can not be imported - like videos - will stay in the `Import` directory, nothing gets lost.

### Step 2: Run ###

Open a terminal, go to the directory in which you saved the config file and run this command to start the server:

```
docker-compose up -d
```

Now open http://localhost:2342/ in a Web browser to see the user interface. The default password is "photoprism".

The port can be changed in `docker-compose.yml`. Remember to run `docker-compose restart` after changing the configuration. 

### Step 3: Import ###

Import photos from the Web UI or connect to the application container and run `photoprism import` after putting files in the `Import` folder:

```
docker-compose exec photoprism bash
photoprism import
```

To index photos in the `Originals` folder:

```
photoprism index
```

You should now be able to see your photos. You can continue using your favorite tools like Photoshop or Lightroom
to edit images in the `Originals` folder. Run `photoprism index` to reindex them as needed.
Even deleting and adding is possible. Easy, isn't it? -->