# PoC – IDOR: Access Another User's Basket

This proof-of-concept demonstrates how an authenticated user can access another user's basket in OWASP Juice Shop by modifying the `basketId` in requests.

## Vulnerability Summary

- **Type:** IDOR (Insecure Direct Object Reference) / Broken Access Control  
- **Affected Endpoint:** `/rest/basket/<basketId>`  
- **Auth Required:** Yes  
- **Impact:** An attacker can view other users' basket contents, potentially exposing sensitive information.

## Steps to Reproduce

1. Log in as a normal user (User A) on OWASP Juice Shop.
2. Add an item to your basket.
3. Intercept the request to view your basket using Burp Suite.
4. Modify the `basketId` parameter in the request to another user's basket ID:

   ![Step 2 – Modified Request](./screenshots/idor1.png)

5. Send the modified request.
6. Observe that the server returns another user's basket contents:

   ![Step 3 – Unauthorized Response](./screenshots/idor2.png)

## Result / Impact

The server responds with the contents of a basket that does not belong to the authenticated user.  
This demonstrates **broken access control**, a critical security flaw.

## Analysis

The application fails to verify that the basket requested actually belongs to the authenticated user.  
IDOR occurs because the backend relies solely on user-supplied `basketId` values without enforcing ownership checks.

## Lessons Learned

- Authorization checks must validate resource ownership on the server side.  
- Even with authentication, sensitive data can be exposed if access control is missing.  
- IDOR vulnerabilities are often easy to spot but have severe impact.  