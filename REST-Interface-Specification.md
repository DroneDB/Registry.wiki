## Introduction
The purpose of this document is to define the REST interface of the Registry component

## Filesystem 

### Organization

`GET /v1/`

List all organizations

`GET /v1/{organization}`

Get details of organization and list datasets

`POST /v1/{organization}`

Create new organization

`PUT /v1/{organization}`

Edit organization


### Dataset

`GET /v1/{organization}/{dataset}`

Get details of dataset

`POST /v1/`

Create new organization

`PUT /v1/{organization}`

Edit organization

### File