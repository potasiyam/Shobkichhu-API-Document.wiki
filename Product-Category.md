# 1) Get all category

### Method
    GET

### URI
     /categories/parent

### Input 
    N/A

### Response

All parentcategory as json Object

# 2) Get all category

### Method
    GET

### URI
     /categories/{parentId}

### Input 
    N/A

| Parameter Name        | Description           | Type  |
| ------------- |:-------------:| -----:|
| message      | status message of response | String |
| parentId      | Category Id of parent | int |

### Response

All child category as json Object