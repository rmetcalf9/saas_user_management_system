# Refresh Token

Note: Created on 4 Dec 2026 when the process was refactored to make the tokens more secure.


This file explains how refresh tokens work.

I have two versions:
X-Refresh-Request-Version=1 (or header missing from refresh request)
X-Refresh-Request-Version=2

Version 1 is the original method. This is insecure because the refresh token is in javascript code.
Version 2 is the latest where we use cookies for the message.

Rather than a clean break I need to support both versions becasue the mobile apps do not handle cookies and need
special handlers to wrap cookies in requests.
Each tenant has a config option:
refresh_method_0: enabled/warn_on_no_cookie/disabled
This allows me to migrate the phone apps and make sure I get the cookies before switching.

(If refresh_method_0 is missing in the tenant on the database it is defaulted to enabled. 
When new records are created it is defaulted to disabled. Once I am happy with migration it
will be permenantly disabled and removed from the code reuslting in X-Refresh-Request-Version=1 (or missing)
always failing)


JWT tokens are short lived and end up in javascript in client applications.
Refresh tokens are long lived and represent a pass. From 2026 onwards we keep these out of javascript memory for security.

Whenever a client logs on sucessfully they are returned to the application domain with a jwtretrevial token as a query paramater.
(This is the first refresh token)

The site then calls the endpoint:
POST https://login.metcarob.com/public/api/login/{tenant}/refresh  (old refresh -> insecure version)
headers: {X-Refresh-Request-Version: 2}
{data: { token: refreshToken }}
Note: withCredentials=true
In the first request the data contains the refresh token that came from the query parameter

The backend then returns the following:
{
    "jwtData": {
        "JWTToken": "XXX",
        "TokenExpiry": "2026-12-04T12:12:37.038040+00:00"
    },
    "refresh": {
        "token": "dummy",
        "TokenExpiry": "2026-12-04T14:02:37.038019+00:00"
    },
    "userGuid": "aaa",
    "authedPersonGuid": "bbb",
    "ThisTenantRoles": [
        "hasaccount",
        "ASF_Admin"
    ],
    "known_as": "username",
    "currentlyUsedAuthProviderGuid": "aaa",
    "currentlyUsedAuthKey": "bbb_`@\\/'google"
}

Note the token is a placeholder. probally not actually dummy.
The actual refresh token is set in the response:
Set-Cookie: __Host-Http-saasusermanrefresh=abc123; Path=/; HttpOnly; Secure; SameSite=None

So the refresh token is now stored in the browser NOT accissable by javascript.

The JWT token can then be used by the client.

When it expires the browser app can refresh the token by sending the following to the login.metcarob.com 
POST https://login.metcarob.com/public/api/login/{tenant}/refresh  (old refresh -> insecure version)
headers: {X-Refresh-Request-Version: 2}
{data: { token: 'dummy' }}
Note: withCredentials=true

The token value is not taken from the payload, instead it is taken from the cookie. A new JWT token is provided on success.


Notes:
- Refresh tokens are single use.


Refresh endpoint checks:
- It must validate the ORIGIN header
- require a custom header: X-Refresh-Request-Version: 2  (prevents attackers embeding forms in site)


## Implementation Plan


1. Userman: Add refresh_method_0 setting to all tenants
  - backend
  - Admin UI
2. Userman: Set cookie header to be added. (irrespective of version)
3. Userman: Add warning to logs if refresh_method_0 is warn_on_no_cookie and a request is refreshed with no cookie
4. Userman: Add logic to deal with version 2 
5. ASF Control pane to move to version 2 - verify it works and stored cookie has placeholder value (not dummy)

5.xx Update template apps to include version 2 header.

6. SAAS_SOCIAL move to warning option
7. SAAS_SOCIAL check logs are not showing cookie warning for ANDROID
8. SAAS_SOCIAL ANDROID APP to use wrapper which reads any set cookie into local storage and writes it
9. SAAS_SOCIAL check logs are not showing cookie warning for ANDROID
10. SAAS_SOCIAL check logs are not showing cookie warning for IOS
11. SAAS_SOCIAL IOS APP to use wrapper which reads any set cookie into local storage and writes it
12. SAAS_SOCIAL check logs are not showing cookie warning for IOS
13. no SAAS_SOCIAL warnings - set refresh_method_0 = disabled


