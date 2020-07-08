## Introduction

The purpose of this document is to define the REST interface of the Registry component

## Authentication

`POST /v1/users/authenticate`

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

`GET /v1/ddb/`

List all organizations

`GET /v1/ddb/{org}`

Get details of organization and list datasets #ref Dataset

`POST /v1/ddb/{org}`

Create new organization

`DELETE /v1/ddb/{org}`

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
    "metadata": { 
        "key1": "value1", 
        "key2": "value2" 
    },
}
```

`GET /v1/ddb/{org}/{dataset}`

Get details of dataset

`POST /v1/ddb/{org}/{dataset}`

Create new dataset

`PUT /v1/ddb/{org}/{dataset}`

Edit dataset

`DELETE /v1/ddb/{org}/{dataset}`

Delete dataset and all its contents

### Objects

Object of type `image` example:

```yaml
{
    "type": "image",
    "parentObject": 234,
    "id": 123,
    
    "name": "DJI_0287.JPG",
    "creationDate": "2019-04-23T18:26:43.511Z",
    "size": 8186054,
    "lastEdit": "2020-05-12T12:54:21.135Z",
    "hash": "08e395b4e17afb4572c906d5b5bb1611165d2feb",

    "location": {
        "latitude": "45.494552",
        "longitude": "9.110414",
        "altitude": "12.33423434",
    },    
    "cameraOrientation": {
        "pitch": 43,
        "yaw": 12,
        "roll": -10
    },
    "imageSize": {
        "width": 2240,
        "height": 1680
    },
    "focal": {
        "length": 21,
        "length35": 43
    },
    "sensorSize": {
        "width": 2.3,
        "height": 2.5
    },
    "metadata": {
        "Manufacturer": "CASIO",
        "Model": "QV-4000",
        "Orientation": "top - left",
        "Software": "Ver1.01",
        "DateTime": "2003:08:11 16:45:32",
        "YCbCr": "Positioning	centered",
        "Compression": "JPEG compression",
        "x-Resolution": "72.00",
        "y-Resolution": "72.00",
        "ResolutionUnit": "Inch",
        "ExposureTime": "1/659 sec.",
        "FNumber": "f/4.0",
        "ExposureProgram": "Normal program",
        "ExifVersion": "Exif Version 2.1",
        "DateTimeOriginal": "2003:08:11 16:45:32",
        "DateTimeDigitized": "2003:08:11 16:45:32",
        "ComponentsConfiguration": "Y Cb Cr -",
        "CompressedBitsPerPixel": "4.01",
        "ExposureBias": "0.0",
        "MaxApertureValue": "2.00",
        "MeteringMode": "Pattern",
        "Flash": "Flash did not fire.",
        "FocalLength": "20.1 mm",
        "MakerNote": "432 bytes unknown data",
        "FlashPixVersion": "FlashPix Version 1.0",
        "ColorSpace": "sRGB",
        "PixelXDimension": "2240",
        "PixelYDimension": "1680",
        "FileSource": "DSC",
        "InteroperabilityIndex": "R98",
        "InteroperabilityVersion": "(null)"
    },
    "notes": "This image is really good"
}
```
If the object has no parent, the field `parentObject` is null

Object of type `folder` example:

```yaml
{
    "type": "folder",
    "parentObject": 194,
    "id": 9,

    "name": "images",
    "creationDate": "2019-04-23T18:26:43.511Z",
    "size": 576856,
    "objectsCount": 32,
    "lastEdit": "2020-05-12T12:54:21.135Z",
    "hash": "08e395b4e17afb4572c906d5b5bb1611165d2feb",
    
    "metadata": {
        "pilot": "James H. Doolittle"        
    },
    "notes": "I was in a rush"
}
```

`GET /v1/ddb/{org}/{dataset}/obj`

List objects inside dataset

`GET /v1/ddb/{org}/{dataset}/obj/{obj}`

Get object info

`GET /v1/ddb/{org}/{dataset}/obj/{obj}/data`

Get object data (binary download), only for content files: images, etc...

`POST /v1/ddb/{org}/{dataset}/obj/{obj}/data`

Replace object data (binary upload), only for content files: images, etc...

`POST /v1/ddb/{org}/{dataset}/obj/`

Create new object

`PUT /v1/ddb/{org}/{dataset}/obj/{obj}`

Edit object

`DELETE /v1/ddb/{org}/{dataset}/obj/{obj}`

Delete object
