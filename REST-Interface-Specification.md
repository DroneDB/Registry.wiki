## Introduction

The purpose of this document is to define the REST interface of the Registry component

## Authentication

`POST /users/authenticate`

Authenticate with the server. 

Request body:

```yaml
{ 
    "username": "test", 
    "password": "12345678"
}
```
Response:

```yaml
{ 
    "id": "1", 
    "firstName": "John",
    "lastName": "Bolton",
    "userName": "test",
    "password": null,
    "token": "[...]"
}
```

## Share

`POST /ddb/share/init`

Params: `tag` (org/dataset), `password` (optional, if set private, otherwise public dataset)

`POST /ddb/share/upload`

`POST /ddb/share/commit`

Note: see https://github.com/OpenDroneMap/NodeODM/blob/master/docs/index.adoc#post-tasknewinit, https://github.com/OpenDroneMap/NodeODM/blob/master/docs/index.adoc#post-tasknewuploaduuid and https://github.com/OpenDroneMap/NodeODM/blob/master/docs/index.adoc#post-tasknewcommituuid for inspiration, does not need to match, but it's a starting point. Perhaps there's better ways.

Calls to `/ddb/share/upload` can be parallel to allow for parallel uploads.

## Filesystem

### Organization

Organization example:

```yaml
{ 
    "name": "orgname", 
    "description": "This organization has got the best datasets!"
    "creationDate": "2019-04-23T18:25:43.511Z"
}
```

`GET /ddb/`

List all organizations

`GET /ddb/{org}`

Get details of organization and list datasets #ref Dataset

`POST /ddb/{org}`

Create new organization

`DELETE /ddb/{org}`

Delete organization and all its contents

### Dataset

Dataset example:

```yaml
{
    "name": "odm_data_aukerman",
    "description": "Here it is a realy good dataset",
    "creationDate": "2019-04-23T18:25:43.511Z",
    "license": "Creative Commons Zero v1.0 Universal",
    "size": 340123382,
    "objectsCount": 194,
    "lastEdit": "2020-05-12T12:54:21.135Z",
    "meta": { 
        "key1": "value1", 
        "key2": "value2" 
    },
}
```

`GET /ddb/{org}/{dataset}`

Get details of dataset

`POST /ddb/{org}/{dataset}`

Create new dataset

`PUT /ddb/{org}/{dataset}`

Edit dataset

`DELETE /ddb/{org}/{dataset}`

Delete dataset and all its contents

### Objects

Object of type `image` example:

Should match `ddb info --format json DJI_0287.JPG`

```yaml
{
  "id": 123,
  "path": "path/to/DJI_0287.JPG",
  "cdate": 1481082134, // UTC unix timestamp
  "mtime": 1481082134,
  "hash": "08e395b4e17afb4572c906d5b5bb1611165d2feb",
  "depth": 2,
  "size": 4024770,
  "type": 3,  // See https://github.com/DroneDB/DroneDB/blob/master/libs/types.h

  "meta": {
    "cameraPitch": -89.9000015258789,
    "cameraRoll": 0.0,
    "cameraYaw": 45.0,
    "captureTime": 1466717519000.0,
    "focalLength": 3.4222222222222225,
    "focalLength35": 20.0,
    "height": 2250,
    "make": "DJI",
    "model": "FC300S",
    "orientation": 1,
    "sensor": "dji fc300s",
    "sensorHeight": 3.4650000000000003,
    "sensorWidth": 6.16,
    "width": 4000
  },
  "point_geom": {
    "crs": {
      "properties": {
        "name": "EPSG:4326"
      },
      "type": "name"
    },
    "geometry": {
      "coordinates": [
        -91.99455988888889,
        46.842607083333334,
        198.31
      ],
      "type": "Point"
    },
    "properties": {},
    "type": "Feature"
  },
  "polygon_geom": {
    "crs": {
      "properties": {
        "name": "EPSG:4326"
      },
      "type": "name"
    },
    "geometry": {
      "coordinates": [
        [
          [
            -91.9946977338554,
            46.842964997231924,
            158.51000076293946
          ],
          [
            -91.9950761686676,
            46.84271189347757,
            158.51000076293946
          ],
          [
            -91.99442040670127,
            46.84225026546232,
            158.51000076293946
          ],
          [
            -91.99404197212225,
            46.84250336706982,
            158.51000076293946
          ],
          [
            -91.9946977338554,
            46.842964997231924,
            158.51000076293946
          ]
        ]
      ],
      "type": "Polygon"
    },
    "properties": {},
    "type": "Feature"
  }
}
```

Both the `point_geom` and `polygon_geom` follow the GeoJson specification 

https://geojson.io/ and https://en.wikipedia.org/wiki/GeoJSON

Hierarchy information can be inferred from `path`. Efficient queries can be further performed using "depth".

Object of type `folder` example:

```yaml
{
    "type": 1,
    "path": "path/to"
    ....
}
```

Has a parent at "path".

`GET /ddb/{org}/{dataset}/{path}`

List objects inside dataset

Get object info

`GET /ddb/{org}/{dataset}/{path/to/file}/info`

Get object data (binary download), only for content files: images, etc...

`GET /ddb/{org}/{dataset}/{path/to/file}`

Replace object data (binary upload), only for content files: images, etc...

`POST /ddb/{org}/{dataset}/{path/to/file}`

Create new object

`PUT /ddb/{org}/{dataset}/{path/to/file}`

Edit object

`DELETE /ddb/{org}/{dataset}/{path/to/file}`

Delete object
