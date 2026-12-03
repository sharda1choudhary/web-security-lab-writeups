# User Role Controlled by Request Parameter

- **Lab:** [User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)
- **Level:** Apprentice
- **Vulnerability:** Broken Access Control (Privilege Escalation)
- **Tools:** Burp Suite (Proxy, Repeater)

## What I found
The application decides whether a user is an admin using a value stored in a cookie. Since the user controls the cookie, they can change their own role.

## How I found it
1. I logged in with the test account and looked at the requests in Burp Proxy.
2. I noticed a cookie named `Admin=false`.
3. A role flag stored on the client side looked like something I could change.

## How I exploited it
1. I intercepted the request and changed the cookie to `Admin=true`.
2. With this cookie I could open the admin panel at `/admin`.
3. I used the panel to delete the user carlos, and the lab was solved.

## Impact
Any normal user can become an admin by editing one cookie value. This gives access to admin functions such as deleting other users.

## Fix
- Never store the user role in a cookie or any other client-controlled value.
- Check the user's role on the server for every request to admin pages.
- Keep the role inside a signed server-side session.

## Proof
## Proof

**Original request (Admin=false):**
![Original request](images/original-request.png)

**Modified request (Admin=true):**
![Modified request](images/modified-request.png)

**Lab solved:**
![Lab solved](images/lab-solved.png)
user-role-co](../user-role-lab-solved.png) 
