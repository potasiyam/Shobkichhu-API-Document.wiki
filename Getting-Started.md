# Getting Started
To get started with ShobKichhu you will need to login with your phone number and password which is provided from ShobKichu. If you do not have the credentials you can request for your account by sending an email with your details to tanbin.siyam@chorki.com.

ShobKichhu works with JSON Web Token (JWT) based authentication. After a successful login with your phone number and passowrd you will be provided with a token which is a JSON Web Token, which you have to use as 'Authorization' header for the next API call that requires authentication. The 'Authorization' header will be like following-

    Authorization : Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImlzcyI6I...

Here `eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImlzcyI6I...` will be your token.

This token will be regenerated with every request you make to shobKichhu that requires authentication. The response header will contain the newly generated token, that will be used for next request.

## Auth API

### Login
To login to ShobKichhu it requires your phone number and password. The request method is post and the format will be form-data.
#### Method
    POST
#### URI
    auth/login

#### Sample Request
Following is a sample request with form-data to login.

        "phone"         : 017XXXXXXXX
        "password"      : XXXXXXXX

### Logout
To logout you need to destroy your token.