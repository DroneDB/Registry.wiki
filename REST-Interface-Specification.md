## Introduction
The purpose of this document is to define the REST interface of the Registry component

## Filesystem 

### Organization

`GET /v1/`

List all organizations

`GET /v1/`**`{org}`**

Get details of organization and list datasets

`POST /v1/`**`{org}`**

Create new organization

`DELETE /v1/`**`{org}`**

Delete organization and all its contents

### Dataset

`GET /v1/{org}/`**`{dataset}`**

Get details of dataset

`POST /v1/{org}/`**`{dataset}`**

Create new dataset

`PUT /v1/{org}/`**`{dataset}`**

Edit dataset

`DELETE /v1/{org}/`**`{dataset}`**

Delete dataset and all its contents

### Objects

`GET /v1/{org}/{dataset}/`**`obj`**`/`

List objects inside dataset

`GET /v1/{org}/{dataset}/obj/`**`{obj}`**

Get object info

`GET /v1/{org}/{dataset}/obj/{obj}/`**`data`**

Get object data (binary)

`POST /v1/{org}/{dataset}/`**`obj`**`/`

Create new object

`PUT /v1/{org}/{dataset}/obj/`**`{obj}`**

Edit object

`DELETE /v1/{org}/{dataset}/obj/`**`{obj}`**

Delete object