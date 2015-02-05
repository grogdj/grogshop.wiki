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
  - email (needs to be a well formatted email)
  - password (needs to be greater than 6 characters
* Expected Response: 200
* If you don't send the correct parameters you will get a 400 (Bad Request) response with the content saying which fields are invalid and why:
    [PARAMETER]
    [registerUser.arg0]
    [may not be empty]
    []

    [PARAMETER]
    [registerUser.arg0]
    [may not be null]
    []

    [PARAMETER]
    [registerUser.arg1]
    [may not be empty]
    []

    [PARAMETER]
    [registerUser.arg1]
    [may not be null]
    []





* users/
* items/
* clubs/
  