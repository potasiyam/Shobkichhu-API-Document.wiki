# 1) Add discount or deal to a product

### Method
    PUT

### URI
    /products/{product_id}/deal
Alternatively you can also use product identifier.
     
    /products/identifier/{identifier}/deal

### Input 
    {
       "started_at":"2016-05-01",
       "ended_at":"2016-12-31",
       "description":"Stock clearance discount",
       "special_price":"2000"
    }

### Response
    {
        "message": "Deal added".
    }
