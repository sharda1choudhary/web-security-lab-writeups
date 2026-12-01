
# Insecure Direct Object References (IDOR)

=>**Lab:** [Insecure direct object references](https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references)
=>**Level:** Apprentice
=>**Vulnerability:** IDOR (Broken Access Control)
=>**Tools:** Burp Suite (Proxy, Repeater)

## What I found
The application stores chat transcripts as static files named with a simple number. It does not check whether the logged-in user owns the file.

## How I found it
1. I used the Live chat feature and downloaded my own transcript.
2. In Burp Proxy I saw the request go to a file like `/download-transcript/2.txt`.
3. The number looked predictable, so I tested other values.

## How I exploited it
1. I sent the request to Repeater and changed the file number to `1`.
2. The response returned another user's transcript, which contained carlos's password.
3. I logged in as carlos with that password and the lab was solved.

## Impact
Any user can read other users' private chat data, including credentials, just by changing a number in the URL.

## Fix
- Check on the server that the requested file belongs to the logged-in user.
- Use random, unguessable file names instead of sequential numbers.
- Do not store passwords in plain text in chat or any other data.

## Proof
![Lab solved](../images/idor-lab-solved.png)
