## OAuth Server (authservice)
authservice supports OAuth2 authentication and by default it's being used by all of the Serve framework microservices to authenticate requests.

Following grant types are supported:
* authorization_code
* refresh_token
* password

> Depends on _MySql, Vault, discoveryservice and configservice_

> Open `http://localhost:8090` in browser to verify authservice is running

> ![Serve - OAuth Server](https://raw.githubusercontent.com/GiteshDalal/serve/master/wiki/authservice/Serve%20-%20OAuth%20Server.png)

## Grant Types
### authorization_code (Recommended)

![grant_type:authorization_code](https://raw.githubusercontent.com/GiteshDalal/serve/master/wiki/authservice/authservice-grant_type(authorization_code).png)

1. Client sends request to authservice 
```
curl --location --request GET "http://localhost:8090/oauth/authorize?client_id=client_user&state=200&redirect_uri=http://localhost:1234/api&response_mode=query&response_type=code" \
  --data ""
```

2. authservice checks if user is logged in, if not then asks user to login else jumps to step 3
![Serve - Login](https://raw.githubusercontent.com/GiteshDalal/serve/master/wiki/authservice/Serve%20-%20Login.png)

3. User is shown the list of scopes/access rights that client is requesting authorization for. User is given the option to make changes to allowed scopes if needed
![Serve - Authorize](https://raw.githubusercontent.com/GiteshDalal/serve/master/wiki/authservice/Serve%20-%20Authorize.png)

4. authservice redirects with a code to the redirect_uri
![Serve - Login](https://raw.githubusercontent.com/GiteshDalal/serve/master/wiki/authservice/Serve%20-%20Login.png)

5. Client requests for access_token and refresh_token from authservice using the code from previous step
```
curl -u CLIENT_ID:PASSWORD --location --request POST "http://localhost:8090/oauth/token" \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data "grant_type=authorization_code&code=CODE_FROM_STEP_4&redirect_uri=http%3A//localhost%3A1234/api"
```

### refresh_token (Recommended)
1. Client uses access_token as Bearer in all requests to other microservices. If access_token expires, new one can be requested using refresh_token from authservice
```
curl -u CLIENT_ID:PASSWORD --location --request POST "http://localhost:8090/oauth/token" \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data "grant_type=refresh_token&refresh_token=REFRESH_TOKEN_GOES_HERE"
```

### password (Not Recommended)
![grant_type:password](https://raw.githubusercontent.com/GiteshDalal/serve/master/wiki/authservice/authservice-grant_type(password).png)
1. Client sends request to authservice with user credentials
```
curl -u CLIENT_ID:PASSWORD --location --request GET "http://localhost:8090/oauth/token_key" \
  --data "{
  \"username\" : \"user\",
  \"password\" : \"password\"
}"
```

## Error Pages
* Page not found
![404](https://raw.githubusercontent.com/GiteshDalal/serve/master/wiki/authservice/Serve%20-%20Page%20not%20found.png)
* Internal server error
![500](https://raw.githubusercontent.com/GiteshDalal/serve/master/wiki/authservice/Serve%20-%20Internal%20server%20error.png)
* OAuth related error
![OAuth error](https://raw.githubusercontent.com/GiteshDalal/serve/master/wiki/authservice/Serve%20-%20OAuth%20Error.png)
