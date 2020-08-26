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
    "token": "[...]"
}
```

## Share

`POST /ddb/share/init`

Initializes a new share transaction and creates a new upload batch. It allows the client to create a new organization and dataset in one call. 

Request body:

```yaml
{
    "organization": {
        "id": "test",
        "name": "Test organization",
        "description": "This is a test organization",
        "isPublic": true
    },
    "dataset": {
        "slug": "first",
        "name": "First dataset",
        "description": "This is my first dataset",
        "isPublic": true
    }
}
```

the `description` fields are not mandatory. If not specified, the `isPublic` fields are set to false.

Response:

```yaml
{ 
    "token": "[...]"
}
```

This token identifies the batch and allows to perform the uploads using the `upload` endpoint

`POST /ddb/share/upload/{token}/{path/to/file}`

Adds a new file to a specific batch in a certain path. 
Example: `/ddb/share/upload/Zg0GlCyth03Lp9sWnQAP7CeYgUyJ6aH9/IMG_20160904_130804.jpg`
This call adds the file `IMG_20160904_130804.jpg` to the batch identified by `Zg0GlCyth03Lp9sWnQAP7CeYgUyJ6aH9` token

Request body contains one field called `file` that contains the uploaded file.

`POST /ddb/share/commit/{token}`

Closes a batch, no more uploads are allowed.

### Organization

Organization example:

```yaml
{ 
    "name": "test", 
    "description": "This organization has got the best datasets!"
    "creationDate": "2019-04-23T18:25:43.511Z",
    "isPublic": true,
    "owner": "micky"
}
```

`GET /ddb/`

List all organizations

`GET /ddb/{org}`

Get details of organization

`POST /ddb/{org}`

Create new organization

`DELETE /ddb/{org}`

Delete organization and all its contents

### Dataset

Dataset example:

```yaml
{
    "id": "odm_data_aukerman"
    "name": "ODM data Aukerman",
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

`GET /ddb/{org}/ds/{dataset}`

Get details of dataset

`POST /ddb/{org}/ds/{dataset}`

Create new dataset

`PUT /ddb/{org}/ds/{dataset}`

Edit dataset

`DELETE /ddb/{org}/ds/{dataset}`

Delete dataset and all its contents

### Objects

Object of type `image` example:

Should match `ddb info --format json DJI_0287.JPG`

```yaml
{
  "id": 123,
  "path": "path/to/DJI_0287.JPG",
  "mtime": 1481082134,
  "hash": "08e395b4e17afb4572c906d5b5bb1611165d2feb",
  "depth": 2,
  "size": 4024770,
  "type": 3, 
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

`GET /ddb/{org}/ds/{dataset}/info/{path/to/file}`

List objects inside dataset (file infos)

`GET /ddb/{org}/ds/{dataset}/obj/{path/to/file}`

Get object data (binary download), only for content files: images, etc...

`POST /ddb/{org}/ds/{dataset}/obj/{path/to/file}`

Create new object

`DELETE /ddb/{org}/{dataset}/obj/{path/to/file}`

Delete object
