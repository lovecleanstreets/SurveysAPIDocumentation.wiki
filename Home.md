# Welcome to the Survey API Documentation wiki!

This will guide you through the process of getting started with the API, with examples using postman. 

## Use Cases for the API

## Authentication

You will be provided with authentication credentials for the API for both test and live systems.  If you don't have this information please contact support.   The authentication uses JWT, we will dig further into this later.

### Who can use the API?

## API Calls Available

The API supports 3 calls, login, exportablequestionnaires and exportdata.  These allow the user to authenticate, get a list of questionnaires which can be exported and 

| Call          | Description |
|--------------|-----------|
| login | Authenticate a username / password |
| exportablequestionnaires | Get a list of questionnaires which you can export data for |
| exportdata| Export a specific questionnaire data  |

## Swagger

For testing purposes we have a swagger end point available.  This allows you to try the functionality in a browser, before you implement it within you integration.  To view the swagger endpoint just add swagger to the base website url, for example [bbitssurveys.com/swagger](https://www.bbitssurveys.com/swagger)
