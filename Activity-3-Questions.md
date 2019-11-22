- **Provide a link to the test cases you generated for this activity.**

[Travis CI Build #111](https://travis-ci.org/wwt9829/CSEC-380-Project/builds/615772514)

- **How do you ensure that users that navigate to the protected pages cannot bypass authentication requirements?**

A session cookie is set with the user ID and user name. The cookie must exist and have these values in order for the user to be logged in. The application checks for these requirements upon attempting to access a protected page, and redirects to the login page if these conditions are not met.

Our application is implemented in Flask. We are using Flask's default "itsdangerous" serializer to encode session cookies, signed with a secret key. Without knowing the secret key, the client can't modify the session cookie to impersonate another user.

- **How do you protect against session fixation?**



- **How do you ensure that if your database gets stolen passwords aren’t exposed?**

The passwords stored in our database are salted with a random 16-bit salt and then encrypted using SHA-256.

- **How do you prevent password brute force?**

Our application uses Flask-Limiter to limit the number of login attempts per minute to 10. This number would be lower if not for our automated tests.

- **How do you prevent username enumeration?**

The incorrect.html page does not specify whether a username or password exists, only that the combination does not exist.

- **What happens if your sessionID is predictable, how do you prevent that?**


