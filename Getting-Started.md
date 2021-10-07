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

# Available Surveys

Only surveys which are within your organisation are available for export to get the list of the surveys you can use the exportablequestionnaires API call. 

This doesn't have any parameters as it will retrieve all surveys which are available.

You do need to set the bearer token (from the authentication response) in postman to validate the request, this is shown below.

![Setting the bearer token](https://mediaklik.blob.core.windows.net/doc-images/setting%20the%20bearer%20token.PNG)

Once set you can Send the request. 

The response returns the questionnaires available to export, it also returns information about data types available

![Available exports](https://mediaklik.blob.core.windows.net/doc-images/available%20qnrs.png)

```JSON
{
    "statusCode": 200,
    "data": {
        "questionnaires": [
            {
                "id": "565394b9-1bb3-4e3c-8fdd-2d3ce353b1ed",
                "description": " L,D,G,DF Sand Paper"
            },
            {
                "id": "35038c5d-2a37-46dd-8434-c21494d8a186",
                "description": "St Andres (L,D,G,F-P)"
            },
                     
            {
                "id": "5b83175b-bb94-43a7-a8c5-6b90634c346d",
                "description": "Salford-DEFRA Bin Survey"
            },
            {
                "id": "f16ae760-51d9-2dde-8db7-f24da009b01c",
                "description": "Winton Bin Survey"
            },
            {
                "id": "09601a28-e505-4f8c-85d0-41b8572ff45c",
                "description": "Westriding Staining May 2019"
            }
        ],
        "dataTypes": [
            {
                "description": "KBT All",
                "organisationId": "bf4f834a-7be7-44a5-af66-4f74bd17d184",
                "id": 6
            }
        ]
    }
}

```
### Returned Information

For every data request we return a status, along with the data.  In this case questionnaires and dataTypes. 

There are multiple questionnaire results returned with the id and description of the item.  The id will be used to retrieve the exported data. 

We also return the dataTypes, which describes the types of data which can be exported, in the case above it is KBT All, id 6.  The organisationId is also return, this can be used when exports span multiple questionnaires. 

# Exporting Data

To export the data you need to use the exportdata API call.  You need to supply a number of parameters.

| Parameter | Description |
|--------------|-----------|
| questionnaireId | The questionnaire id as returned by available questionnaires API call|
| organisationId| The Organisation Id returned by the Exportable questionnaire API values - used in conjunction with combined surveys  |
| exportType| 1 - csv, 2 - Excel,3 - CSVIteration , 4 - ExcelIteration  |
| dataTypeId| The questionnaire Id returned by the Exportable questionnaire API values  |
| startDate| Start Date in format DD/MM/YYYY |
| finishDate| Finish Date in format DD/MM/YYYY |

Please note a questionnaireid or organisationId has to be supplied for the export to execute successfully. 

| Export Type | Description |
|--------------|-----------|
| 1 - CSV | Export the data as CSV each iteration is on its own row |
| 2 - Excel | Export the data as an Excel spreadsheet each iteration is on its own row |
| 3 - CSV Iteration | Export the data as CSV each iteration is on its own row  |
| 4 - Excel Iternation| Export the data as an Excel spreadsheet each iteration is on its own row |

This is how is looks in postman.  

![Getting data through postman](https://mediaklik.blob.core.windows.net/doc-images/getting%20data.PNG)

When executed in postman you will get something similar to the screen shot below, please note we have removed some of the data to protect the innocent.

![Export Result](https://mediaklik.blob.core.windows.net/doc-images/response.PNG)

When this is executed the relevant file is downloaded.  Please note that when downloading using the excel option the file will not look correct. 