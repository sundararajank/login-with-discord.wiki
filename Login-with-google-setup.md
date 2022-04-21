To create google authentication we need to get a developer account in google. Follow the below steps to create the same.

1. Use the below URL for creating a developer account in Google.

https://console.cloud.google.com/home/dashboard

2. Then log in using your Google business account credential. 

3. Create a New Project on the dashboard page.

![image](https://user-images.githubusercontent.com/31096540/164482606-3665e048-2c28-4dcb-a8e7-53ec6637a734.png)


![image](https://user-images.githubusercontent.com/31096540/164482394-443fb4d0-f0cc-40b6-b74b-5d5934b0f8c2.png)

4. Create New credentials to use the Google APIs.

![image](https://user-images.githubusercontent.com/31096540/164483546-25e5d1de-d6ae-4fd2-b3d5-b4568fde35cc.png)

5. Create an Oauth Client id, like
 below.

![image](https://user-images.githubusercontent.com/31096540/164483778-316fb27a-5034-4667-b3a3-5e5ab5812d0d.png)


6. Select app type as web application and name.

![image](https://user-images.githubusercontent.com/31096540/164484312-16bf9a03-d1fc-4f40-8a40-ab7a496fca96.png)

 - Provide callback URLs.
![image](https://user-images.githubusercontent.com/31096540/164484409-0e2a4710-69b5-4d86-a3bf-96f042742e83.png)


7. After creating an application, will get the client id and client secret code. Copy it or download the JSON content. As this will be used for creating application tokens to access user details later

![image](https://user-images.githubusercontent.com/31096540/164484759-e3adf01a-54ff-42d4-a814-c6c6340a9239.png)


8. To generate a user access token for testing purposes, use postman for creating a google app token.

provide below details.

![image](https://user-images.githubusercontent.com/31096540/164486559-f9b3867a-a229-4a17-aefc-198b6842be9b.png)

9. Login using a google email id, after login, the google API will return a token like below. Scope should be "openid email profile"

![image](https://user-images.githubusercontent.com/31096540/164487124-92cee07f-f923-4645-a67a-99d47ed9c5c7.png)

10. Use the google user's token for loginwithgoolge API.

11. Here is a postman call to localhost for login using google.

![image](https://user-images.githubusercontent.com/31096540/164487433-a14f6e52-82c2-4609-a8f2-12b254e6ee53.png)

12. Use the user's token in oauth postman page like below.

![image](https://user-images.githubusercontent.com/31096540/164487999-70e2d5fe-3eaa-4579-b666-e9397a4010c1.png)

13. Here is the direct call to google to get user info.

![image](https://user-images.githubusercontent.com/31096540/164488841-2b3755cd-5fbf-4a35-b2b5-3c8610c36fc1.png)

14. Same token should be reused in loginwithgoole API inorder login in guardian link.







