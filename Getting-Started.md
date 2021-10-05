# Using postman

Our sample screenshots throughout this documentation are from using the API with postman.  If you are not familiar with postman you can [download it here](https://www.postman.com/)

All requests have the content-type of application/json

# Authenticating

To authenticate with the API you need a username and password.   These should be provided as part of your welcome pack / email.

The login call accepts the encoded username and password as part of the request body 

| Parameter | Description |
|--------------|-----------|
| EncodedUsername | The base64 encoded username |
| EncodedPassword      | The base64 encoded password  |



![Authentication Request ](https://mediaklik.blob.core.windows.net/doc-images/authentication%20with%20usernameandpassword.png)

Once authenticated you will get a response similar to 

![Authentication Response](https://mediaklik.blob.core.windows.net/doc-images/authentication%20response.png)

Note the token, this is used in subsequent calls to the API.
