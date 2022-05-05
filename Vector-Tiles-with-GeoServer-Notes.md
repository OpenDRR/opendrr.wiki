(Wiki page created by Joost van Ulden on 3 May 2022)

GeoServer in a Container

```console
$ docker pull kartoza/geoserver
$ docker run -d --name "geoserver" -e GEOSERVER_ADMIN_PASSWORD=geoserver -e GEOSERVER_ADMIN_USER=admin -p 8080:8080 kartoza/geoserver
```

http://localhost:8080/geoserver [Username/PW: admin/geoserver]

Stopping the application

```console
$ docker ps (find the container name)
$ docker stop geoserver
```

Restarting

```console
$ docker start geoserver
```

1. Create data folder...

1. Copy files into it:

    ```console
    docker cp dsra_acm7p0_georgiastraitfault_indicators_s.gpkg \
        geoserver:/opt/geoserver/data_dir/workspaces/OpenDRR/dsra_acm7p0_georgiastraitfault_indicators_s.gpkg
    ```

1. Generate tiles...

1. Copy tiles to local machine out of container:

    ```console
    docker cp geoserver:/opt/geoserver/data_dir/tmp/tiles/OpenDRR_dsra_acm7p0_georgiastraitfault_indicators_s .
    ```

1. Change permissions to be able to test locally:

    ```console
    chmod -R 755 mapbox-tile-leaflet
    ```
