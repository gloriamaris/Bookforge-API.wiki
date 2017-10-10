### Authorization 
Adazing moonpixlar API uses a token-based authentication which works similar to OAuth authentication framework. Then authentication requires client credentials grant, such as the consumer name, consumer key, consumer secret, etc. The consumer must have this already set up in their application to generate the access tokens for every successful authorization.

### Endpoints 
**1. Log In – POST /authorization**  
Log In using valid user credentials. 

**Request Header**
* Content-type:application/json 
* Valid consumer keys (Key and Secret) 

**Parameters**
* email - the user's email address 
* password - the user's password 

**Response** 

If the user's credentials is recognized along with the consumer key and secret, the user info will be returned. 

 
    {
	    "data": {
		    "id": 13,
		    "username": "sample_username",
		    "email": "sample@email.com",
		    "subscription_id": 1,
		    "created_at": "2017-10-06 04:31:44",
		    "updated_at": "2017-10-06 04:31:44",
		    "first_name": "firstname",
		    "last_name": "lastname"
	    },
    } 

**2. Sign Up – POST /users**  
Signs up the user with valid consumer key and secret 

**Request Header**
* Content-type: application/json 
* Valid consumer keys (key and secret)

**Parameters**
* username - username of the user
* first name - first name of the user 
* last name - last name of the user 
* email - email address of the user 
* password - password of the user 

**Response** 
After a successful sign up, the user will be redirected to login and will return the same response.

    {
	    "data": {
		    "id": 13,
		    "username": "sample_username",
		    "email": "sample@email.com",
		    "subscription_id": 1,
		    "created_at": "2017-10-06 04:31:44",
		    "updated_at": "2017-10-06 04:31:44",
		    "first_name": "mingming",
		    "last_name": "animals"
	    }
    } 