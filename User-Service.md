# User Service

This is a technical documentation for all services available in `UserService`. It's dedicated for those who want to contribute to the project. For information on how to use the `Authentication API` please refer to <link to the API Documentation>. Please note that all services would return a Promise object and the given types for their outputs is the type of resolved data.

<a name="getUsersInAppByEmail">

## getUsersInAppByEmail

This service retrieves all users in the given `App` that have the given `emails`. 

### Inputs

**appName**: (String) The name of app to search users in.

**emails**: (Array[String]) The emails of users to retrieve.

### Output
**Users**: (Array[Object]) List of all users in the given app with the given emails.

</a>

<a name="getUserInAppByEmail">

## getUserInAppByEmail

This service is similar to [getUsersInAppByEmail](#getUsersInAppByEmail) but would retrieve only one user. You can pass only one email to this service.

### Inputs

**appName**: (String) The name of the app to search in.

**email**: (String) The email of the user to search.

### Output

**User**: (Object) The found user. If there is no such user, it returns `null`.

</a> 

## existEmail

This service checks whether there is another user with the given `email` in the given `app` or not. It also determines this user is verified or not. This service uses [getUserInAppByEmail](#getUserInAppByEmail) service.

### Inputs

**appName**: (String) The name of the app to search for user in it.

**email**: (String) User's email to find it in the given app.

### Output

This service returns an object with this structure: 

        { repetitive: Boolean,
          Verified: Boolean }