# Authentication

This is a technical documentation for all services available in `UserService`. It's dedicated for those who want to contribute to the project. For information on how to use the `Authentication API` please refer to <link to the API Documentation>

## getUsersInAppByEmail

This service retrieves all users in the given `App` that have the given `emails`. 

### Inputs
**appName**: (String) The name of app to search users in.
**emails**: (Array[String]) The emails of users to retrieve.

### Output
**Users**: (Array[Object]) List of all users in the given app with the given emails.