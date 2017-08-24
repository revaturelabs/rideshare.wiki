**Authentication Flow**

![](https://camo.githubusercontent.com/3041b18e436a13c44eb895fe8e16ee9a306390e4/68747470733a2f2f612e736c61636b2d656467652e636f6d2f62666162612f696d672f6170692f736c61636b5f6f617574685f666c6f775f6469616772616d4032782e706e67)

The Slack OAuth2 Authentication flow is configured using Spring Security OAuth2 and Spring Boot:

A user reaches the application's landing page and clicks the Sign in with Slack button.
User is redirected to https://slack.com/oauth/authorize where they must approve our application's access to Slack.
User is sent to a specified redirect URL with an authorization code.
The application server sends a request to https://slack.com/api/oauth.access with the authorization code and receives a response containing an access token.
The server sends a request to https://slack.com/api/users.identity with the access token obtained from Slack and receives the identity of the user from Slack.
An authentication object is generated using the user's identity obtained from Slack. The authenticated principal is set as the user's Slack Id by a custom RidesharePrincipalExtractor. The RideshareAuthoritiesExtractor determines the user's roles by obtaining them from the database for returning users or using the default USER role for newcomers.
After a user has been authenticated, a JSON web token containing the account information and identity of the user is created and signed then sent to the client application.

**Authorization**

Which API resources a user can access is determined by the roles that user has. Currently, the only available roles are USER and ADMIN. All users are granted the USER role unless they have been banned from the application by an administrator. Administrators are additionally granted the ADMIN role. Banned users have no roles. Access permissions are specified for all API resource URIs in WebSecurityConfig.java.

In the client application, the views that are available via UI-Router are set when the AngularJS application loads. If there is no authenticated user, only the states for the login and error pages are registered. When there is an authenticated user, the roles of that user are retrieved from the JSON web token containing the user's identity and only the states that should be visible for those roles are registered. Since this all happens client-side, a malicious user can alter this behavior if they modify the client application code or alter the payload of the identity token, but even then they won't be able to access the data that would otherwise be displayed in the views they should not be seeing, so they will end up with empty page sections where information would usually be rendered.