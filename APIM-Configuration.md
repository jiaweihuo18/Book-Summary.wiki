**Background**

This document is for suppliers, who want to subscribe to DfE Developer Portal to investigate API definition and revoke the APIs. Please be aware that this process will probably be updated in production and the is documentation is mainly produced for Alpha phase onboarding. The document will be split into three sections:

1. How to login to the portal 
 2. How to subscribe to a product and obtain a subscription key
3. How to register API APP on the developer portal 
 4. How to obtain JWT token

**How to login to the portal**

1. A developer portal link will be public and it will be provided to the suppliers. You could find the link here: xxxx
2. A simple authentication is configured so the developer will need to sign up to DfE to see the contents on the portal:
 ![image.png](/.attachments/image-98e275c6-d31c-4ce3-9f30-5c4f4b7c27a8.png)
3. In the portal, suppliers could browse the API definition and try to send a request to see the response example (Subscription will be required to send the request and it will be elaborated in the section below):
 ![image.png](/.attachments/image-e28f2f09-0a33-49ed-a785-f4cb22cfd084.png)

**How to subscribe to a product and obtain a subscription key**

1. Each API App belongs to a product and the suppliers are required to subscribe to the product to obtain the subscription key:
 ![image.png](/.attachments/image-3f125a24-51de-4ae8-b1f5-137fd823ae99.png)
 ![image.png](/.attachments/image-93bc58d4-e298-4c55-87e5-426a8e1d9fff.png)
2. In the profile section, suppliers could check their application request and grad the subscription key:
 ![image.png](/.attachments/image-a76c136c-14ad-4fca-94ed-a64c5b6d2a7d.png)
 ![image.png](/.attachments/image-6695283d-ff0f-4d7f-9fca-4589e2c7c6e7.png)

**How to register API APP on developer portal**

1. API management service (APIM) is configured to validate the JWT token for authentication purpose. Suppliers suppose to register their Web API / App with DfE Active Directory (AD) to request the token.
2. The information required form the suppliers are: 
    * Display Name
    * Home Page URL
    * Reply URL

3. The information provided to suppliers to inquiry JWT token:
    * Resource ID (APIM Resource ID)
    * Auth URL
    * Access Token URL
    * Client ID
    * Client Secrets 

4. More information could be found in the tutorial here: https://vikas15bhardwaj.wordpress.com/2018/01/14/access-secured-azure-web-api-from-postman-with-oauth-2-0-authorization/

**How to obtain the JWT Token**

1. Oauth 2 authentication code flow will be used to obtain the token and it could be tested in postman first. 
2. More information could be found in the tutorial here: https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2
