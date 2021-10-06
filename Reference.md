# Reference JSON classes

## Login Details
``` 
DTOUserLoginCredentials {
      EncodedUsername	string  
      EncodedPassword	string  
}
```

## Exportable Questionnaires 
``` 
{
    "statusCode": 200,
    "data": {
        "questionnaires": [           
            {
                "id":  string questionnaire id
                "description": string questionnaire description
            }
        ],
        "dataTypes": [
            {
                "description": string export description
                "organisationId": string organisation id
                "id": 6  int data export id
            }
        ]
    }
}

``` 

# Sample Request and Reponses

## Authenticating 
### Request
``` 
POST https://bbits-surveys-development.azurewebsites.net/api/Request/login HTTP/1.1
Content-Type: application/json
Host: bbits-surveys-development.azurewebsites.net
Content-Length: 103

{
    "EncodedUsername": "dsfsdfsdfsdf",
    "EncodedPassword": "RmVfI="
}
``` 
### Response
``` 
HTTP/1.1 200 OK
Cache-Control: no-cache
Pragma: no-cache
Content-Length: 1095
Content-Type: application/json; charset=utf-8
Expires: Thu, 01 Jan 1970 00:00:00 GMT
Vary: Accept-Encoding

X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
X-XSS-Protection: 1; mode=block
X-Frame-Options: DENY
Date: Wed, 06 Oct 2021 14:27:00 GMT

{"statusCode":200,"token":"eyJhbGci yZjA5My1kYjU0LTQ0OTgtNGI2Mi0wOGQ1NTgxZDBiMDUiLCJleHAiOiIxNjM0MTM1MjIwIiwibmJmIjoiMTYzMzUzMDQyMCJ9.vKYnhGm8nDCE6lQIsnpRSb5XfqodousfkO7ZiYl-UhM","parentWelcomeMessage":"","childWelcomeMessage":"Welcome to the Surveys system.  \r\n\r\nPlease use the web application and survey app to capture transect survey data, maintain all your performance measures, inform policy and decision making in order to improve the Quality of your Local Environment.\r\n","userId":"4282f093-db54-4498-4b62-08d5581d0b05","settings":{"mobile_setting_transectsubmittedcountenabled":"True","mobile_toolbar":"https://mediaklikstoragedev.blob.core.windows.net/content/surveys/branding/organisations/BF4F834A-7BE7-44A5-AF66-4F74BD17D184/images/toolbarbranding.png"}}
``` 

## Get Exportable Questionnaires 