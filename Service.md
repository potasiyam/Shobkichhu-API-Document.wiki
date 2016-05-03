# Service API
## 1) Create New Service
This is used to create a new service to shobkichu.com using a HTTP based API. You can also upload a service from your website to shobkichhu.com

### Method
    POST

### URI
    /sites/{siteId}/services

### Sample Request
Following is a sample request of Create product.

    {

        "name" : "Taxi Booking",

        "description" : "Yellow taxi is a taxi service that serves yellow taxis",

        "category": 3,

        "images" : ["http://www.google.com/2233.jpg","http://www.google.com/2231.png"],

        "url" : "http://yellowtaxi.com",

        "cost" : 6.50,

        "cost_type" :    "fixed",

        "location_of_service": "Dhaka",

        "service_onboard_time" : 1,

        "service_onboard_time_unit" : "hours",

        "contact_no" : "0177XXXXXX",

        "available_time_from" : 6,

        "available_time_to" :    22,

        "available_day_from" : 0,

        "available_day_to" : 6
    }

Following are the Request parameters of Create Product.


| Parameter Name        | Description           | Type  | Mandatory / Optional        | Options        |
| ------------- |-------------| :-----: | -----:|:-----|
| name      | Name of the service | String | Mandatory | N/A |
| description      | Description of the service | String | Mandatory | N/A |
| category      | id of category of shobkichhu.com, ids' are available at category api | integer | Mandatory | N/A |
| images      | Image url of products | array of strings | Mandatory | upto 4 images |
| url      | Url of the desired service | String | Mandatory | N/A |
| cost      | Cost in bdt | double | Optional | N/A |
| cost_type      | Cost in bdt | double | Mandatory | fixed, negotiable |
| location_of_service      | Availability location of service | String | Optional | [0:100] |
| service_onboard_time      | Service onboard time | int | Optional | N/A |
| service_onboard_time_unit      | Service onboard time unit | int | Optional | days,hours,minutess |
| contact_no      | Contact No | string | Optional | N/A |
| available_time_from      | Service available starts from | int | Mandatory | N/A |
| available_time_to      | Service available ends time | int | Mandatory | N/A |
| available_day_from      | Service available starts day (Sunday: 0, Monday:1 etc) | int | Mandatory | [0:6] |
| available_day_to      | Service available ends day (Sunday: 0, Monday:1 etc) | int | Mandatory | [0:6] |
| site_id      | Your website id, retrive the site id from admin.shobkichhu.com admin-debug.shobkichhu.com for development | int | Mandatory | N/A |

### Responses

Following is the sample of responses

    { 

        "message"       :    "Service created successfully",

        "service_id"    :    "serviceId"

    }

Following are the Response parameters of Send service.

| Parameter Name        | Description           | Type  |
| ------------- |:-------------:| -----:|
| message      | status message of response | String |
| service_id      | Will return the service id | int |

# 2) Update Service
This is used to update any service of shobkichu.com you own using a HTTP based API. 

### Method
     ;
### URI
     ;

### Sample Request
Following is a sample request of update product.

    {
     
        "product_ID" : 12
        "stock"      : 32

    }

Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|


### Sample Response
Following is a sample request of update product.



Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|



# 3) Delete Service
This is used to delete any product of shobkichu.com you own using a HTTP based API. 

### Method
    DELETE
### URI
     /services/{serviceId}

### Sample Response
Following is a sample request of update product.

    {

         'message':"Service Successfully Deleted"

    }


# 4) Publish Service
This is used to update any product of shobkichu.com you own using a HTTP based API. 

### Method
    POST
### URI
    

### Sample Request
Following is a sample request of update product.



Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|



### Sample Response
Following is a sample request of update product.



Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  |
| ------------- |-------------| -----:|


# 4) Unpublish Service


### Method
    POST
### URI
     

### Sample Request
Following is a sample request of unpublish product.



Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|



### Sample Response
Following is a sample request of update product.



Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  |
| ------------- |-------------| -----:|


# 5) Get All Service
This is used to get all products of shobkichu.com you own using REST API. 

### Method
    GET
### URI
    /sites/{siteId}/services

Following are the Input parameters of get all products.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|
| site_ID      | Your website ID | int | Mandatory |


###  Response
All product as json Object

Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        | Options        |
| ------------- |-------------| :-----: | -----:|:-----|
| name      | Name of the service | String | Mandatory | N/A |
| description      | Description of the service | String | Mandatory | N/A |
| category      | id of category of shobkichhu.com, ids' are available at category api | integer | Mandatory | N/A |
| images      | Image url of products | array of strings | Mandatory | upto 4 images |
| url      | Url of the desired service | String | Mandatory | N/A |
| cost      | Cost in bdt | double | Optional | N/A |
| cost_type      | Cost in bdt | double | Mandatory | fixed, negotiable |
| location_of_service      | Availability location of service | String | Optional | [0:100] |
| service_onboard_time      | Service onboard time | int | Optional | N/A |
| service_onboard_time_unit      | Service onboard time unit | int | Optional | days,hours,minutess |
| contact_no      | Contact No | string | Optional | N/A |
| available_time_from      | Service available starts from | int | Mandatory | N/A |
| available_time_to      | Service available ends time | int | Mandatory | N/A |
| available_day_from      | Service available starts day (Sunday: 0, Monday:1 etc) | int | Mandatory | [0:6] |
| available_day_to      | Service available ends day (Sunday: 0, Monday:1 etc) | int | Mandatory | [0:6] |
| site_id      | Your website id, retrive the site id from admin.shobkichhu.com admin-debug.shobkichhu.com for development | int | Mandatory | N/A |


# 5) Get Service
This is used to get all products of shobkichu.com you own using REST API. 

### Method
    GET
### URI
    /api/sites/{siteId}/services/{serviceId}

Following are the Input parameters of get all products.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|
| site_ID      | Your website ID | int | Mandatory |
| service_ID      | Your desired service id | int | Mandatory |


###  Response
single Product as json Object