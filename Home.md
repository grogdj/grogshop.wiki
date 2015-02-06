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

The following services are currently available in the application divided into public and private services: (if it doesn't include the public/ bit in the URL is private)

Public Services: 
* /public/clubs
  * /all (example for getting all the clubs using GET: http://grog-restprovider.rhcloud.com/grogshop-server/rest/public/clubs/all)
  * /{id}
* /public/interests
  * /all
* /public/items
  * /all
  * /club/{id}
  * /{id}
  * /{id}/image
* /public/users
  * /{id}/avatar
  * /{id}

Private Services: they require the service_key and auth_token (returned by /auth/login)
* /members
  * /join
  * /cancel
  * /club/{id}
  * /club/{id}/memberscount
  * /{id}
* /clubs
  * /new
  * /all
  * /byinterests
  * /{id}
* /comments
  * /new
  * /all
  * /club/{id}
  * /item/{id}
  * /{id}
  * /{id}/remove
* /interests
  * /new
  * /all
* /items
  * /new
  * /all
  * /club/{id}
  * /user/{id}
  * /{id}
  * /{id}/remove
  * /{id}/image/upload
  * /{id}/image
* /matchings
  * /item/{id}
  * /{id}
* /users
  * /{id}/avatar/upload
  * /{id}/avatar
  * /{id}/avatar/remove
  * /{id}/exist
  * /{id}
  * /new
  * /{id}/update
  * /{id}/interests
  * /{id}/interests/update



  