# 1) Get all category

### Method
    GET

### URI
    /categories/products

### Input 
    N/A

### Response
All category list as json Object

# 1) Get category child

### Method
    GET

### URI
    /categories/products/{category_ID}

### Input 

| Parameter Name        | Description           | Type  | Mandatory / Optional        | Options        |
| ------------- |-------------| :-----: | -----:|:-----|
| category_ID      | id of the category | int | Mandatory | N/A |

### Response

List of the child categories