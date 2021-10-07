# Reference 

## Login Details  JSON
``` 
DTOUserLoginCredentials {
      EncodedUsername	string  
      EncodedPassword	string  
}
```

## Exportable Questionnaires  JSON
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

HTTP Request

POST https://bbits-surveys-development.azurewebsites.net/api/Request/login HTTP/1.1
Content-Type: application/json
Host: bbits-surveys-development.azurewebsites.net
Content-Length: 103

{
    "EncodedUsername": "dsfsdfsdfsdf",
    "EncodedPassword": "RmVfI="
}

Curl

curl --location --request POST 'https://bbits-surveys-development.azurewebsites.net/api/Request/login' \
--header 'Content-Type: application/json' \
--data-raw '{
    "EncodedUsername": "cGf==",
    "EncodedPassword": "RmesI="
}'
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

{"statusCode":200,"token":"eyJhbGci yZjA5My1kYjU0LTQ0OTgtNGI2Q1NTgxZDBiMDUiLCJleHAiOiIxNjM0MTM1MjIwIiwibmJmIjoiMTYzMzUzMDQyMCJ9.vKYnhGm8nDCE6lQIsnpRSb5XfqodousfkO7ZiYl-UhM","parentWelcomeMessage":"","childWelcomeMessage":"Welcome to the Surveys system.  \r\n\r\nPlease use the web application and survey app to capture transect survey data, maintain all your performance measures, inform policy and decision making in order to improve the Quality of your Local Environment.\r\n","userId":"81d0b05","settings":{"mobile_setting_transectsubmittedcountenabled":"True","mobile_toolbar":"https://mediaklikstoragedev.blob.core.windows.net/content/surveys/branding/organisations/BF4F834A-7BE7-44A5-AF66-4F74BD17D184/images/toolbarbranding.png"}}
``` 

## Get Exportable Questionnaires 

### Request
```
HTTP Request

GET https://bbits-surveys-development.azurewebsites.net/api/Request/exportablequestionnaires HTTP/1.1
Content-Type: application/json
Host: bbits-surveys-development.azurewebsites.net
Content-Length: 0
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJPcmdhbmlzYXRpb25JZCI6ImJmNGY4MzRhLTdiZTctNDRhNS1hZjY2LTRmNzRiZDE3ZDE4NCIsIlBhcmVudE9yZ2FuaXNhdGlvbklkIjoiIiwiT3JnYW5pc2F0aW9uTW9kZWxUedHRwOi8vc2NoZW1hcy5taWNyb3NvZnQuY29tL3dzLzIwMDgvMDYvaWRlbnRpdHkvY2xhaW1zL3JvbGUiOiJFeHBvcnQgQVBJIiwiZXhwIjoiMTYzNDE5OTYyMCIsIm5iZiI6IjE2MzM1OTQ4MjAifQ.jrt80bmV_nRQmA5Gh-4W8yuL4dhehVR1yQH3u26iedY


Curl

curl --location --request GET 'https://bbits-surveys-development.azurewebsites.net/api/Request/exportablequestionnaires' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJPcmdhbmlzYXRpb25JZCI6ImJmNGY4MzRhLTdiZTctNDRhNS1hZjY2LTRmNzRiZDE3ZDE4NCIsIlBhcmVudE9yZ2FuaXNhdGlvbklkIjoiIiwiT3JnYW5pc2F0aW9uTgyZjA5My1kYjU0LTQ0OTgtNGI2Mi0wOGQ1NTgxZDBiMDUiLCJodHRwOi8vc2NoZW1hcy5taWNyb3NvZnQuY29tL3dzLzIwMDgvMDYvaWRlbnRpdHkvY2xhaW1zL3JvbGUiOiJFeHBvcnQgQVBJIiwiZXhwIjoiMTYzNDE5OTc2NCIsIm5iZiI6IjE2MzM1OTQ5NjQifQ.iszHmz1ldjRUPptDQjn1fi98PvXS9ek88P3nrFvE3qY' \
--header 'Cookie: ARRAffinity=e10087d3e675b04953ca90ec625ef9eaf2821054a77b12157fcf747a9d8f389f; ARRAffinitySameSite=e10087d3e675b04953ca90ec625ef9eaf2821054a77b12157fcf747a9d8f389f'
```
### Response

```
HTTP/1.1 200 OK
Cache-Control: no-cache
Pragma: no-cache
Content-Length: 5220
Content-Type: application/json; charset=utf-8
Vary: Accept-Encoding
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
X-XSS-Protection: 1; mode=block
X-Frame-Options: DENY
Content-Security-Policy: default-src 'self' maps.googleapis.com/maps/api/geocode/ maxcdn.bootstrapcdn.com/bootswatch/ fonts.gstatic.com/;script-src 'self' use.fontawesome.com/releases/v5.0.2/js/ maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/ ajax.googleapis.com/ajax/libs/jquery/3.1.1/ code.jquery.com/ui/1.12.1/ cdnjs.cloudflare.com/ajax/libs/toastr.js/2.1.4/ cdnjs.cloudflare.com/ajax/libs/Chart.js/2.7.1/ cdnjs.cloudflare.com/ajax/libs/moment.js/2.21.0/ cdnjs.cloudflare.com/ajax/libs/knockout/3.4.2/ requirejs.org/docs/release/2.3.6/minified/ www.gstatic.com/charts/ maps.googleapis.com/ chart.apis.google.com/ 'unsafe-eval' 'unsafe-inline';style-src 'self' cdnjs.cloudflare.com/ajax/libs/toastr.js/2.1.4/ code.jquery.com/ui/1.12.1/themes/base/ maxcdn.bootstrapcdn.com/bootswatch/3.3.7/superhero/ code.jquery.com/ maps.gstatic.com/ www.gstatic.com/charts/46.2/css/core/ www.gstatic.com/charts/46.2/css/util/ www.gstatic.com/charts/46.2/css/table/ fonts.googleapis.com/ chart.apis.google.com/ 'unsafe-inline';img-src 'self' data: bbitssurveylive.blob.core.windows.net/ mediaklikstoragedev.blob.core.windows.net/ maps.gstatic.com/ maps.googleapis.com/ code.jquery.com/ui/1.12.1/themes/base/images/ chart.apis.google.com/
Set-Cookie: ARRAffinity=e10087d3e675b04953ca90ec625ef9eaf2821054a77b12157fcf747a9d8f389f;Path=/;HttpOnly;Secure;Domain=bbits-surveys-development.azurewebsites.net
Set-Cookie: ARRAffinitySameSite=e10087d3e675b04953ca90ec625ef9eaf2821054a77b12157fcf747a9d8f389f;Path=/;HttpOnly;SameSite=None;Secure;Domain=bbits-surveys-development.azurewebsites.net
Date: Thu, 07 Oct 2021 08:21:15 GMT

{"statusCode":200,"data":{"questionnaires":[{"id":"565354b9-1bb3-4e3c-8fdd-7d3ce653b1fd","description":" L,D,G,DF Paper"}],"dataTypes":[{"description":"KBT All","organisationId":"bff4f834a-7be7-44a5-af66-4f74bd17d184","id":6}]}}
```

## Exporting Data

### Request
```
HTTP

GET /api/Request/exportdata?questionnaireId=dad60532-ab46-4ced-bfac-c93d58f7838e&exportType=1&dataTypeId=6&startDate=01%2F01%2F2019&finishData=01%2F01%2F2021'&Organisationid=bf4f834a-7be7-44a5-af66-4f74bd17d184 HTTP/1.1
Host: bbits-surveys-development.azurewebsites.net
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJPcmdhbmlzYXRpb25JZCI6ImJmNGY4MzRhLTdiZTctNDR2NoZW1hcy5taWNyb3NvZnQuY29tL3dzLzIwMDgvMDYvaWRlbnRpdHkvY2xhaW1zL3JvbGUiOiJFeHBvcnQgQVBJIiwiZXhwIjoiMTYzNDE5OTc2NCIsIm5iZiI6IjE2MzM1OTQ5NjQifQ.iszHmz1ldjRUPptDQjn1fi98PvXS9ek88P3nrFvE3qY
Cookie: ARRAffinity=e10087d3e675b04953ca90ec625ef9eaf2821054a77b12157fcf747a9d8f389f; 

Curl

curl --location --request GET 'https://bbits-surveys-development.azurewebsites.net/api/Request/exportdata?questionnaireId=dad60232-ab46-4ded-bfac-c93d58f7838e&exportType=1&dataTypeId=6&startDate=01%2F01%2F2019&finishData=01%2F01%2F2021'\''&Organisationid=bf4f834a-7be7-44a5-af66-4f74bd17d184' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJPcmdhbmlzYXRpb25JZCI6ImJmN vMDYvaWRlbnRpdHkvY2xhaW1zLHBvcnQgQVBJIiwiZXhwIjoiMTYzNDE5OTc2NCIsIm5iZiI6IjE2MzM1OTQ5NjQifQ.iszHmz1ldjRUPptDQjn1fi98PvXS9ek88P3nrFvE3qY' \

```

### Response
```
We would run out of internet if we posted the response ;)

```