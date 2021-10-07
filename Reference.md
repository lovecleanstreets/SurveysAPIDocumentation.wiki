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

{"statusCode":200,"token":"eyJhbGci yZjA5My1kYjU0LTQ0OTgtNGI2Mi0wOGQ1NTgxZDBiMDUiLCJleHAiOiIxNjM0MTM1MjIwIiwibmJmIjoiMTYzMzUzMDQyMCJ9.vKYnhGm8nDCE6lQIsnpRSb5XfqodousfkO7ZiYl-UhM","parentWelcomeMessage":"","childWelcomeMessage":"Welcome to the Surveys system.  \r\n\r\nPlease use the web application and survey app to capture transect survey data, maintain all your performance measures, inform policy and decision making in order to improve the Quality of your Local Environment.\r\n","userId":"4282f093-db54-4498-4b62-08d5581d0b05","settings":{"mobile_setting_transectsubmittedcountenabled":"True","mobile_toolbar":"https://mediaklikstoragedev.blob.core.windows.net/content/surveys/branding/organisations/BF4F834A-7BE7-44A5-AF66-4F74BD17D184/images/toolbarbranding.png"}}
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
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJPcmdhbmlzYXRpb25JZCI6ImJmNGY4MzRhLTdiZTctNDRhNS1hZjY2LTRmNzRiZDE3ZDE4NCIsIlBhcmVudE9yZ2FuaXNhdGlvbklkIjoiIiwiT3JnYW5pc2F0aW9uTW9kZWxUeXBlIjoiS0JUIiwiUGFyZW50T3JnYW5pc2F0aW9uTW9kZWxUeXBlIjoiIiwiaHR0cDovL3NjaGVtYXMueG1sc29hcC5vcmcvd3MvMjAwNS8wNS9pZGVudGl0eS9jbGFpbXMvbmFtZWlkZW50aWZpZXIiOiI0MjgyZjA5My1kYjU0LTQ0OTgtNGI2Mi0wOGQ1NTgxZDBiMDUiLCJodHRwOi8vc2NoZW1hcy5taWNyb3NvZnQuY29tL3dzLzIwMDgvMDYvaWRlbnRpdHkvY2xhaW1zL3JvbGUiOiJFeHBvcnQgQVBJIiwiZXhwIjoiMTYzNDE5OTc2NCIsIm5iZiI6IjE2MzM1OTQ5NjQifQ.iszHmz1ldjRUPptDQjn1fi98PvXS9ek88P3nrFvE3qY' \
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

{"statusCode":200,"data":{"questionnaires":[{"id":"565394b9-1bb3-4e3c-8fdd-7d3ce353b1ed","description":" L,D,G,DF Paper"},{"id":"35038c5d-2a37-46dd-8436-c21494d8a186","description":"Barnet (L,D,G,F-P)"},{"id":"ec3dae18-1f6a-45eb-8028-8f4ca41d04a3","description":"Basildon DEFRA Bin Survey"},{"id":"1a2794d5-1b3e-4766-affa-09e4709480c2","description":"BenTest Survey with Multi sections Updated"},{"id":"40d2551c-8407-4ea4-942d-622ddea747cf","description":"BenTest Survey with PDFs"},{"id":"ffb13bd1-e32f-4a94-a51d-c0e814512bc3","description":"Braintree DEFRA Bin Survey"},{"id":"27ad7e45-645c-4548-a474-8f27f79d8519","description":"City Of London "},{"id":"52dd4c0a-4918-4704-a415-e161c5b96884","description":"City of Westminster"},{"id":"21cb0a5c-a855-4e5b-a50a-f996da9b8447","description":"DEFRA Bin Survey"},{"id":"b8a9f241-56e5-4b2a-96d6-08a2ff1a30bc","description":"Essex Survey"},{"id":"77700b5d-55eb-408f-bf53-5c74a76eb560","description":"Exeter-DEFRA Bin Survey"},{"id":"f9267d28-bcca-43df-ba1d-ecbedc325492","description":"Harlow"},{"id":"f2d2254c-4334-4d5f-b090-5e8719037500","description":"Harlow latest"},{"id":"7b4e27c6-3b02-449d-9706-b2647fe88b3d","description":"Harlow Q3"},{"id":"6c34610f-8643-42dd-9b6e-10f29482f7d1","description":"Heart of London BID "},{"id":"2dee4bc0-c99e-4536-8f8b-bf906fcd4489","description":"Islington "},{"id":"ba0abbaa-c0a5-41c1-9448-d0a1bc3bef46","description":"Islington - DEFRA Bin Survey"},{"id":"96e264e0-1a64-4899-92de-156a036a1b81","description":"LEQ Survey (L,D,G and W)"},{"id":"1fa5e72d-1d5f-421e-af14-39c40f3556fb","description":"LEQ Survey (L,D,G)"},{"id":"5d1a121b-7544-449d-bb09-c0a74aa721fb","description":"LEQ Survey (L,D,G, and DF 4)"},{"id":"5279110f-a006-4d35-9f59-adfd68fa3feb","description":"LEQ Survey (L,D,G, F-Pand DF 4)"},{"id":"14650537-9487-4765-bb3e-8c5fc79db062","description":"LEQ Survey (L,D,G,F-P and DF)"},{"id":"81f57891-9eab-4031-a9b4-f59a7a07b4cb","description":"LEQ Survey (L,D,G,F-P)"},{"id":"ccf5ae62-6a17-455e-81b6-308884077ecd","description":"LEQ Survey (L,D,G,F-P,FT,WO)"},{"id":"57047707-1780-420e-b9b5-1a0a11b70ddb","description":"LEQ Survey (L,D,G,F-P,S,LBF)"},{"id":"593b8f54-5378-448d-93ae-a55a1ef0ca41","description":"LEQ Survey (L,D,G,FP,S,W,FT)"},{"id":"6a4e2524-94e0-4a32-a2c3-0899a1ddfd17","description":"LEQ Survey (L,D,G,F-P,W) DF grade"},{"id":"b0cee18b-78fb-437d-9ae7-3ea8328c624b","description":"LEQ Survey (L,D,W)"},{"id":"02c7e3d9-1632-4414-af20-7315c1345146","description":"Liverpool DEFRA Bin Survey"},{"id":"aab04880-3c24-47e4-a302-08eb53b10b5f","description":"London Borough of Camden"},{"id":"98afcbfc-fe82-42c7-9222-613a1e87bce2","description":"Manchester 2019"},{"id":"8ca912c7-adbd-49e6-b184-c55979fb0eed","description":"Manchester Airport Survey"},{"id":"73624e59-270c-4c91-afa6-8afb7a282bb1","description":"Newcastle Under Lyme DEFRA Bin Survey"},{"id":"b8f01310-8436-446d-8745-92097309e117","description":"Newcastle Upon Tyne DEFRA Bin Survey"},{"id":"67eddaf1-a888-4329-a39b-65c49c440f58","description":"New-clone-of-Barnet (L,D,G,F-P)"},{"id":"4b8f8f87-1e3b-4f97-970c-5485aa89fd72","description":"New-clone-of-Braintree DEFRA Bin Survey"},{"id":"30d4e755-a907-492d-b9eb-9692dee3a49a","description":"New-clone-of-LEQ Survey (L,D,G)"},{"id":"ccdc4b14-ede6-4b30-8093-28325a9e201f","description":"New-clone-of-Redbridge "},{"id":"b1da6b3f-b253-486b-b85a-990069853a23","description":"Newham DEFRA Bin Survey"},{"id":"58c5e576-5659-4d09-a1fe-012460046e21","description":"NW leicestershire DEFRA Bin Survey"},{"id":"f70ead0b-3043-4165-a6b7-6fd29d2c2239","description":"Redbridge "},{"id":"12222cbb-3384-408b-88fe-2af6d3e4fa9b","description":"Redbridge April 2019 - North"},{"id":"d04820ea-3685-4b30-bb1f-68ddfcb720ff","description":"Redbridge July 2019"},{"id":"df4ff58e-9e58-4fdb-a6c0-6912e51b60e3","description":"Redbridge July 2019 V2"},{"id":"31132aa8-c199-4048-af62-a181277172e0","description":"Redbridge July 2019 V3"},{"id":"798b90b3-c191-4757-824a-d0e044686a49","description":"Redbridge July 2019 V4"},{"id":"a00ab68c-0fd1-45d0-a58f-10cd05e68414","description":"Reigate and Banstead DEFRA Bin Survey"},{"id":"8625f6b5-c86b-472b-b6c0-218791c7fa5d","description":"Smoking behaviour"},{"id":"dad60532-ab46-4ced-bfac-c93d58f7838e","description":"Stratford Upon Avon DEFRA Bin Survey"},{"id":"87e212b6-218a-45c5-b26e-2a5f8b3561f9","description":"Test Waste"},{"id":"c1c799fd-ddd8-40fb-bd4f-49511ea13100","description":"TestAT1SurveyBuild"},{"id":"5abf8c08-e5ae-4bce-96dd-6f9922ea69ac","description":"TestAT1SurveyClone"},{"id":"5bd6b1d6-080d-4484-b32b-438ab9323d27","description":"Thurrock 2019/20"},{"id":"a4871be1-28b2-407b-aa90-61ae9724244e","description":"Thurrock Test Survey"},{"id":"529bb139-002b-4f67-a733-a2a8b804b7ff","description":"Trafford 2"},{"id":"cb288aa7-ef05-423c-af91-628510d9dd3d","description":"Trafford 2019/20"},{"id":"5b83175b-bb94-43a7-a8b5-6b90634c346d","description":"Trafford -DEFRA Bin Survey"},{"id":"f16ae760-51d9-4dde-8db7-f24da009b01c","description":"Wakefield DEFRA Bin Survey"},{"id":"09601a28-e501-4f8c-85d0-41b8572ff45c","description":"Westminster Staining May 2019"}],"dataTypes":[{"description":"KBT All","organisationId":"bf4f834a-7be7-44a5-af66-4f74bd17d184","id":6}]}}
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

curl --location --request GET 'https://bbits-surveys-development.azurewebsites.net/api/Request/exportdata?questionnaireId=dad60532-ab46-4ced-bfac-c93d58f7838e&exportType=1&dataTypeId=6&startDate=01%2F01%2F2019&finishData=01%2F01%2F2021'\''&Organisationid=bf4f834a-7be7-44a5-af66-4f74bd17d184' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJPcmdhbmlzYXRpb25JZCI6ImJmN vMDYvaWRlbnRpdHkvY2xhaW1zL3JvbGUiOiJFeHBvcnQgQVBJIiwiZXhwIjoiMTYzNDE5OTc2NCIsIm5iZiI6IjE2MzM1OTQ5NjQifQ.iszHmz1ldjRUPptDQjn1fi98PvXS9ek88P3nrFvE3qY' \

```

### Response
```
We would run out of internet if we posted the reponse ;)

```