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