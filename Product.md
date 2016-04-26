# Product API
## 1) Create New Product
This is used to create a new product to shobkichu.com using a HTTP based API. You can upload a product from your website to shobkichhu.com

### Method
    POST

### URI
    /product/create

### Sample Request
Following is a sample request of Create product.


    {

     "applicationId":"APP_000027", 

     "password":"10d8769c825f4aad0c511dfe3de3f121", 

     "message":"Sample Message", 

     "destinationAddresses":["tel:8801812345678"] 

    }

Following are the Request parameters of Create Product.


| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |:-------------:| -----:| -----:|
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |


### Responses

Following is the sample of responses

    { 

        "statusCode":"S1000", 

        "requestId":"101307311109540017", 

        "statusDetail":"Request was successfully processed", 

        "destinationResponses":[{"statusCode":"S1000", 

        "timeStamp":"20130731110954", 

        "address":"tel: 8801812345677", 

        "statusDetail":"Request was successfully processed", 

        "messageId":"101307311109540017"}], 

        "version":"1.0" 

    }

Following are the Response parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |:-------------:| -----:| -----:|
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |


