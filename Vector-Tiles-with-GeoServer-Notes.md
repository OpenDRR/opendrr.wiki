> This wiki page was created by Joost van Ulden on 3 May 2022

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

## GeoServer AWS EC2 instance

Start the EC2 instance (if it is stopped):

```console
$ aws ec2 start-instances --instance-ids i-03e0603c20262c7b8
```

Log into the instance:

```console
$ aws sso login
$ ssh -L 8080:localhost:8080 ubuntu@i-03e0603c20262c7b8
```

Once logged in, run `docker start geoserver` to start geoserver if it isn't running yet.

Then, thanks to the SSH port-forwarding above, GeoServer running on on AWS EC2 may be accessed from the local computer at http://localhost:8080/geoserver

***

See [More Notes on Vector Tiles with GeoServer](https://github.com/OpenDRR/confidential/wiki/More-Notes-on-Vector-Tiles-with-GeoServer) for more draft notes.
