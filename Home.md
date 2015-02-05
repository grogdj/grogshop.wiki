Welcome to the grogshop wiki!

Here you can find information about the internals of the applications as well as the Rest Endpoints exposed to interact from external clients:

REST APIs:
* Endpoints exposed under /rest/
* auth/
  * register
  * login
  * logout

Example for registering a new user:

* URL: /rest/auth/register
* Method: POST
* Headers: 
  - Content-Type: application/x-www-form-urlencoded
* Form Parameters:     
  - email: (needs to be a well formatted email) example: myemail@mail.com
  - password: (needs to be greater than 6 characters) example: mypassword
* Expected Response: 200
* Error Messages: If you don't send the correct parameters you will get a 400 (Bad Request) response with the content saying which fields are invalid and why:
    [PARAMETER] [registerUser.arg0] [may not be empty][]
    [PARAMETER] [registerUser.arg0] [may not be null] []
    [PARAMETER] [registerUser.arg1] [may not be empty] []
    [PARAMETER] [registerUser.arg1] [may not be null] []

Example for User Login
* URL: /rest/auth/login
* Method: POST
* Headers: 
  - Content-Type: application/x-www-form-urlencoded
  - service_key: webkey:<email> example: webkey:myemail@mail.com
* Form Parameters:     
  - email (used for registration)
  - password 
* Response 200 with content
{
  "firstLogin" : true,
  "email" : "myemail@mail.com",
  "auth_token" : "27c2b320-53bc-485a-afca-3aed9b3a5ebd",
  "user_id" : 3,
  "service_key" : "webkey:myemail@mail.com"
}


  