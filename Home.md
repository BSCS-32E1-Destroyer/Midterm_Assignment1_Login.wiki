Welcome to the Midterm_Assignment1_Login wiki!

The Application is built using Cookie Authentication in ASP.NET Core MVC. Lets see how it works:

1. User Authentication: When a user logs in with their credentials, the application validates the username and password. If the credentials are correct, the application creates an authentication ticket for the user.

2. Authentication Ticket: The authentication ticket contains information about the user, such as their user ID, username, and any roles or claims associated with the user. This ticket is then encrypted and stored in a cookie.

3. Cookie Storage: The encrypted authentication ticket is stored as a cookie in the user's browser. This cookie typically has a short lifespan to ensure security and privacy.

4. Subsequent Requests: On subsequent requests, the user's browser sends the authentication cookie along with the request. The application decrypts the cookie, verifies its authenticity, and extracts the user's information from the authentication ticket.

5. Authorization: Once the user is authenticated, the application can use the user's information to determine what actions they are allowed to perform. This is known as authorization and is typically based on the user's roles or claims.

6. Logout: When the user logs out of the application, the application invalidates the authentication cookie, effectively logging the user out. This prevents the user from accessing protected resources until they log in again.
