GeoServer in a Container

```$ docker pull kartoza/geoserver```
```$ docker run -d --name "geoserver" -e GEOSERVER_ADMIN_PASSWORD=geoserver -e GEOSERVER_ADMIN_USER=admin -p 8080:8080 kartoza/geoserver```

http://localhost:8080/geoserver [Username/PW: admin/geoserver]

Stopping the application
```$ docker ps (find the container name)```
```$ docker stop geoserver```

Restarting
```$ docker start geoserver```

1. Create data folder...

1. Copy files into it:

```
docker cp dsra_acm7p0_georgiastraitfault_indicators_s.gpkg geoserver:/opt/geoserver/data_dir/workspaces/OpenDRR/dsra_acm7p0_georgiastraitfault_indicators_s.gpkg
```

1. Generate tiles...

1. Copy tiles to local machine out of container:

```docker cp geoserver:/opt/geoserver/data_dir/tmp/tiles/OpenDRR_dsra_acm7p0_georgiastraitfault_indicators_s .```

1. Change permissions to be able to test locally:

chmod -R 755 mapbox-tile-leaflet
