# Product API
## 1) Create New Product
This is used to create a new product to shobkichu.com using a HTTP based API. You can also upload a product from your website to shobkichhu.com

### Method
    POST

### URI
    /products

### Sample Request
Following is a sample request of Create product.


    {
        "name"				:	"Apple iPhone 6 - Unlocked (Gold) ,16GB"",

         "description"		:	"A4.7-inch (diagonal) LED-backlit widescreen Multi-Touch display with IPS technology
								New 8-megapixel iSight camera with 1.5µ pixels
								A8 chip with 64-bit architecture. M8 motion coprocessor
								1080p HD video recording (30 fps or 60 fps)
								Unlocked cell phones are compatible with GSM carriers like AT&T and T-Mobile as well as with GSM SIM cards (e.g. H20 and select prepaid carriers). Unlocked cell phones will not work with CDMA Carriers like Sprint, Verizon, Boost or Virgin.",

 		"price"				:	44720,

 		"quantity"			:	7,

 		"weight"			:	300,

 		"weight_unit"		:	"GM",

 		"colors"			:	[1,2,3],

 		"sizes"				:	[1,2,3],

 		"locations"			:	[1,2,3],

 		"categories"		:	[1,2,3],

 		"images""			:	["http://ecx.images-amazon.com/images/I/618opfUobFL._SL1024_.jpg"
 								,"http://ecx.images-amazon.com/images/I/61jg6Pe854L._SL1024_.jpg"],

 		"condition_type"	:	"new",

 		"site_id""			:	1,

 		"brand"				:	1,
 		"product_url"		        :	"https://chorki.com",
	}

Following are the Request parameters of Create Product.


| Parameter Name        | Description           | Type  | Mandatory / Optional        | Options        |
| ------------- |-------------| :-----: | -----:|:-----|
| name      | Name of the product | String | Mandatory | N/A |
| description      | Description of the product | String | Mandatory | N/A |
| price      | Product Price in bdt | double | Mandatory | N/A |
| discount      | Discount Amount bdt | double | Optional | N/A |
| list_price      | Real Price (without discount) | double | Optional | N/A |
| quantity      | Available stock | int | Optional | N/A |
| min_order_quantity      | Minimum quantity of order | int | Optional | N/A |
| weight      | Weight of the product with packaging | int | Optional | N/A |
| weight_unit      | Unit of the weight | string | Optional | GM,KG,LB,OZ |
| dimension      | dimension of the product with packaging | string | optional | N/A |
| dimension_unit      | Unit of the dimension | string | optional | MM,CM,IN,FT,M |
| colors      | Color's id of shobkichhu.com, color ids' are available at color api | array of integers | Optional | N/A |
| sizes      | size's id of shobkichhu.com, sizes ids' are available at size api | array of integers | Optional | N/A |
| locations      | locations id of shobkichhu.com, locations ids' are available at locations api | array of integers | Mandatory | N/A |
| category      | id of category of shobkichhu.com, ids' are available at category api | integer | Mandatory | N/A |
| images      | Image url of products | array of strings | Mandatory | upto 4 images |
| condition_type      | Product Conditions | string | Mandatory | new,refurbished,used,mint |
| brand      | id of brand from shobkichhu.com. Brands lists are available at Brand API | String | Optional | N/A |
| sku      | SKU of the product | array of strings | Optional | N/A |
| isbn      | ISBN no for book if available | array of strings | Optional | N/A |
| product_url      | Url of the product, where it will land when customer click on buy button | String | Optional | N/A |
| site_id      | Your website id, retrive the site id from admin.shobkichhu.com admin-debug.shobkichhu.com for development | int | Mandatory | N/A |

### Responses

Following is the sample of responses

    { 

        "message":"product created successfully"

    }

Following are the Response parameters of Send service.

| Parameter Name        | Description           | Type  |
| ------------- |:-------------:| -----:|
| message      | status message of response | String |

# 2) Update Product
This is used to update any product of shobkichu.com you own using a HTTP based API. 

### Method
    POST
### URI
    /product/update/{product_ID}

### Sample Request
Following is a sample request of update product.

    {
     
        "product_ID" : 12
        "stock"      : 32

    }

Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |

### Sample Response
Following is a sample request of update product.

    {
     
        "product_ID" : 12
        "stock"      : 32

    }

Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |


# 3) Delete Product
This is used to delete any product of shobkichu.com you own using a HTTP based API. 

### Method
    POST
### URI
    /product/update/{product_ID}

### Sample Request
Following is a sample request of update product.

    {
     
        "product_ID" : 12
        "stock"      : 32

    }

Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |

### Sample Response
Following is a sample request of update product.

    {
     
        "product_ID" : 12
        "stock"      : 32

    }

Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |
| applicationId      | Application ID as given when provisioned | String | Mandatory |

# 4) Publish Product
This is used to update any product of shobkichu.com you own using a HTTP based API. 

### Method
    POST
### URI
    /product/publish/{product_ID}

### Sample Request
Following is a sample request of update product.

    {
     
        "product_ID" : 12

    }

Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|
| applicationId      | Application ID as given when provisioned | String | Mandatory |


### Sample Response
Following is a sample request of update product.

    {
     
        "status" : 12

    }

Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  |
| ------------- |-------------| -----:|
| applicationId      | Application ID as given when provisioned | String |

# 4) Unpublish Product
This is used to update any product of shobkichu.com you own using a HTTP based API. 

### Method
    POST
### URI
    /product/unpublish/{product_ID}

### Sample Request
Following is a sample request of unpublish product.

    {
     
        "product_ID" : 12

    }

Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|
| applicationId      | Application ID as given when provisioned | String | Mandatory |


### Sample Response
Following is a sample request of update product.

    {
     
        "status" : 12

    }

Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  |
| ------------- |-------------| -----:|
| applicationId      | Application ID as given when provisioned | String |

# 5) Get All products
This is used to get all products of shobkichu.com you own using REST API. 

### Method
    GET
### URI
    /sites/{site_ID}/products

Following are the Input parameters of get all products.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|
| site_ID      | Your website ID | int | Mandatory |


###  Response
All product as json Object

Following are the Input parameters of Send service.

| Parameter Name        | Description           | Type  | Mandatory / Optional        | Options        |
| ------------- |-------------| :-----: | -----:|:-----|
| name      | Name of the product | String | Mandatory | N/A |
| description      | Description of the product | String | Mandatory | N/A |
| price      | Product Price in bdt | double | Mandatory | N/A |
| discount      | Discount Amount bdt | double | Optional | N/A |
| list_price      | Real Price (without discount) | double | Optional | N/A |
| quantity      | Available stock | int | Optional | N/A |
| min_order_quantity      | Minimum quantity of order | int | Optional | N/A |
| weight      | Weight of the product with packaging | int | Optional | N/A |
| weight_unit      | Unit of the weight | string | Optional | GM,KG,LB,OZ |
| dimension      | dimension of the product with packaging | string | optional | N/A |
| dimension_unit      | Unit of the dimension | string | optional | MM,CM,IN,FT,M |
| colors      | Color's id of shobkichhu.com, color ids' are available at color api | array of integers | Optional | N/A |
| sizes      | size's id of shobkichhu.com, sizes ids' are available at size api | array of integers | Optional | N/A |
| locations      | locations id of shobkichhu.com, locations ids' are available at locations api | array of integers | Mandatory | N/A |
| category      | id of category of shobkichhu.com, ids' are available at category api | integer | Mandatory | N/A |
| images      | Image url of products | array of strings | Mandatory | upto 4 images |
| condition_type      | Product Conditions | string | Mandatory | new,refurbished,used,mint |
| brand      | id of brand from shobkichhu.com. Brands lists are available at Brand API | String | Optional | N/A |
| sku      | SKU of the product | array of strings | Optional | N/A |
| isbn      | ISBN no for book if available | array of strings | Optional | N/A |
| product_url      | Url of the product, where it will land when customer click on buy button | String | Optional | N/A |
| site_id      | Your website id, retrive the site id from admin.shobkichhu.com admin-debug.shobkichhu.com for development | int | Mandatory | N/A |


# 5) Get product
This is used to get all products of shobkichu.com you own using REST API. 

### Method
    GET
### URI
    /sites/{site_ID}/products/{product_ID}

Following are the Input parameters of get all products.

| Parameter Name        | Description           | Type  | Mandatory / Optional        |
| ------------- |-------------| -----:| -----:|
| site_ID      | Your website ID | int | Mandatory |
| product_ID      | Your desired product id | int | Mandatory |


###  Response
single Product as json Object
